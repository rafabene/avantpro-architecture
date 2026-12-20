# Roadmap — Prospecta

Cadência de entregas, alinhada às decisões de arquitetura. O contrato (OpenAPI e
webhook) vive no repositório de código, em `packages/contracts/`, e nasce junto do
v0.1.

## v0.1 — Fundação

Uma conversa real entra, é classificada por papel e alguém consegue responder.

| Item | Entrega |
| --- | --- |
| Acesso | login por e-mail e senha, papéis e auditoria de ações (ADR-018) |
| Ingestão | webhook idempotente por `wamid`, contato normalizado em E.164 |
| Roteamento | papel do contato resolvido antes de responder: aluno vai para humano (ADR-010) |
| Inbox | assumir conversa com posse atômica, fila por tempo de espera, alerta de SLA (ADR-005) |
| Pendências | SLA estourando, fechamento pendente, presença não marcada, interesse aguardando vaga |
| Ambiente | número de teste da Meta, túnel, simulador de webhook |
| Coexistência | onboarding do número da escola com o app, sync de histórico e consumo de `smb_message_echoes` (ADR-016) |
| Retenção | apagar o que a ADR-019 manda, com prazo por dado — os dois de 30 dias (mídia não usada, data de nascimento) mordem no primeiro mês de uso real |

## v0.5 — Qualificação e agenda

O bot qualifica, oferece horário com vaga real e agenda.

| Item | Entrega |
| --- | --- |
| Playbook | perguntas, textos e opções como configuração em banco (ADR-008) |
| Bot | 3 perguntas (idade, modalidade, experiência) + oferta de 2 horários |
| Turmas | cadastro mínimo de turma com modalidade, faixa etária e capacidade |
| Agendamento | reserva atômica de vaga, um agendamento ativo por aluno (ADR-007) |
| Desvio | FAQ canônico, reencaminhamento único, escalonamento com motivo (ADR-011) |
| Abandono | retomada às 22h e `perdido` por qualificação não concluída |

## v0.75 — Aula e fechamento

A aula acontece, é avaliada e o fechamento tem contexto.

| Item | Entrega |
| --- | --- |
| Lembretes | D-1 às 18h e D-0 às 8h como templates `utility` |
| Presença | agenda do dia; atendente marca compareceu ou faltou; reoferta única em 48h |
| Avaliação | adaptação aprovada ou não apta (3 a 5 anos), com turma recomendada |
| Fechamento | card com até 3 planos, 1 destacado, enviado pelo atendente (uso humano) |
| Matrícula | registro de status; cadência encerrada e jobs cancelados (ADR-010) |

## v1.0 — Cadência e IA de apoio

Follow-up acontece sem ninguém lembrar, e o bot entende melhor o texto livre.

| Item | Entrega |
| --- | --- |
| Scheduler | fila durável com retry, dead letter e revalidação no envio (ADR-003) |
| Follow-up | 24h, 3 dias e 7 dias com script por objeção; pergunta de objeção com botões |
| Aniversário | aula-presente com job de até 12 meses e template `marketing` |
| IA | extração de campos, classificação de objeção e resumo de handoff (ADR-009) |
| Opt-out | dois níveis, com evidência e cancelamento imediato |
| Operação | monitorar quality rating, taxa de opt-out e taxa de fora do roteiro |

## Depois do v1.0

Candidatos, em ordem de valor esperado: aviso automático da lista de interesse,
integração com ERP (venda faturada), transcrição de áudio, segundo canal de conversa,
multi-tenant.

Cada item exige ADR própria — nenhum é extensão automática do escopo do v1.
