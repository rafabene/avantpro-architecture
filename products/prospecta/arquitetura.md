# Prospecta — Arquitetura

## Contexto

A operação recebe leads por anúncio click-to-WhatsApp e por QR/formulário. Hoje a
conversa acontece no aplicativo do WhatsApp, sem registro de quem atendeu, sem
cadência e sem saber qual anúncio gerou o lead. O Prospecta existe para tornar a
conversa um ativo: contato único, histórico auditável, qualificação padronizada e
follow-up que não depende de memória humana.

Fora de escopo no v1: multi-tenant, integração com ERP, canais além do WhatsApp.

## Visão de componentes

```mermaid
flowchart LR
  META[Meta Cloud API] -->|webhook| API[apps/api]
  API --> DB[(PostgreSQL)]
  API --> SCHED[Scheduler]
  SCHED -->|template ou mensagem livre| META
  WEB[apps/web inbox] --> API
  BOT[Bot de qualificação] --> API
  API <-->|extração e classificação| IA[Classificador / LLM]
```

O `apps/api` (Go) é o único componente que fala com a Meta. Nenhum outro processo tem
o token do canal, o que mantém a política de envio (janela de 24h, template, opt-in)
em um só lugar. A inbox recebe atualizações por **SSE**; envio é `POST`.

Em produção, o binário da API também serve o front: o `dist` do `apps/web` é embutido com
`go:embed`, numa origem só, sem CORS e sem proxy
([ADR-020](./adr/020-front-embutido-no-binario.md)). Em desenvolvimento o Vite roda
separado, com proxy para `/api`.

## Provedor de WhatsApp

O acesso à Meta passa por uma **porta** (`internal/whatsapp/port.go`), com duas
implementações: `pilot/` no piloto e `meta/` quando migrarmos
([ADR-017](./adr/017-provedor-pilot-status.md)). Nenhum pacote de negócio importa
cliente de provedor.

```mermaid
flowchart LR
  W[Porta whatsapp] --> P[Adaptador pilot]
  W --> M[Adaptador meta]
  P --> PS[Pilot Status] --> META[Meta Cloud API]
  M --> META
```

Regras que o adaptador garante, independentemente do provedor:

| Regra | Detalhe |
| --- | --- |
| Identidade | guarda `internal_id`, `wamid` e `bsuid`; dedupe pelos dois primeiros |
| Mídia | baixa do provedor e grava no nosso storage, logo depois do aceite: o download não entra no tempo de resposta do webhook |
| Templates | catálogo nosso; `templateId` do provedor é ponteiro |
| Janela | `service-window` do provedor, com fallback pela última mensagem inbound |
| Status | `statuses[]` do envelope + varredura de falhas silenciosas |
| Webhook | assinatura HMAC do corpo cru, dedupe e monitoramento de `circuitOpen` |

Em número oficial o provedor encaminha o **envelope nativo da Meta** — o parser é o
mesmo nas duas implementações, o que é justamente o que torna a migração barata.

### O que o canal faz e o que não faz

| Recurso | Suportado | Observação |
| --- | --- | --- |
| texto, mídia, template | sim | mídia é copiada para o nosso storage |
| botões (até 3), lista (até 10) | sim | só em sessão, não em template |
| localização (pin) | sim | só em mensagem livre |
| botão de URL em template | sim | usado no "ver no mapa" |
| **grupos** | **não** | fica no app da escola |
| **chamadas** | **não** | idem |
| insights de template | não em coexistência | métrica sai do nosso banco |

### Detalhes que o adaptador respeita

- **Dedupe**, em ordem de confiabilidade: `wamid` da mensagem, id interno do provedor, id do
  evento (`number.*`, `account.*`). Nunca por conteúdo.
- `markRead: false` nas mensagens do bot, para o atendente ver a conversa como nova.
- Varredura de falhas por status (`GET .../messages?status=FAILED`): nem toda falha chega em
  webhook.
- `131060` (unsupported) é **esperado** na primeira mensagem: `warn`, não `error`, e não marca
  a conversa como falha.
- A tradução do erro do provedor para o nosso `code` é contrato de integração e vive com ele,
  em `packages/contracts/`.
- Fixtures de payload real **anonimizado**, um por caso: texto, mídia, botão, status,
  `referral`, duplicata, assinatura inválida, `131060`.

## Automação e IA

A conversa é conduzida por máquina de estados com texto do playbook
([ADR-009](./adr/009-bot-deterministico-com-ia-de-apoio.md)). A IA não gera mensagem
enviada ao lead: ela extrai campos do texto livre, classifica objeção e resume a
conversa para o handoff.

- Confiança baixa → conversa vai para humano.
- Provedor indisponível ou timeout → o bot segue com a pergunta fechada.
- O texto da conversa sai da nossa infraestrutura: retenção desabilitada no provedor e
  só o trecho necessário é enviado.
- Prompts versionados no código, com evals na CI; mudança de prompt que piore a
  extração não passa.

## Fluxo de entrada (captação)

1. Meta entrega `POST /webhooks/whatsapp` com a mensagem.
2. A API deduplica pelo `wamid`. Já processado → `200` e fim.
3. Cria ou atualiza o `Contato` pela chave E.164.
4. **Resolve o papel do contato** (`aluno`, `ex_aluno`, `lead`, `desconhecido`) antes
   de qualquer resposta ([ADR-010](./adr/010-roteamento-por-papel.md)).
5. Palavra de descadastro é processada aqui, para qualquer papel, e encerra o
   processamento automático.
6. Papel `aluno` ou `ex_aluno` → conversa em `humano`; o bot só envia o aviso de
   horário, se a mensagem chegar fora do expediente.
7. Se o payload trouxer `referral` (click-to-WhatsApp), grava origem e campanha no
   contato e no primeiro lead.
8. Papel `lead`/`desconhecido` → cria `Conversa` com `estado = bot` e enfileira a
   resposta do bot.
9. Responde `200` imediatamente; todo processamento pesado é assíncrono.

## Fluxo de qualificação e handoff

```mermaid
stateDiagram-v2
  [*] --> bot
  bot --> aguardando_humano: respondeu os critérios
  aguardando_humano --> humano: atendente assume
  bot --> encerrada: opt-out ou abandono
  humano --> encerrada: atendente encerra
  aguardando_humano --> bot: SLA estourado sem atendente
```

Regra dura: **só o dono atual envia**. Se `estado = humano`, o bot não produz
mensagem. Ver [ADR-005](./adr/005-handoff-bot-humano.md).

## Fluxo de follow-up

1. Regra cria `FollowUp` com `agendar_para` e `idempotency_key`.
2. Worker reivindica o job vencido com claim atômico no banco.
3. Antes de enviar, revalida: contato não pediu opt-out, conversa não está em
   `humano`, janela de 24h aberta ou template aprovado disponível.
4. Envio registrado com `wamid` e custo estimado por categoria.
5. Falha → retry com backoff; após N tentativas, dead letter e alerta.

## Dados

| Entidade | Papel |
| --- | --- |
| `Contato` | responsável: E.164 quando disponível, **BSUID** como chave alternativa, nome, opt-in/opt-out com evidência, origem |
| `Aluno` | quem faz a aula: nome (coletado na qualificação), idade, data de nascimento quando aplicável |
| `Conversa` | contato, estado, dono atual, última mensagem recebida em |
| `Mensagem` | `wamid` único, direção, tipo, status de entrega, autor (bot ou usuário) |
| `Lead` | contato, aluno, etapa do funil, objeção mais recente, dono, `referral` |
| `Interesse` | espera de vaga: aluno, modalidade, faixa etária, origem, estado, expira em 12 meses |
| `Turma` | modalidade, dia, horário, faixa etária, capacidade, professora, vagas derivadas |
| `Agendamento` | aluno, turma, data, estado, avaliação pós-aula |
| `Plano` | nome, valor em centavos, parcelas, destaque |
| `Usuario` | nome, e-mail único, hash de senha, papel (`admin`, `atendente`, `professora`), ativo |
| `Sessao` | usuário, hash do token, expiração, revogação |
| `Auditoria` | ator, ação, alvo, dados, data — append-only |
| `FollowUp` | conversa, `agendar_para`, template, estado, `idempotency_key` |

Duas consequências do escopo, registradas aqui para não se perderem:

- **Nenhuma tabela tem `tenant_id`.** Single-tenant por decisão; a configuração de
  canal (WABA, phone number id, token) fica isolada em um único ponto, para que uma
  futura virada para SaaS seja contida.
- **Sem ERP, "venda" é a etapa do funil marcada manualmente.** A matrícula é registro
  de status; qualquer métrica de receita é aproximada e deve ser rotulada assim.

Dados pessoais: nome e telefone do responsável, nome e idade do aluno, e data de
nascimento apenas quando necessária ao mecanismo de aniversário. Retenção e base legal
definidos na [ADR-019](./adr/019-lgpd-retencao-e-eliminacao.md).

## API

- Os `code` de erro são contrato e vivem em `packages/contracts/erros.md`; a convenção está no
  padrão `standards/catalogo-de-erros.md`.
- **Idempotência de envio**: a chave é derivada de dados estáveis do domínio — conversa, regra e
  janela —, nunca de timestamp ou de texto.
- **Tempo real**: `GET /api/v1/eventos` (SSE) com `Last-Event-ID`, filtrado por papel; o canal
  só empurra `{tipo, id}` e o cliente busca o objeto. Envio continua `POST`.
- `PATCH` é o verbo das transições de estado (etapa do funil, presença, avaliação).

## Integrações

| Sistema | Direção | Protocolo | Contrato |
| --- | --- | --- | --- |
| Meta WhatsApp Cloud API — envio | saída | HTTPS REST | repo de código, `packages/contracts` |
| Meta WhatsApp Cloud API — eventos | entrada | webhook HTTPS | repo de código, `packages/contracts` |
| SisDança | nenhuma no v1 | exportação manual | [ADR-013](./adr/013-fronteira-com-sisdanca.md) |
| Feed de agenda | saída, somente leitura | ICS a partir do v1.1 | [ADR-014](./adr/014-agenda-no-banco.md) |

## Ambientes

| Ambiente | URL de entrada | Observações |
| --- | --- | --- |
| local | `http://localhost:5173` | desenvolvimento: Vite com hot reload e proxy; número de teste do app Meta |
| local (artefato) | `http://localhost:8080` | `make build` + `make start`: o binário serve front e API juntas |
| homologação | TBD | número dedicado de homologação |

No local são **duas portas porque são dois processos**: 5173 é o Vite, o endereço que se abre
no navegador, e 8080 é a API, chamada pelo proxy em `/api` e `/health`. A linha do artefato
existe para testar o que vai para produção, não para o dia a dia — lá o front vai embutido e
sobrou uma origem só, sem CORS. É por isso que `ALLOWED_ORIGIN` só é necessário em
desenvolvimento.

### Variáveis previstas

| Grupo | Variáveis | Obrigatória sempre? |
| --- | --- | --- |
| Base | `ENVIRONMENT`, `PORT`, `LOG_LEVEL`, `SCHOOL_TIMEZONE` | sim |
| Banco | `DATABASE_URL` | sim |
| Canal | `WA_PROVIDER`, `WA_TOKEN`, `WA_PHONE_NUMBER_ID`, `WA_WABA_ID`, `WA_HMAC_SECRET` | só com `WA_PROVIDER` definido |
| Templates | o nome do template no provedor **é a chave** do texto do playbook (`lembrete_d_0`); a aprovação vem do catálogo do canal | só com canal ativo |
| Bot/worker | `FOLLOWUP_WORKER_ENABLED`, `FOLLOWUP_BATCH_SIZE` | sim |
| IA | `LLM_API_KEY`, `LLM_MODEL`, `LLM_TIMEOUT_MS` | chave e modelo só com IA ligada |
| Mídia | `MEDIA_BUCKET`, `MEDIA_MAX_BYTES` | só com mídia ativa |
| Acesso | `SESSION_TTL_IDLE`, `SESSION_TTL_ABSOLUTE`, `ALLOWED_ORIGIN` | sim |

**Número de teste** é configuração, não código (ADR-015): responde sem persistir e sem enviar
template.

## Observabilidade e operação

| Grupo | Métrica | Para quê |
| --- | --- | --- |
| Fila | `fila_pendentes`, `fila_idade_maxima_segundos`, `fila_dead_letter_total` | detectar worker parado antes do cliente |
| Envio | `mensagens_enviadas_total{categoria}`, `mensagens_falhas_total{motivo}` | custo e saúde do canal |
| Webhook | `webhooks_recebidos_total`, `webhooks_duplicados_total`, `webhook_atraso_segundos` | ingestão saudável |
| Atendimento | `conversas_aguardando`, `espera_p95_segundos` | SLA real, não prometido |
| Canal | `numero_desconectado_total`, `circuit_open` | canal caiu |
| Custo | `templates_enviados_total{categoria}` | fatura previsível |
| Negócio | `agendamentos_total`, `comparecimentos_total`, `matriculas_total` | funil |

| Alerta | Limiar | Dono |
| --- | --- | --- |
| Dead letter | `> 0` por 5 min | dev |
| Fila parada | mais antigo `> 10 min` | dev |
| Webhook pausado | `circuit_open = 1` | dev |
| Número desconectado | evento recebido | dev + escola |
| Falha de envio | `> 5%` em 15 min | dev |
| Espera no atendimento | `p95` acima do SLA da política da escola, em horário comercial ([ADR-023](./adr/023-sla-como-dado-do-playbook.md)) | escola |
| Erro `5xx` | `> 1%` em 15 min | dev |
| Backup atrasado | sem backup há 24h | dev |

| SLO (interno) | Alvo | Janela |
| --- | --- | --- |
| Inbox disponível em horário comercial | 99% | 30 dias |
| Envio de mensagem aceito | 99% | 30 dias |
| Ingestão de webhook (p95) | < 2 s | 7 dias |
| Fila drenada (p95) | < 5 min | 7 dias |

Dois painéis, separados: **operação** (fila, canal, erros, espera — quem olha é o dev) e
**negócio** (funil, no-show, fora do roteiro, toques humanos — quem olha é a escola).

Nenhum alvo de SLO vira promessa ao lead; a regra da [ADR-005](./adr/005-handoff-bot-humano.md)
continua valendo.

## Riscos e dívidas conhecidas

| Risco | Impacto | Gatilho de ação |
| --- | --- | --- |
| Custo por template de marketing fora da janela de 24h | Fatura cresce com o uso | Medir custo por conversa antes do piloto |
| Qualidade do número cair por opt-out/denúncia | Canal bloqueado | Pausar templates de marketing; revisar evidência de opt-in |
| Bot e humano enviarem na mesma conversa | Lead recebe mensagem contraditória | Lock de posse (ADR-005) |
| Troca de número do contato cria duplicata | Histórico dividido | Merge manual de contato — procedimento a detalhar quando ocorrer pela primeira vez |
| Provedor de LLM indisponível ou lento | Bot trava no meio da qualificação | Timeout com fallback para pergunta fechada (ADR-009) |
| Coexistência desconectada por inatividade do celular | Canal cai sem ninguém perceber | Monitorar `account_update`; alerta quando o app ficar dias sem uso (ADR-016) |
| Webhook pausado pelo provedor após falhas | Eventos param de chegar e expiram em 48h | Monitorar `circuitOpen` e `heldCount`; alerta para o administrativo (ADR-017) |
| Custo de IA somado ao de template | Custo por lead invisível | Medir por conversa, não por mês (ADR-009) |
| Escalonamentos acima da capacidade da recepção | Fila cresce e o SLA da política da escola estoura | Acompanhar taxa de fora do roteiro; revisar FAQ (ADR-011) |
