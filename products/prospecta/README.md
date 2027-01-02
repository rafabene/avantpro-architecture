# Prospecta

CRM conversacional com WhatsApp como canal principal. Capta lead, qualifica com bot,
entrega a conversa para um humano e executa cadência de follow-up.

- **Job principal**: nenhum lead fica sem resposta e nenhum follow-up fica esquecido.
- **Uso**: interno, um cliente, single-tenant (não é SaaS).
- **Canal**: WhatsApp Cloud API oficial (Meta).
- **Repositório de código**: [`avantpro-prospecta`](https://github.com/rafabene/avantpro-prospecta) (monorepo `apps/api` + `apps/web`).

## Índice

- [Processo](./negocio/processo.md) — fluxo, estados, tempos e métricas
- [Regras](./negocio/regras.md) — políticas que o sistema faz cumprir
- [Roteiros](./negocio/roteiros.md) — copy das mensagens, com marcadores
- [Exemplos](./negocio/exemplos.md) — cenários de conversa como critério de aceite
- [Interface](./interface.md) — telas, operações e recusas visíveis
- [Arquitetura](./arquitetura.md) — como o sistema funciona
- [Roadmap](./ROADMAP.md) — cadência de entregas
- **Execução**: [Project Prospecta](https://github.com/users/rafabene/projects/3) — backlog, fases e status

## Estrutura

```text
negocio/         # o que a escola decide: processo, regras e roteiros
adr/             # decisões de arquitetura, numeradas
interface.md     # telas, operações e recusas visíveis
arquitetura.md   # como o sistema funciona
ROADMAP.md       # cadência de entregas
```

Business e arquitetura ficam separados de propósito: regra de negócio muda por
vontade da escola, decisão de arquitetura muda por motivo técnico.

## Escopo do v1

| Dentro | Fora |
| --- | --- |
| Inbox compartilhada com posse de conversa | Multi-tenant / SaaS |
| Bot de qualificação com handoff para humano | Visão única de cliente (CDP) |
| Aula experimental: vaga, comparecimento, avaliação | Integração com ERP / venda faturada |
| Cadência de follow-up durável, inclusive aniversário | Outros canais (Instagram, e-mail, SMS) |
| Captação via click-to-WhatsApp, palavra-chave e QR | Gestão de mídia paga |
| Atribuição de lead por `referral` da Meta | App mobile |
| Opt-in / opt-out com evidência (LGPD) | Matrícula com contrato ou cobrança |
| Roteamento por papel: aluno vai para humano | Atendimento de aluno matriculado (frequência, reposição) |

## Execução

O board vive no [Project Prospecta](https://github.com/users/rafabene/projects/3) e segue o
[padrão de execução](../../standards/execucao.md): colunas, hierarquia de filhas, views e
automação estão lá.

O que é deste board: os campos `Fase`, `Área`, `Tamanho`, `ADR` e `Alvo`, com a `Fase`
acompanhando o [ROADMAP](./ROADMAP.md).

## Negócio

- [Processo](./negocio/processo.md) — fluxo, estados, tempos e métricas
- [Regras](./negocio/regras.md) — políticas que o sistema faz cumprir
- [Roteiros](./negocio/roteiros.md) — copy das mensagens, com marcadores
- [Exemplos](./negocio/exemplos.md) — cenários de conversa como critério de aceite

## Interface

- [interface.md](./interface.md) — telas mínimas por versão, operações e recusas visíveis

## Decisões de arquitetura

| ADR | Assunto | Status |
| --- | --- | --- |
| [001](./adr/001-whatsapp-cloud-api.md) | WhatsApp Cloud API oficial | Proposta |
| [002](./adr/002-identidade-por-telefone-e164.md) | Telefone E.164 como identidade | Proposta |
| [003](./adr/003-scheduler-duravel-de-follow-up.md) | Scheduler durável de follow-up | Proposta |
| [004](./adr/004-stack-go-react-monorepo.md) | Go no back, monorepo, contract-first | Proposta |
| [005](./adr/005-handoff-bot-humano.md) | Handoff bot → humano | Proposta |
| [006](./adr/006-frontend-react-spa.md) | Frontend React SPA com SSE | Proposta |
| [007](./adr/007-reserva-atomica-de-vaga.md) | Reserva atômica de vaga | Proposta |
| [008](./adr/008-playbook-configuravel.md) | Playbook como configuração em banco | Substituída por [024](./adr/024-playbook-de-versao-unica.md) |
| [009](./adr/009-bot-deterministico-com-ia-de-apoio.md) | Bot determinístico com IA de apoio | Proposta |
| [010](./adr/010-roteamento-por-papel.md) | Roteamento por papel e silêncio para matriculado | Proposta |
| [011](./adr/011-desvio-do-roteiro.md) | Desvio do roteiro e escalonamento | Proposta |
| [012](./adr/012-lista-de-interesse.md) | Lista de interesse como entidade própria | Proposta |
| [013](./adr/013-fronteira-com-sisdanca.md) | Fronteira com o SisDança; integração fora do v1 | Proposta |
| [014](./adr/014-agenda-no-banco.md) | Agenda no banco, sem Cal.com e sem Google bidirecional | Proposta |
| [015](./adr/015-fronteira-de-confianca.md) | Fronteira de confiança: texto nunca é comando | Proposta |
| [016](./adr/016-coexistencia-app-e-api.md) | Coexistência: app e Cloud API no mesmo número | Proposta |
| [017](./adr/017-provedor-pilot-status.md) | Provedor: agregador no piloto, API própria depois | Proposta |
| [018](./adr/018-autenticacao-e-papeis.md) | Autenticação, autorização e papéis | Proposta |
| [019](./adr/019-lgpd-retencao-e-eliminacao.md) | Dados pessoais, retenção e eliminação (LGPD) | Proposta |
| [020](./adr/020-front-embutido-no-binario.md) | Front embutido no binário Go | Proposta |
| [021](./adr/021-idioma-de-identificador.md) | Idioma do identificador: negócio em PT, mecanismo em EN | Proposta |
| [022](./adr/022-default-de-configuracao.md) | Default de configuração no `.env.example`, sem fallback no código | Proposta |
| [023](./adr/023-sla-como-dado-do-playbook.md) | SLA de atendimento como dado do playbook | Proposta |
| [024](./adr/024-playbook-de-versao-unica.md) | Playbook de versão única, editado no lugar | Proposta |

## Operação

- [Implantação do número (coexistência)](./runbooks/implantacao-numero.md)

## Contratos

Contrato de API e de eventos vivem no repositório de código, em
`packages/contracts/`. O comportamento que eles precisam respeitar está em
[arquitetura.md](./arquitetura.md) e nas ADRs.

## Links

TBD — projeto no Jira e ambientes.
