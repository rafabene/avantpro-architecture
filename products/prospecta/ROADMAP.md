# Roadmap — Prospecta

Cadência de entregas, alinhada às decisões de arquitetura. O contrato (OpenAPI e
webhook) vive no repositório de código, em `packages/contracts/`, e nasce junto do
v0.1.

## v0.1 — Fundação

Uma conversa real entra, chega à fila e alguém consegue responder. Ainda não há bot:
a conversa nova nasce aguardando humano. A fase é validada em desenvolvimento, e o provedor real, com o
número de teste por um túnel; a escola começa a usar no fim da v0.5.

| Item | Entrega |
| --- | --- |
| Acesso | login por e-mail e senha, papéis e auditoria de ações (ADR-018) |
| Ingestão | webhook idempotente por `wamid`, contato normalizado em E.164 |
| Inbox | assumir conversa com posse atômica, fila por tempo de espera, alerta de SLA; sem bot, a conversa nova nasce aguardando humano (ADR-005) |
| Pendências | a lista derivada, com o único tipo que a v0.1 tem de onde derivar: SLA estourando. Os outros tipos chegam com a fase que os origina |
| Ambiente | número de teste da Meta, túnel, simulador de webhook |
| Coexistência | consumo de `smb_message_echoes` (ADR-016); o número da escola só é conectado no fim da v0.5 |
| Retenção | apagar o que a ADR-019 manda, começando pelo que a v0.1 guarda: histórico de conversa, e nome e idade do aluno. Os outros prazos entram com o dado que os origina |

## v0.5 — Qualificação e agenda

O bot qualifica, oferece horário com vaga real e agenda.

| Item | Entrega |
| --- | --- |
| Scheduler | fila durável com retry, dead letter e revalidação no envio (ADR-003): a retomada desta fase e os lembretes da próxima dependem dele |
| Playbook | perguntas, textos e opções como configuração em banco (ADR-024) |
| Bot | 4 perguntas (idade, nome do aluno, modalidade, experiência) + oferta de 1 ou 2 horários; ligado em produção só no fim da fase |
| Roteamento | papel do contato resolvido antes de responder: aluno vai para humano. Os alunos atuais entram por carga inicial (ADR-010, ADR-013) |
| Opt-out | dois níveis (`SAIR` e `SEM OFERTAS`), processado antes do roteamento para qualquer papel, com evidência e cancelamento imediato |
| Turmas | cadastro mínimo de turma com modalidade, faixa etária e capacidade |
| Agendamento | reserva atômica de vaga, um agendamento ativo por aluno (ADR-007) |
| Desvio | FAQ canônico, reencaminhamento único, escalonamento com motivo (ADR-011) |
| Abandono | retomada às 22h e `perdido` por qualificação não concluída |
| Lista de interesse | quem não tem turma ou vaga fica registrado, com motivo e faixa (ADR-012) |
| Mídia | mídia recebida baixada para o nosso storage e exibida na inbox (ADR-017, ADR-019) |
| Pendências | interesse aguardando vaga, follow-up cancelado sem substituto, reconciliação semanal |
| Operação | métricas e alertas da fila e do envio, com quality rating e taxa de opt-out, e leitura do `circuitOpen` |
| Homologação e produção | no fim da fase, antes de ligar o bot: hospedagem, deploy por tag, backup e runbook de incidente; em produção, o onboarding do número da escola com o app e o sync de histórico (ADR-016) |

## v0.75 — Aula e fechamento

A aula acontece, é avaliada e o fechamento tem contexto.

| Item | Entrega |
| --- | --- |
| Lembretes | D-1 às 18h e D-0 2h antes da aula, com piso às 8h, como templates `utility` |
| Presença | agenda do dia; atendente marca compareceu ou faltou; reoferta única em 48h |
| Avaliação | adaptação aprovada ou não apta (3 a 5 anos), com turma recomendada |
| Fechamento | conduzido pelo atendente: registrar objeção e matrícula |
| Matrícula | registro de status; cadência encerrada e jobs cancelados (ADR-010) |
| Pendências | fechamento pendente, presença não marcada, não aprovada aguardando comunicação, retorno de criança não apta |

## v1.0 — Cadência e IA de apoio

Follow-up acontece sem ninguém lembrar, e o bot entende melhor o texto livre.

| Item | Entrega |
| --- | --- |
| Follow-up | 20h, 4 dias e 7 dias com script por objeção; pergunta de objeção com botões |
| Aniversário | aula-presente com job de até 12 meses e template `marketing` |
| IA | extração de campos, classificação de objeção e resumo de handoff (ADR-009) |
| Opt-in | evidência por contato; sem ela, marketing não sai |
| Operação | monitorar a taxa de fora do roteiro |

## Depois do v1.0

Candidatos, em ordem de valor esperado: aviso automático da lista de interesse,
integração com ERP (venda faturada), transcrição de áudio, segundo canal de conversa,
multi-tenant.

Cada item exige ADR própria — nenhum é extensão automática do escopo do v1.
