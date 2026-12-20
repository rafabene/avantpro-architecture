# Glossário e idioma dos identificadores

**Negócio em português, mecanismo em inglês**
([ADR-021](../products/prospecta/adr/021-idioma-de-identificador.md)).

Este arquivo tem a **regra** — que vale para qualquer produto — e o **glossário do mecanismo**,
os termos que nunca viram identificador de negócio. O **vocabulário de negócio** é do produto e
vive com ele, em `products/<produto>/negocio/glossario.md`.

## O teste

**Se o termo está no vocabulário do produto, o identificador é português. Se não está, é
inglês.** O vocabulário é o `negocio/glossario.md` do produto, mais o que aparece em `negocio/`.

- **ASCII, sem acento** em identificador: `matricula`, `nao_apta`, `responsavel`.
- **Plural** no recurso: `/<recurso>`; singular no campo: `<recurso>_id`.
- **Identificador meio a meio é bug**: `FusoEscola` não vira `FusoTimezone`, vira
  `SchoolTimezone`; `OrigemCORS` vira `CORSOrigin`.
- **Empréstimo naturalizado fica**: `lead`, `follow-up`, `template`, `status`, `check-in`,
  `opt-in`. Traduzir piora a leitura de quem trabalha com isso — e a lista do que já é
  empréstimo está no glossário do produto, não aqui.
- **Termo de plataforma de terceiro não se traduz** (`/v1/messages` do provedor continua como
  ele publica).
- **A UI nunca exibe o valor do enum**: exibe o rótulo do dicionário de interface.

## Glossário do mecanismo (inglês)

O outro lado da fronteira. Termo aqui **nunca** entra em identificador de negócio, e é o que
decide os casos que parecem domínio mas são mecanismo:

| Conceito | Identificador | Não usar |
| --- | --- | --- |
| sessão de autenticação | `session`, `/login`, `/logout` | `sessao` |
| o próprio ator | `me` | `eu` |
| usuário do sistema | `user` | `usuario` |
| provedor do canal | `provider` | `provedor` |
| quem chama a API, ou o cliente HTTP de terceiro | `client` | `cliente` |
| segredo e token do canal | `WebhookSecret`, `ChannelToken` | `segredo`, `token_canal` |
| estado e ciclo de vida do canal | `channel`, `AccountUpdate`, `connected`, `disconnected` | `canal`, `conectado`, `desconectado` |
| fuso horário | `Timezone` | `fuso`, `timezone` |
| origem liberada no CORS | `CORSOrigin` | `origem` |
| paginação | `page`, `per_page`, `total` | `pagina`, `por_pagina` |
| erro RFC 9457 | `type`, `title`, `status`, `code`, `detail`, `instance` | — |
| auditoria e log | `audit_log`, `request_id` | `auditoria`, `id_requisicao` |
| marcação de tempo | `created_at`, `updated_at`, `deleted_at` | `criado_em`, `atualizado_em` |
| worker e lote | `WorkerEnabled`, `WorkerBatch` | `worker_ligado`, `lote` |
| IA como apoio | `LLMAPIKey`, `LLMModel` | `chave_ia`, `modelo_ia` |
| métrica técnica | `http_requests_total`, `circuit_open` | `requisicoes_total` |

**Como chamar o negócio dentro do mecanismo**: quando o nome técnico precisa do domínio, o
domínio entra em **inglês** — `SchoolTimezone`, não `FusoEscola`. Se o termo não estiver no
glossário do produto, ele é mecanismo.

## Onde a regra se aplica

| Camada | Negócio (português) | Mecanismo (inglês) |
| --- | --- | --- |
| Rota | `/<recurso>/{id}/<acao>` | `/login`, `/health/ready` |
| Campo JSON | `<campo_do_dominio>` | `page`, `per_page`, `type`, `detail` |
| Enum | `<valor_do_dominio>` | `ok`, `falha` |
| Código de erro | `<DOMINIO>_<MOTIVO>` | `UNAUTHENTICATED`, `INVALID_SIGNATURE` |
| Tabela/coluna | `<tabela_de_negocio>` | `session`, `audit_log`, `created_at` |
| Métrica | `fila_pendentes` | `http_requests_total`, `circuit_open` |
| Texto de tela | rótulo acentuado ("Não apta") | — |
