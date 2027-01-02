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

O teste rápido: se a frase começa com "o cliente vai oferecer" ou "quantas vezes a pessoa
pode", é negócio.

Uma ADR não descreve implementação. Um `arquitetura.md` não decide nada novo: se uma
explicação começa com "optamos por", ela pertence a uma ADR.

## ADR

- Numeração sequencial de três dígitos, por produto, nunca reaproveitada.
- Nome do arquivo: `NNN-titulo-em-kebab-case.md`.
- O `000-template.md` do produto é copiado, nunca editado.
- ADR `Proposta` pode ser emendada no lugar, e o texto diz o que mudou e por quê. ADR `Aceita` não
  é editada: correção vira nova ADR que substitui a anterior.
- Sem chave de ticket no texto.

## O que o documento não carrega

- **Especificação visual**: layout, componente e espaçamento pertencem ao código do front.
- **Detalhe de implementação**: componente, hook, estado local, estilo, acessibilidade e
  responsividade vivem no código, onde são testáveis.
- **Imagem binária**: wireframe, quando existir, entra como link para a ferramenta ou para o
  código — nunca como arquivo no repositório.

## Diagramas

Mermaid dentro do markdown, para que o diff continue legível:

```mermaid
flowchart LR
  A[Cliente] --> B[API]
  B --> C[(Banco)]
```
