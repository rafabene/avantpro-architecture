# Padrão de API REST

## Versionamento e URL

- Prefixo `/api/v1`; mudança que quebra compatibilidade abre `/api/v2`.
- Recursos de negócio no **plural**, em **português**, **ASCII e sem acento**. A lista de
  recursos reais é o contrato (`packages/contracts/`), não esta página.
- Recurso de **mecanismo** fica em inglês: `/health/ready`. A fronteira é o
  [glossário](./glossario.md) ([ADR-021](../products/prospecta/adr/021-idioma-de-identificador.md)).
- **Ação de mecanismo sem recurso a nomear fica como verbo**: `/login`, `/logout`. Ação de
  **negócio** nunca: ela é sub-recurso do que muda — `POST /<recurso>/{id}/<acao>`.
- O próprio ator usa `me` no lugar do id (`/users/me/password`). `me` é mecanismo, e não
  aparece em rota de negócio.
- **Empréstimo naturalizado fica**: `/follow-ups`, não a tradução forçada. A lista do que é
  empréstimo está no vocabulário do produto.
- Compostos com hífen (`/dois-termos`), nunca camelCase nem underline.
- Ação que não é CRUD entra como sub-recurso por `POST`, nunca como verbo no lugar do recurso.
- **A regra vale para a nossa API, não para a de terceiros**: `/v1/messages` do provedor
  continua exatamente como ele publica.

## Formato de dados

| Item | Regra |
| --- | --- |
| Campos de negócio | `snake_case`, português, ASCII sem acento (`data_nascimento`, `valor_total`) |
| Campos de mecanismo | `snake_case`, inglês (`page`, `per_page`, `total`, `created_at`) |
| IDs | UUID (v7 quando gerado por nós) |
| Datas | RFC 3339 com offset explícito |
| Dinheiro | inteiro em centavos |
| Enums de negócio | `snake_case`, português, ASCII, valores fechados e documentados |

## Envelope

```json
{ "data": { "id": "..." } }
```

```json
{ "data": [ { "id": "..." } ], "meta": { "page": 1, "per_page": 20, "total": 150 } }
```

- Recurso único: `data` é objeto.
- Coleção: `data` é lista, com `meta`.
- Sem retorno: `204`, sem corpo.
- Erro: `application/problem+json` ([erros](./error-handling.md)), **nunca** dentro do
  envelope `data`.

## Status

| Código | Uso |
| --- | --- |
| `200` | leitura e atualização com corpo |
| `201` | criação, com `Location` |
| `204` | delete e ação sem corpo |
| `400` / `422` | estrutura × semântica |
| `401` / `403` / `404` / `409` | ver [erros](./error-handling.md) |
| `429` | limite de taxa, com `Retry-After` |
| `503` | dependência indisponível |

Método errado em rota de API responde **`404`**, não `405`: o par (método, caminho) que não
está declarado **não é rota**, então o verbo errado responde igual ao caminho inexistente.
Não é para esconder a superfície — o bundle do front carrega os caminhos; é que rota não
declarada não existe.

## Idempotência

`POST` que cria ou dispara efeito externo aceita `Idempotency-Key`:

- obrigatório onde o efeito é externo e repetir custa: envio e disparo de cadência;
- a chave é derivada de dados **estáveis do domínio**, nunca de timestamp nem de texto (a composição de cada rota é decisão do produto);
- repetição com a mesma chave e mesmo corpo devolve a resposta original;
- mesma chave com corpo diferente → `409`.
- `Idempotency-Key` do cliente é **diferente** da idempotência de webhook recebido.

## Atualização

- `PUT`: substituição completa.
- `PATCH`: atualização parcial com JSON Merge Patch (`application/merge-patch+json`), o certo
  para transição de estado de um recurso.

## Paginação

Sempre com `per_page` (máximo 100, padrão 20) e `meta.per_page`. Há duas formas:

- **por chave (cursor)**: lista que recebe linha nova enquanto alguém a lê — mensagens,
  pendências, auditoria. Com deslocamento, a linha que entra no meio faz outra se repetir ou sumir.
- **por página** (`page`, `meta.page`, `meta.total`): lista estável, em que ir direto a uma página
  faz sentido.

O nome do parâmetro do cursor é do contrato.

## Ordenação e filtro

`sort` com `-` para descendente (`sort=-created_at`); filtros por campo explícito
(`state`, `status`, `<campo>_id`). Sem filtro livre em coluna arbitrária.

## Autenticação e cabeçalhos

- Sessão por cookie `__Host-`, CSRF por cabeçalho em métodos que mudam estado
  ([segurança](./seguranca.md)).
- Serviço (worker, integração) usa credencial própria, com escopo separado, e não acessa
  rotas de sessão.
- `X-Request-Id` aceito na entrada e sempre ecoado na resposta.

## Tempo real

- Um canal de eventos (SSE) com `Last-Event-ID`, filtrado por papel, sem timeout de escrita.
  A rota concreta é contrato do produto.
- A escrita continua `POST`; o canal só empurra `{tipo, id}`, e o cliente busca o objeto.

## Contrato

- A spec OpenAPI vive no repositório de código e é a fonte da verdade dos tipos.
- O contrato é validado na CI: rota sem spec quebra o build.
- Resposta de erro documentada em **todas** as rotas, não só nas felizes.
- **`format` fica no corpo de saída, não no de entrada.** O gerador transforma `format`
  do corpo de entrada num tipo que valida no decode: um e-mail malformado derruba o parse
  inteiro e o erro perde o campo, o que impede devolver `errors[]` completo
  ([error-handling](./error-handling.md)). Corpo de entrada usa `string` e a validação
  fica no handler.

### Documentação exposta pela API

| Rota | Regra |
| --- | --- |
| `GET /api/openapi.json` | serve a spec embutida no binário; **registrado só em desenvolvimento**, como o visualizador |
| `GET /api/docs` | visualizador, **registrado apenas em desenvolvimento** |

- **Visualizador não vai para produção**: schema exposto é mapa para quem procura rota
  esquecida. Em `production` a rota responde 404, não "desligada com mensagem".
- **A spec também não.** O mesmo argumento vale para o JSON: a spec é o inventário da
  superfície, e ninguém de fora precisa dela — o front é embutido e usa os tipos em tempo de
  build. Não é fronteira de segurança (o bundle carrega os caminhos); é não entregar de
  graça o que ninguém pede.
- **Tecnologia**: Swagger UI (`swagger-ui-dist`), vendorizado no repositório de código; a
  versão vive em `docs.VersaoSwagger`, nunca em documento.
- **Sem CDN**: vendorizado com versão fixa, porque rede sem saída para internet é justamente
  onde a documentação faz falta. Atualizar é PR; o `LICENSE` (Apache 2.0) fica junto dos
  arquivos.
- **Rota de docs dentro de `/api`**: fora desse prefixo ela cai no fallback da SPA e o
  sintoma é página em branco, não 404.
