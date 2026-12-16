# ADR-004: Go no backend, monorepo com React no frontend

## Status

Proposta

Data: 2026-12-15

## Contexto

O Prospecta precisa de quatro coisas no backend: receber webhook da Meta, expor API
REST para a inbox, rodar o worker de follow-up e falar com a Cloud API. Nada disso
exige ecossistema específico — é HTTP, PostgreSQL e HMAC.

No frontend, a inbox e o kanban são telas de interação rica (ver
[ADR-006](./006-frontend-react-spa.md)).

O backend é uma API REST pequena: qualquer framework de Go atende. Echo entra por
ter o middleware de que este projeto precisa já pronto (recover, request logger, CORS,
timeout) sem gerador de código próprio.

Resta decidir o formato dos repositórios e como o front consome o contrato sem
reintroduzir descompasso de tipos.

## Alternativas consideradas

### Formato dos repositórios

| Opção | Ganho | Custo |
| --- | --- | --- |
| **Monorepo `apps/api` + `apps/web` + `packages/contracts`** | Contrato único; um PR muda back, front e spec juntos | Duas toolchains na CI |
| Repositórios separados por componente | Builds independentes | Contrato duplicado ou sincronizado por artifact |
| Backend com front embutido como submodule | Um clone só | Acoplamento por commit pinado, difícil de reverter |

### Framework HTTP

| Opção | Ganho | Custo |
| --- | --- | --- |
| **Echo v4** | Middleware pronto (recover, CORS, timeout); adotado em APIs REST | Framework completo, um pouco mais opinativo |
| `chi` + `net/http` | Mais próximo do stdlib | Mais middleware para escrever |
| `oapi-codegen` + `chi` | Stubs gerados do contrato com validação | Geração obrigatória antes de compilar |

## Decisão

Monorepo, backend Go com Echo, contrato como fonte da verdade:

```text
avantpro-prospecta/
├── apps/
│   ├── api/                  # Go 1.25
│   │   ├── cmd/server/
│   │   ├── internal/
│   │   │   ├── whatsapp/     # único dono do token e da política de envio
│   │   │   ├── conversation/ # máquina de estados, posse, handoff
│   │   │   ├── followup/     # scheduler e worker
│   │   │   ├── contact/      # normalização E.164
│   │   │   ├── api/          # handlers e camada HTTP
│   │   │   └── whatsapp/     # port.go + pilot/ + meta/ (ADR-017)
│   │   └── migrations/
│   └── web/                  # React + Vite (ADR-006)
├── packages/contracts/
│   ├── openapi.yaml
│   └── events/whatsapp-webhook.v1.md
├── tools/                    # oapi-codegen config
├── Makefile                  # generate, lint, test, e2e
└── lefthook.yml
```

Stack do backend:

- **Echo v4** para HTTP.
- **`pgx` v5** com queries explícitas; `sqlc` se o volume de query justificar.
- **`slog`** com handler `tint` para log estruturado.
- **testcontainers-go** para testes de integração com Postgres, sob build tag
  `integration`.
- **Playwright** para E2E, no lado do front.

Geração de código a partir do contrato:

```text
packages/contracts/openapi.yaml
  → oapi-codegen       → apps/api/internal/api/oapi.gen.go   (tipos + interface de servidor)
  → openapi-typescript → apps/web/src/api/schema.d.ts        (tipos do client)
```

Regras:

1. `make generate` é determinístico e roda na CI com `git diff --exit-code`: contrato
   e código gerado não podem divergir.
2. Nenhum tipo de request/response é escrito à mão dos dois lados.
3. `apps/api` é o único que fala com a Meta; o front nunca vê token.
4. Tempo real: **SSE** do back para o front; envio por `POST /conversations/{id}/messages`.

## Consequências

- A CI precisa de Go e Node. É o custo real desta escolha, pago em cada pipeline.
- Codegen vira etapa obrigatória: quem muda a spec sem rodar `make generate` quebra a
  CI. É intencional — é o que impede drift de contrato.
- O front não compartilha tipos diretamente com o back; recebe tipos gerados de um
  documento único, que sobrevive à troca de framework dos dois lados.
- **Gatilho de revisão**: necessidade de processamento pesado de mídia (áudio/imagem)
  em volume — aí o worker sai para um serviço separado.
