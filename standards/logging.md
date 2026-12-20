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
| `info` | operação concluída com efeito: registro criado, mensagem enviada |
| `warn` | o sistema se recuperou sozinho: retry, dedupe, espera que se resolve |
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

Cada fluxo acrescenta os seus — **ids sempre, nomes nunca**. O conjunto concreto por fluxo
nasce com o código que loga, e não é repetido aqui: duas listas divergem na primeira mudança.

Regra para id: o id **interno** do nosso domínio vem primeiro; id do provedor entra só quando
é a única forma de reconciliar o evento com o que ele mandou.

## O que logar por evento

- **Webhook recebido**: tipo, ids, resultado do dedupe, duração do processamento.
- **Envio**: provedor, categoria, id do provedor quando ele devolver, custo estimado.
- **Job**: reivindicado, enviado, cancelado **com motivo**, dead letter.
- **Falha de terceiro**: o código do provedor, nunca o corpo inteiro da resposta.
- **Autorização**: `403` e falha de assinatura de webhook — são eventos auditados.

## O que nunca entra no log

Corpo de mensagem, link de mídia, token, senha, e-mail completo, nome de pessoa — ainda mais
de menor —, CPF, payload cru de webhook, `Problem.detail` com dado pessoal. Ver
[ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md) e
[segurança](./seguranca.md).

## Exemplos

```go
// certo: id do nosso domínio, e o id do provedor só para reconciliar
log.InfoContext(ctx, "envio concluído",
    "recurso_id", r.ID, "evento_id", e.ID, "provedor_id", e.ProviderID)

// errado: corpo da mensagem e telefone
log.InfoContext(ctx, "mensagem enviada", "texto", msg.Body, "telefone", contato.Telefone)
```

## Retenção e volume

- A retenção é decisão de LGPD do produto (ADR-019); o número vive lá, não aqui.
- Não logar cada evento SSE; logar apenas conexão, desconexão e erro.
- Log de `debug` em produção exige variável explícita e prazo curto de uso.
