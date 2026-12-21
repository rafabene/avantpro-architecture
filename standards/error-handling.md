# Padrão de erros

## Tipos de erro

| Tipo | Significado | HTTP |
| --- | --- | --- |
| validação estrutural | JSON inválido, tipo errado, campo obrigatório ausente | `400` |
| validação semântica | valor válido em forma, inválido no domínio (referência inexistente, valor fora da política) | `422` |
| não autenticado | sem sessão ou sessão expirada | `401` |
| proibido | autenticado, sem permissão para a ação | `403` |
| não encontrado **ou invisível** | não existe, ou existe e o papel não pode ver | `404` |
| conflito | estado mudou desde a leitura: outro ator agiu primeiro | `409` |
| dependência | provedor de canal, LLM ou fila indisponível | `503` |
| interno | bug | `500` |

**`404` para objeto invisível** é deliberado: distinguir "não existe" de "não é seu" permite
enumerar recursos (ADR-018).

## Formato de resposta

RFC 9457 (Problem Details), sempre `application/problem+json`. O `type` deriva do `code`,
em minúsculas e com hífen: `https://<host>/errors/<motivo-com-hifen>`. O exemplo é de erro de
negócio, com o motivo preso ao campo:

```json
{
  "type": "https://<host>/errors/recurso-indisponivel",
  "title": "Recurso indisponível",
  "status": 409,
  "code": "RECURSO_INDISPONIVEL",
  "detail": "O recurso foi tomado por outro pedido.",
  "instance": "/api/v1/<recurso>",
  "errors": [
    { "field": "recurso_id", "code": "INDISPONIVEL", "message": "Não há mais disponibilidade." }
  ]
}
```

Regras:

- `code` é **estável e legível por máquina** — é nele que o front faz `switch`, nunca no
  texto.
- `detail` não contém dado pessoal nem detalhe interno (SQL, stack, nome de tabela), e **é**
  o texto que a tela mostra no erro de topo — escrito para o usuário. `title` é a categoria,
  e não aparece ([frontend](./frontend.md)).
- `errors[]` só para validação de campo, e com **todos** os erros de uma vez: parar no
  primeiro obriga o cliente a reenviar só para descobrir o próximo. JSON malformado não
  tem campo para apontar — aí é `400` sem `errors[]`.
- `errors[].field` é o nome do campo como está no contrato; é por ele que a tela casa o
  erro ([frontend](./frontend.md)). O `errors[].code` serve a log e diagnóstico, **não** à
  lógica da tela, e o `errors[].message` é o texto que a tela mostra junto do campo.
- O `errors[].code` **não** entra no catálogo de erros — o catálogo governa só o `code` de
  topo. Ele diz por que **aquele** campo falhou, e tem dois tipos:
  - **forma** (validação estrutural, `400`): vocabulário fechado da tabela abaixo;
  - **regra de negócio** (`409`/`422`): o motivo do domínio, na família do `code` de topo —
    topo `RECURSO_INDISPONIVEL`, campo `INDISPONIVEL`.
- A validação de campo é **nossa**, não do gerador de código: ver
  [api-design](./api-design.md).

### Sub-códigos de forma

| Sub-código | Quando |
| --- | --- |
| `REQUIRED` | campo obrigatório ausente ou vazio |
| `INVALID_FORMAT` | forma não confere (e-mail, uuid, telefone) |
| `INVALID_VALUE` | forma ok, valor fora do permitido (enum, faixa) |
| `TOO_SHORT` / `TOO_LONG` | tamanho fora do limite do contrato |

Corpo com dois campos errados volta com os dois, nunca com o primeiro:

```json
{
  "type": "https://<host>/errors/validation-failed",
  "title": "Dados inválidos",
  "status": 400,
  "code": "VALIDATION_FAILED",
  "instance": "/api/v1/users",
  "errors": [
    { "field": "email", "code": "REQUIRED", "message": "Informe o e-mail." },
    { "field": "role", "code": "INVALID_VALUE", "message": "Papel inválido." }
  ]
}
```

Sub-código de forma novo entra aqui no mesmo PR que o usa.

## Erro de terceiro

A tradução do erro do provedor para o nosso `code` é **contrato de integração** e vive junto
dele (`packages/contracts/`, no repositório de código) — inclusive o que **não** é erro: código
do provedor que significa "aguarde" vira `200` com `warn`, nunca falha para o cliente.

A regra que sobra para este padrão: **dependência que só enriquece o resultado não interrompe o
fluxo**. Falha de classificador, de resumo ou de mídia acessória segue pelo caminho principal,
com `warn` e alerta — nunca derruba a resposta a quem está esperando.

## O que é erro e o que é mensagem

Recusa decidida pelo **fluxo do produto** não é erro de API: "não envio este dado nesta
etapa" é decisão do fluxo, registrada como evento. Erro é o que quebra contrato técnico.

## Propagação

- Erro de domínio é tipado — um tipo por motivo — e carrega `code`.
- Camada HTTP mapeia tipo → status, sem `if err != nil` espalhado por handler.
- Uma única função traduz erro para `Problem`; handler só a chama.
- Log do erro completo (com `request_id`) no servidor; resposta enxuta ao cliente.

## Retry e idempotência

- `409` de conflito de estado **não** é retry automático: o humano decide.
- `503` de dependência é retry com backoff e idempotency key.
- `500` nunca é retry automático no cliente.
