# ADR-021: Idioma do identificador — negócio em português, mecanismo em inglês

## Status

Proposta

Data: 2026-12-18

## Contexto

O produto é bilíngue por natureza: a escola fala português, e o stack — HTTP, JSON, Go, as
bibliotecas, os agentes que escrevem código — assume inglês. A regra anterior ("domínio em
português, técnico em inglês") acertava o princípio e falhava na execução, porque a
fronteira era julgamento. O resultado está no código: `DatabaseURL` ao lado de `FusoEscola`
e `OrigemCORS` — três idiomas de decisão no mesmo struct, e cada identificador novo vira
uma discussão de trinta segundos que ninguém documenta.

Ainda não há schema no banco nem código de erro publicado, então renomear custa pouco. Uma
vez que existam tabelas e clientes consumindo `code`, o custo deixa de ser renomeação e
passa a ser migração com compatibilidade.

## Alternativas consideradas

1. **Tudo em inglês** — alinhado ao ecossistema e ao que agentes e ferramentas assumem.
   Custo: perde o elo direto com `negocio/`, e toda conversa com a escola passa por
   tradução mental (`sem_vaga` ↔ `no_slot`).
2. **Tudo em português** — mantém o elo com o negócio. Custo: briga com `DatabaseURL`,
   `page`, `per_page`, campos da RFC 9457 e com o vocabulário de qualquer biblioteca.
3. **Negócio em português, mecanismo em inglês, com teste mecânico** — o híbrido atual,
   mas com a fronteira definida por consulta, não por opinião.
4. **Separar por pasta** (documento em português, código em inglês) — não resolve, porque a
   mistura que incomoda acontece dentro do mesmo arquivo.

A opção 1 e a 2 trocam um problema real (elo com o negócio, ou atrito com o ecossistema)
por outro. A 4 não toca no problema. A 3 é a única que mantém os dois ganhos, desde que a
fronteira seja verificável.

## Decisão

**Identificador de negócio em português; identificador de mecanismo em inglês.** A
fronteira é o [glossário](../../../standards/glossario.md), não a intuição.

> Se o termo está no glossário ou aparece em `negocio/`, o identificador é **português**.
> Se não está, é **inglês**.

Quatro desempates, para o caso que o teste não resolve sozinho:

1. **Existe no glossário → português.** `conversa`, `assumir`, `turma`, `matricula`,
   `sem_vaga`, `posse`.
2. **Infraestrutura, protocolo, framework, fornecedor → inglês.** `DATABASE_URL`,
   `CORSOrigin`, `page`, `per_page`, `created_at`, campos da RFC 9457 (`type`, `title`,
   `status`, `code`), chave de log, verbo HTTP, campo de payload do provedor.
3. **Nome composto segue o que o identificador nomeia**: a coisa de negócio
   (`/conversas/{id}/assumir`) ou o mecanismo (`/sessions`, `SchoolTimezone`). Fuso horário
   é cálculo; "escola" é negócio; `SchoolTimezone` nomeia o mecanismo com o dado de
   negócio dentro.
4. **Identificador meio a meio é bug.** `FusoEscola` não vira `FusoTimezone`: vira
   `SchoolTimezone`. `OrigemCORS` vira `CORSOrigin`.

Escopo por camada:

| Camada | Idioma | Exemplo |
| --- | --- | --- |
| Rota de negócio | português, plural | `/conversas`, `/turmas`, `/conversas/{id}/assumir` |
| Rota de mecanismo | inglês | `/sessions`, `/health/ready` |
| Campo de contrato (negócio) | português, singular | `dono_id`, `estado`, `ultima_mensagem_em` |
| Campo de contrato (mecanismo) | inglês | `page`, `per_page`, `type`, `detail` |
| Enum de negócio | português | `aguardando_humano`, `aula_agendada`, `nao_apta` |
| Enum de mecanismo | inglês | `ok`, `falha`? — não: ver nota abaixo |
| Tabela e coluna de negócio | português | `conversa`, `turma_id`, `valor_centavos` |
| Tabela e coluna técnica | inglês | `session`, `audit_log`, `created_at` |
| Código de erro de regra | português | `TURMA_SEM_VAGA`, `JANELA_FECHADA` |
| Código de erro de mecanismo | inglês | `UNAUTHENTICATED`, `INVALID_SIGNATURE` |
| Métrica de negócio | português | `fila_pendentes`, `conversas_aguardando` |
| Métrica técnica | inglês | `http_requests_total`, `circuit_open` |
| Nome de código (função, tipo, pacote) | inglês | `LoadConfig`, `NewRouter`, `Connect` |
| Log: chave | inglês | `method`, `path`, `http_status`, `request_id` |
| Log: mensagem | português | "requisição concluída", "prontidão falhou" |
| Texto de tela, mensagem ao usuário | português, com acento | "Sem vaga", "Não apta" |
| Documento, ADR, regra de negócio | português | `negocio/processo.md` |
| Commit, PR, issue | português | `feat: assume conversa` |

Nota sobre enum de estado de saúde: `ok`/`falha` está em português porque é o vocabulário
do relatório de prontidão, que é operação e não mecanismo de biblioteca — e já está
publicado no padrão de observabilidade. Consistência com o publicado vence preferência.

Regras que continuam valendo do glossário: ASCII sem acento em identificador, plural no
recurso e singular no campo, empréstimo naturalizado preservado (`lead`, `follow-up`,
`template`, `status`, `wamid`), termo de plataforma de terceiro nunca traduzido.

## Consequências

- **O glossário vira pré-requisito de nome novo**: antes de criar identificador, procura-se
  o termo; se não existe, decide-se de que lado ele cai e registra-se.
- **O que sai do código agora**: `FusoEscola`, `OrigemCORS`, `ProvedorCanal`, `TokenCanal`,
  `SegredoWebhook`, `WorkerLigado`, `WorkerLote`, `ChaveIA`, `ModeloIA`, `Carregar`,
  `Conectar`, `NovoRoteador` e a rota `/sessao`. Nenhum deles é termo de negócio.
- **O que fica em português**: `conversa`, `dono_id`, `estado`, `aguardando_humano`,
  `/conversas/{id}/assumir`, `TURMA_SEM_VAGA`, `JANELA_FECHADA`.
- **Custo assumido**: renomear o contrato, o config e o gerado antes de existir schema. É o
  momento mais barato — depois, cada tabela e cada cliente multiplicam a conta.
- **Risco**: identificador misto volta por hábito (`AssumirConversa` como nome de função).
  Mitigação é revisão de PR com o glossário aberto, e não uma regra nova.
- **Gatilho de revisão**: se o glossário passar a ter termo que a escola não usa, ele deixou
  de representar o negócio e virou dicionário interno — sinal de que a fronteira escorregou.
