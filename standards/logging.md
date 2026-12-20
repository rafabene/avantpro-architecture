# Padrão de logging

## Formato

- **Produção**: JSON estruturado, uma linha por evento, em `stdout`. Sem arquivo local.
- **Desenvolvimento**: texto colorido (`tint`), mesma estrutura de campos.
- Biblioteca única (`log/slog`) atrás de um pacote próprio: nenhum `fmt.Println`, nenhum
  `log.Printf` espalhado.

## Níveis

| Nível | Regra de decisão |
| --- | --- |
| `debug` | detalhe de execução; nunca ligado em produção |
| `info` | operação de negócio concluída: lead criado, mensagem enviada, aula registrada |
| `warn` | o sistema se recuperou sozinho: retry, dedupe, `131060`, template sem janela |
| `error` | exige alguém: falha de envio, banco indisponível, webhook com assinatura inválida |

Regra única: **"o sistema se recuperou sozinho?"** Sim → `warn`. Não → `error`.

## Campos obrigatórios

| Campo | Origem |
| --- | --- |
| `time` | RFC 3339 com offset |
| `level`, `msg` | biblioteca |
| `service` | `api`, `worker` |
| `request_id` | header de entrada ou gerado na borda; ecoado na resposta |

## Campos por contexto

| Contexto | Campos |
| --- | --- |
| Conversa | `conversation_id`, `contact_id`, `lead_id` |
| Mensagem | `message_id`, `wamid`, `direction`, `type` |
| Template | `template_id`, `category`, `janela_aberta` |
| Follow-up | `follow_up_id`, `rule`, `attempt`, `scheduled_for` |
| Webhook | `provider`, `event_type`, `dedupe` (`novo`/`repetido`) |
| Autenticação | `user_id`, `action` (`login`, `logout`, `reset`) |

IDs sempre; nomes nunca.

## O que logar por evento

- **Webhook recebido**: tipo, ids, resultado do dedupe, duração do processamento.
- **Envio**: provider, categoria, `wamid` quando chegar, custo estimado.
- **Job**: reivindicado, enviado, cancelado **com motivo** (`sem_vaga`, `opt_out`,
  `matricula`), dead letter.
- **Falha de terceiro**: código do provedor (`META_OUTSIDE_24H_WINDOW`,
  `NUMBER_BLOCKED`), nunca o corpo inteiro da resposta.
- **Autorização**: `403` e falha de assinatura de webhook — são eventos auditados.

## O que nunca entra no log

Corpo de mensagem, `mediaLink`, token, senha, e-mail completo, nome da criança, CPF,
payload cru de webhook, `Problem.detail` com dado pessoal. Ver
[ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md) e
[segurança](./seguranca.md).

E-mail completo é regra **do log**: a auditoria guarda o endereço alegado na falha de login,
com leitura restrita e outra retenção ([dados e migrações](./dados-e-migracoes.md)).

## Exemplos

```go
// certo
log.InfoContext(ctx, "mensagem enviada",
    "conversation_id", c.ID, "message_id", m.ID, "wamid", m.WAMID,
    "category", "marketing", "template_id", tpl.ID)

// errado: corpo da mensagem e telefone
log.InfoContext(ctx, "mensagem enviada", "texto", msg.Body, "telefone", contact.Phone)
```

## Retenção e volume

- 90 dias de retenção, sem PII (ADR-019).
- Não logar cada evento SSE; logar apenas conexão, desconexão e erro.
- Log de `debug` em produção exige variável explícita e prazo curto de uso.
