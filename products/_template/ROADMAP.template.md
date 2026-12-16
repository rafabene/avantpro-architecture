# ROADMAP — <Produto>

> Copiado de `_template`. Um roadmap por produto; o repo de arquitetura não tem
> roadmap global, porque cada produto tem o seu ciclo.

## v0.1 — Fundação

Objetivo: uma conversa real entra, é registrada e alguém consegue responder.

| Item | Entrega |
| --- | --- |
| Contrato | webhook e OpenAPI versionados |
| Ingestão | webhook idempotente, contato e conversa persistidos |
| Inbox | assumir conversa e responder |
| Ambiente | número de teste, túnel, simulador |

## v0.5 — Qualificação

Objetivo: o bot qualifica e entrega ao humano com contexto.

| Item | Entrega |
| --- | --- |
| Bot | fluxo de qualificação com botões |
| Handoff | posse de conversa, fila de espera, SLA |
| Funil | etapa do lead e motivo de perda |

## v1.0 — Cadência

Objetivo: follow-up acontece sem ninguém lembrar.

| Item | Entrega |
| --- | --- |
| Scheduler | fila durável com retry e dead letter |
| Templates | submissão, aprovação e custo por categoria |
| Opt-out | registro com evidência e cancelamento imediato |
| Operação | dashboards de qualidade do número |

## Depois do v1.0

Candidatos, em ordem de valor: integração com ERP (venda faturada), merge de contato
por identidade composta, segundo canal de conversa, multi-tenant.
