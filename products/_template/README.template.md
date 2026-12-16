# <Produto>

> Copie este diretório para `products/<produto>` e renomeie os arquivos `*.template.md`
> (mantendo o nome sem sufixo). Apague as citações em bloco ao preencher.

## Escopo

> Qual problema este produto resolve, para quem, e o que explicitamente não faz
> parte dele.

## Repositórios de código

| Repositório | Papel | Estado |
| --- | --- | --- |
| TBD | | |

> Enquanto a divisão front/back não estiver decidida, registre a intenção aqui:
> monorepo com `apps/api` + `apps/web`, ou repositórios separados. Quando a decisão
> for tomada, ela vira ADR e esta tabela é atualizada.

## Decisões

| ADR | Assunto | Status |
| --- | --- | --- |
| | | |

## Negócio

- `negocio/processo.md` — fluxo, estados, tempos e métricas
- `negocio/regras.md` — políticas que o sistema faz cumprir
- `negocio/roteiros.md` — copy das mensagens

Arquitetura do sistema: `arquitetura.md`.

## Contratos

> Contratos (OpenAPI, eventos) vivem no repositório de código. Aqui ficam apenas as
> invariantes que o contrato precisa respeitar e o link para ele, quando existir.

## Operação

> Crie `runbooks/` quando o procedimento existir de fato: subir local, deploy,
> rollback, integração externa. Runbook escrito antes do sistema é prosa com detalhe
> inventado — e será seguido por alguém.

## Links

> Jira, painéis, ambientes. Ticket vai aqui, nunca dentro de uma ADR.
