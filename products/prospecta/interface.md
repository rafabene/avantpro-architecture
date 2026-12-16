# Prospecta — Interface

O que cada tela precisa **garantir e recusar**. Não é especificação visual: layout,
componente e espaçamento pertencem ao `apps/web`. Aqui ficam as operações e as recusas
que a UI tem que tornar visíveis — sem elas, a regra de negócio morre na tela.

Sem imagem neste repositório. Se houver desenho, é link para Figma ou para o código.

## Telas mínimas por versão

| Versão | Tela | Usuário | Para quê |
| --- | --- | --- | --- |
| v0.1 | **Inbox** | atendente | ver conversas, assumir, responder, ver papel do contato |
| v0.5 | **Turmas e vagas** | escola | abrir e fechar vaga, ver ocupação real |
| v0.5 | **Playbook** | escola | editar perguntas, textos e categoria de template; publicar versão |
| v0.5 | **Lista de interesse** | atendente | consultar por faixa etária e modalidade |
| v0.75 | **Presença e avaliação** | atendente | marcar compareceu ou faltou, registrar nível e turma recomendada |
| v0.75 | **Fechamento** | atendente | enviar card de planos, registrar objeção e matrícula |
| v1.0 | **Métricas** | escola | funil, no-show, fora do roteiro, tempo de espera |

## Operações por tela

### Inbox

- Ver a fila ordenada por **tempo de espera**, não por chegada da mensagem.
- Assumir a conversa (operação atômica) e liberar.
- Ver **papel do contato** (aluno, ex-aluno, lead, desconhecido) e o SLA correndo.
- Ver resumo do que já foi qualificado, gerado pela IA no handoff.
- Enviar mensagem de texto livre.
- Pedir o **card de planos** (até 3, um destacado).
- Marcar presença ou falta, registrar avaliação e matrícula.
- Registrar objeção quando o bot não classificou.
- Encerrar a conversa.

### Turmas e vagas

- Criar turma: modalidade, dia, horário, faixa etária, capacidade.
- Ver **ocupação real** (`available_seats` derivado, não contador manual).
- Ver reservas de aula experimental que ocupam vaga e ainda não compareceram — é o
  que explica a turma "cheia" com lugar vazio.

### Playbook

- Editar perguntas, textos, opções e **categoria de template** de cada mensagem.
- Publicar versão; conversa em andamento termina na versão com que começou.
- Ver quais mensagens exigem template aprovado e quais ainda não foram aprovados.

### Presença e avaliação

- Marcar compareceu ou faltou.
- Registrar nível, turma recomendada e observações da aula.
- **Remarcar aula**: cancelar os lembretes D-1 e D-0 antigos e criar os novos a partir
  da nova data — nunca deixar lembrete da data anterior.

### Fechamento e follow-up

- Enviar o card de planos sob demanda (bloqueado fora da janela, com o motivo).
- Registrar a objeção quando o bot não classificou.
- **Ver a cadência agendada** da conversa: o que vai sair, quando e com qual script.
- **Cancelar** um follow-up pendente (caso real: "estou viajando, me chama dia 20").
- **Reagendar** um follow-up, respeitando a âncora do 7º dia.
- Encerrar o fechamento sem matrícula, que é o que inicia a cadência.

## Recusas visíveis

Cada linha de `regras.md` precisa de contrapartida na tela. Recusa sem explicação vira
chamado de suporte.

| O sistema recusa | O que a UI mostra |
| --- | --- |
| Turma lotada | a turma não aparece na oferta; se esgotar durante a conversa, aviso "sem vaga, escolha outro horário" e, sem nenhuma restante, oferta de registrar interesse |
| Turma lotada, atendente | permite vaga extra **somente** com registro de autorização e motivo; lotação aparece negativa, nunca escondida |
| Só um horário com vaga | oferta mostra um único horário, sem opção fantasma |
| Quarto plano | botão de adicionar desabilitado com "máximo 3 planos, 1 destacado" |
| Enviar preço exato na qualificação | não existe campo de texto livre no bot; o playbook é o único caminho |
| Contato sem opt-in | etiqueta "sem opt-in" e envio de marketing bloqueado |
| Marketing para matriculado | etiqueta "aluno", automações desligadas, aviso de que quem responde é humano |
| `perdido` sem motivo | modal exige motivo antes de confirmar |
| Dois agendamentos ativos | mostra o agendamento existente e oferece cancelar para criar outro |
| Envio em conversa de outro atendente | compositor desabilitado com "assumida por [nome]" |
| Mensagem fora da janela de 24h | compositor bloqueado com "fora da janela: use o template [nome]" |
| Follow-up agendado para data que não interessa | lista de pendentes com cancelar e reagendar; cancelamento pede motivo |

## Estados de degradação

| Situação | O que a UI precisa fazer |
| --- | --- |
| SSE desconectado | indicador visível de "tempo real desconectado", com reconexão e aviso de que a inbox pode estar desatualizada |
| Provedor de IA indisponível | aviso discreto; classificação de objeção passa a ser manual, sem bloquear o atendimento |
| Template não aprovado | card de planos e lembretes desabilitados, com o motivo |
| SLA estourado | destaque na conversa e alerta para o administrativo; a conversa **não** volta ao bot |
| Fora do horário de atendimento | SLA pausado, aviso anexado na primeira resposta e alerta adiado para a abertura; nada de alerta de madrugada |
| Opt-out total | conversa encerrada, envio bloqueado, tentativa de envio explica o motivo |
| Vaga tomada por outra conversa | mensagem clara de conflito, sem perder o que já foi digitado |

## O que não está aqui

Componentes, hooks, estado local, estilo, acessibilidade e responsividade: tudo isso
vive no `apps/web`, onde é testável. Wireframe, quando existir, é link.
