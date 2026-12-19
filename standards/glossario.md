# Glossário

Fonte única do vocabulário do produto. **Identificador, rota, campo, enum e tabela seguem
esta tabela** — o texto de tela e a prosa dos documentos usam a forma acentuada normal.

## Regra de idioma

**Negócio em português, mecanismo em inglês** ([ADR-021](../products/prospecta/adr/021-idioma-de-identificador.md)).

O teste é este arquivo: **se o termo está na tabela de vocabulário canônico ou aparece em
`negocio/`, o identificador é português**. Se não está, é inglês.

- **ASCII, sem acento** em identificador: `matricula`, `nao_apta`, `responsavel`.
- **Plural** no recurso: `/turmas`; singular no campo: `turma_id`.
- **Identificador meio a meio é bug**: `FusoEscola` não vira `FusoTimezone`, vira
  `SchoolTimezone`; `OrigemCORS` vira `CORSOrigin`.
- **Empréstimo naturalizado fica**: `lead`, `follow-up`, `template`, `status`, `check-in`,
  `wamid`, `bsuid`, `opt-in`. Traduzir piora a leitura de quem trabalha com isso.
- **Termo de plataforma de terceiro não se traduz** (`/v1/messages` do provedor continua
  igual).
- **A UI nunca exibe o valor do enum**: exibe o rótulo do dicionário de interface
  (`nao_apta` → "Não apta"; `sem_vaga` → "Sem vaga").

## Vocabulário técnico (inglês)

O outro lado da fronteira. Termo aqui **nunca** entra em identificador de negócio, e é o
que decide os casos que parecem domínio mas são mecanismo:

| Conceito | Identificador | Não usar |
| --- | --- | --- |
| sessão de autenticação | `session`, `/login`, `/logout` | `sessao` |
| o próprio ator | `me` | `eu` |
| usuário do sistema | `user` | `usuario` |
| provedor do canal | `provider` | `provedor` |
| segredo e token do canal | `WebhookSecret`, `ChannelToken` | `segredo`, `token_canal` |
| fuso horário | `SchoolTimezone` | `fuso`, `timezone_escola` |
| origem liberada no CORS | `CORSOrigin` | `origem` |
| paginação | `page`, `per_page`, `total` | `pagina`, `por_pagina` |
| erro RFC 9457 | `type`, `title`, `status`, `code`, `detail`, `instance` | — |
| auditoria e log | `audit_log`, `request_id` | `auditoria`, `id_requisicao` |
| marcação de tempo | `created_at`, `updated_at`, `deleted_at` | `criado_em`, `atualizado_em` |
| worker e lote | `WorkerEnabled`, `WorkerBatch` | `worker_ligado`, `lote` |
| IA como apoio | `LLMAPIKey`, `LLMModel` | `chave_ia`, `modelo_ia` |
| métrica técnica | `http_requests_total`, `circuit_open` | `requisicoes_total` |

## Vocabulário canônico

| Termo | Identificador | Não usar | Nota |
| --- | --- | --- | --- |
| aluno | `aluno` | estudante, criança, filho | quem dança; menor, sem cadastro autônomo |
| responsável | `responsavel` | pai, mãe, cliente, contato | quem conversa e paga; é o `contato` do WhatsApp |
| turma | `turma` | classe, cohort, grupo | modalidade + dia + horário + faixa + capacidade |
| aula experimental | `aula_experimental`, `/aulas-experimentais` | trial, visita, aula grátis | gratuito, uma por aluno |
| agendamento | `agendamento` | booking, reserva, appointment | vaga reservada em turma, com data |
| presença | `presenca` | check-in, comparecimento | `compareceu`, `faltou`, `cancelado` |
| avaliação de adaptação | `avaliacao_adaptacao` | teste, avaliação de nível | 3–5 anos; aprovada ou `nao_apta` |
| matrícula | `matricula` | enrollment, inscrição | status no v1, sem contrato/cobrança |
| plano | `plano` | pacote, oferta | até 3, um destacado |
| lead | `lead` | interessado, prospect | empréstimo aceito; não é aluno |
| lista de interesse | `interesse`, `/interesses` | waitlist, fila | motivo: `faixa_inexistente`, `sem_vaga`, `nao_apta` |
| etapa do funil | `etapa` | stage, fase | `novo`, `qualificado`, `aula_agendada`, `compareceu`, `em_fechamento`, `matriculado`, `aguardando_retorno`, `perdido` |
| objeção | `objecao` | motivo de não-fechamento | `preco`, `horario`, `timidez`, `transporte` |
| follow-up | `follow_up`, `/follow-ups` | seguimento, cadência | empréstimo aceito |
| conversa | `conversa` | chat, thread, atendimento | posse por um atendente |
| mensagem | `mensagem` | texto, msg | tem `wamid` |
| janela de 24h | `janela` | — | duração, não dia de calendário |
| número de teste | `numero_teste` | sandbox | responde sem persistir |

## Ambiguidades que o glossário resolve

| Confusão comum | Decisão |
| --- | --- |
| "cliente" = aluno? responsável? escola? | **cliente** é a escola (contratante). Quem compra aula é o **responsável** |
| "interessado" = lead? aluno? | é **lead**; vira aluno só depois da matrícula |
| "visita" = aula experimental? | não existe visita: quem conhece, faz a aula (ADR-001 de negócio: um caminho só) |
| "aula dada" = presença? | **presença** é o registro; a aula é o evento |
| "não apta" = perdido? | não: é `aguardando_retorno`; perdido é desfecho |
| "avaliação" = nota? | não: é decisão de adaptação (aprovada/não apta) |

## Onde a regra se aplica

| Camada | Negócio (português) | Mecanismo (inglês) |
| --- | --- | --- |
| Rota | `/api/v1/turmas`, `/conversas/{id}/assumir` | `/api/v1/login`, `/health/ready` |
| Campo JSON | `nome_aluno`, `data_nascimento`, `turma_id` | `page`, `per_page`, `type`, `detail` |
| Enum | `aula_agendada`, `nao_apta`, `sem_vaga` | `ok`, `falha` (relatório de prontidão) |
| Código de erro | `TURMA_SEM_VAGA`, `JANELA_FECHADA` | `UNAUTHENTICATED`, `INVALID_SIGNATURE` |
| Tabela/coluna | `aluno`, `turma_id`, `valor_centavos` | `session`, `audit_log`, `created_at` |
| Métrica | `fila_pendentes`, `conversas_aguardando` | `http_requests_total`, `circuit_open` |
| Texto de tela | "Não apta", "Sem vaga", "Aula experimental" (com acento) | — |
