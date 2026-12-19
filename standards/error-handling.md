# Padrão de erros

## Tipos de erro

| Tipo | Significado | HTTP |
| --- | --- | --- |
| validação estrutural | JSON inválido, tipo errado, campo obrigatório ausente | `400` |
| validação semântica | valor válido em forma, inválido no domínio (vaga inexistente, quarto plano) | `422` |
| não autenticado | sem sessão ou sessão expirada | `401` |
| proibido | autenticado, sem permissão para a ação | `403` |
| não encontrado **ou invisível** | não existe, ou existe e o papel não pode ver | `404` |
| conflito | estado mudou desde a leitura: posse tomada, vaga ocupada | `409` |
| dependência | Meta/agregador/LLM indisponível | `503` |
| interno | bug | `500` |

**`404` para objeto invisível** é deliberado: distinguir "não existe" de "não é seu" permite
enumerar recursos (ADR-018).

## Formato de resposta

RFC 9457 (Problem Details), sempre `application/problem+json`:

```json
{
  "type": "https://prospecta/errors/turma-sem-vaga",
  "title": "Turma sem vaga",
  "status": 409,
  "code": "TURMA_SEM_VAGA",
  "detail": "A última vaga foi ocupada por outra conversa.",
  "instance": "/api/v1/agendamentos",
  "errors": [
    { "field": "turma_id", "code": "SEM_VAGA", "message": "Turma sem vaga disponível." }
  ]
}
```

Regras:

- `code` é **estável e legível por máquina** — é nele que o front faz `switch`, nunca no
  texto.
- `detail` não contém dado pessoal nem detalhe interno (SQL, stack, nome de tabela).
- `errors[]` só para validação de campo, e com **todos** os erros de uma vez: parar no
  primeiro obriga o cliente a reenviar só para descobrir o próximo. JSON malformado não
  tem campo para apontar — aí é `400` sem `errors[]`.
- `errors[].field` é o nome do campo como está no contrato. `errors[].code` é
  **sub-código de campo** e **não** entra no catálogo de erros: o catálogo governa só o
  `code` de topo. O sub-código sai do vocabulário abaixo, não da cabeça de quem escreve o
  handler.
- A validação de campo é **nossa**, não do gerador de código: ver
  [api-design](./api-design.md).

### Sub-códigos de campo

| Sub-código | Quando |
| --- | --- |
| `REQUIRED` | campo obrigatório ausente ou vazio |
| `INVALID_FORMAT` | forma não confere (e-mail, uuid, telefone) |
| `INVALID_VALUE` | forma ok, valor fora do permitido (enum, faixa) |
| `TOO_SHORT` / `TOO_LONG` | tamanho fora do limite do contrato |

Sub-código novo entra aqui no mesmo PR que o usa.

## Erro de terceiro

| Origem | Tradução |
| --- | --- |
| `META_OUTSIDE_24H_WINDOW` | `409` com `JANELA_FECHADA` e a instrução "use template" |
| `META_TEMPLATE_NOT_APPROVED` | `422` com `TEMPLATE_NAO_APROVADO` |
| `NUMBER_BLOCKED` / `number.disconnected` | `503` com `CANAL_INDISPONIVEL` + alerta |
| `131060` (unsupported) | **não é erro**: `200`, `warn`, aguardar reenvio da Meta |
| timeout do provedor | `503` com `PROVEDOR_INDISPONIVEL` e retry com idempotência |
| falha do LLM | não interrompe: segue com pergunta fechada e registra `warn` |

## O que é erro e o que é mensagem

Recusa de negócio do **bot** não é erro de API: "não posso enviar preço na qualificação" é
uma decisão do fluxo, registrada como evento. Erro é o que quebra contrato técnico.

## Propagação

- Erro de domínio é tipado (`ErrSemVaga`, `ErrPosseDeOutro`) e carrega `code`.
- Camada HTTP mapeia tipo → status, sem `if err != nil` espalhado por handler.
- Uma única função traduz erro para `Problem`; handler só a chama.
- Log do erro completo (com `request_id`) no servidor; resposta enxuta ao cliente.

## Retry e idempotência

- `409` de conflito de estado **não** é retry automático: o humano decide.
- `503` de dependência é retry com backoff e idempotency key.
- `500` nunca é retry automático no cliente.
