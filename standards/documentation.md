# Padrões de documentação

## Tipos de documento

| Tipo | Responde | Onde fica |
| --- | --- | --- |
| ADR | o que decidimos sobre a arquitetura e por quê | `products/*/adr/` |
| Processo | como o negócio atende, do primeiro contato ao fim | `products/*/negocio/processo.md` |
| Regras | quais políticas o sistema faz cumprir | `products/*/negocio/regras.md` |
| Roteiros | o que se diz em cada mensagem | `products/*/negocio/roteiros.md` |
| Arquitetura | como o produto funciona | `products/*/arquitetura.md` |
| Interface | o que a tela garante e recusa | `products/*/interface.md` |
| Contrato | qual é o acordo entre componentes | repositório de código, `packages/contracts/` |
| Runbook | o que fazer quando | `products/*/runbooks/` |

## O que qualifica como ADR

Uma decisão merece ADR quando muda **estrutura, interface, modelo de dados, integração
ou característica operacional**, e continua válida se o negócio mudar de preço,
promessa ou público.

Não é ADR, mesmo quando tem consequência técnica:

- regra de negócio ("uma reoferta após falta") → `negocio/regras.md`
- promessa comercial ("aula de presente no aniversário") → `negocio/regras.md`, com
  parágrafo "Por quê"
- escopo de produto ("o que entra no v1") → `README.md` do produto

O teste rápido: se a frase começa com "a escola vai oferecer" ou "quantas vezes o
aluno pode", é negócio.

Uma ADR não descreve implementação. Um `arquitetura.md` não decide nada novo: se uma
explicação começa com "optamos por", ela pertence a uma ADR.

## ADR

- Numeração sequencial de três dígitos, por produto, nunca reaproveitada.
- Nome do arquivo: `NNN-titulo-em-kebab-case.md`.
- O `000-template.md` do produto é copiado, nunca editado.
- ADR aceita não é editada: correção vira nova ADR que substitui a anterior.
- Sem chave de ticket no texto.

## Diagramas

Mermaid dentro do markdown, para que o diff continue legível:

```mermaid
flowchart LR
  A[Cliente] --> B[API]
  B --> C[(Banco)]
```
