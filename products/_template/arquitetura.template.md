# <Produto> — Arquitetura

## Contexto

> Que problema existe, quais restrições (técnicas, de negócio, regulatórias) e o
> que está fora de escopo. Um parágrafo direto, sem marketing.

## Visão de componentes

```mermaid
flowchart LR
  U[Usuário] --> W[Web]
  W --> A[API]
  A --> D[(Banco)]
  A --> X[Integração externa]
```

> Substitua o diagrama pelo real. Um diagrama por visão: contexto, containers,
> fluxo de dados. Não misture níveis no mesmo desenho.

## Fluxos principais

### <Fluxo 1>

1. passo
2. passo

> Descreva o caminho feliz e, em seguida, os modos de falha com o comportamento
> esperado. É aqui que se descobre se o contrato está completo.

## Dados

> Entidades, retenção, dados sensíveis (LGPD), backup e restauração.

## Integrações

| Sistema | Direção | Protocolo | Contrato |
| --- | --- | --- | --- |
| | | | |

## Ambientes

| Ambiente | URL | Observações |
| --- | --- | --- |
| | | |

## Automação e IA

> O bot conduz o fluxo com texto fixo, ou usa modelo de linguagem? Se usar IA, o que
> ela pode e o que nunca pode fazer? Onde está o fallback quando a confiança é baixa?
> Registre a decisão em ADR e resuma aqui o comportamento observável.

## Riscos e dívidas conhecidas

> O que está frágil hoje e o gatilho que obriga a resolver. Dívida sem gatilho é
> desejos, não risco.
