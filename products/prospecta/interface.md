# Prospecta — Interface

O que cada tela precisa **garantir e recusar**: as operações e as recusas que a UI tem que
tornar visíveis — sem elas, a regra de negócio morre na tela.

O que **não** entra aqui — especificação visual, componente, detalhe de implementação, imagem —
está definido no [padrão de documentação](../../standards/documentation.md).

## Telas mínimas por versão

| Versão | Tela | Usuário | Para quê |
| --- | --- | --- | --- |
| v0.1 | **Acessos** | todos | login, troca de senha no primeiro acesso |
| v0.1 | **Inbox** | atendente | ver conversas, assumir, responder; o papel do contato aparece na v0.75 |
| v0.1 | **Usuários** | admin | criar, conceder papel, redefinir senha e desativar usuário |
| v0.1 | **Auditoria** | admin | ver as ações auditadas, filtrando por ator e por ação |
| v0.1 | **Pendências** | atendente | o que o sistema espera de alguém; na v0.1, só SLA estourando |
| v0.1 | **Política de atendimento** | escola | editar o horário de cada dia e o SLA |
| v0.5 | **Turmas e vagas** | escola | abrir e fechar vaga, ver ocupação real |
| v0.5 | **Playbook** | escola | editar perguntas, textos e categoria de template |
| v0.5 | **Lista de interesse** | atendente | consultar por faixa etária e modalidade |
| v0.75 | **Agenda do dia** | professora e atendente | aulas de hoje, com alunos agendados, para marcar presença e avaliação |
| v0.75 | **Fechamento** | atendente | enviar card de planos (uso humano), registrar objeção e matrícula |
| v1.0 | **Métricas** | escola | funil, no-show, fora do roteiro, toques humanos, tempo de espera |

**Nota**: a v0.1 passa a prometer **seis** telas — as cinco anteriores mais a Política de
atendimento. A tela edita o horário e o SLA, não as perguntas nem os textos do playbook, que
seguem sem tela até a v0.5 ([ADR-024](./adr/024-playbook-de-versao-unica.md)).

## Operações por tela

### Inbox

- Ver a fila ordenada por **tempo de espera**, não por chegada da mensagem.
- Assumir a conversa (operação atômica) e liberar. Quem tenta assumir a conversa de outro vê
  quem está com ela; a conversa aberta mantém a posse sozinha, e a abandonada volta à fila.
- Ver o SLA correndo e, a partir da v0.75, o **papel do contato** (aluno, ex-aluno, lead, desconhecido).
- Ver resumo do que já foi qualificado, gerado pela IA no handoff.
- Enviar mensagem de texto livre.
- Enviar o **card de planos** pela biblioteca de uso humano (até 3, um destacado) — o bot não envia valor.
- Marcar presença ou falta, registrar avaliação e matrícula.
- Registrar objeção quando o bot não classificou.
- Encerrar a conversa.

### Turmas e vagas

- Criar turma: modalidade, dia, horário, faixa etária, capacidade e **professora** — quem
  recebe a aula experimental, e a quem a confirmação se refere (o `[PROFESSORA]` do roteiro).
- Ver **ocupação real** (`available_seats` derivado, não contador manual).
- Ver reservas de aula experimental que ocupam vaga e ainda não compareceram — é o
  que explica a turma "cheia" com lugar vazio.

### Playbook

- Editar perguntas, textos, opções e **categoria de template** de cada mensagem.
- Cada edição é um **ato auditado**: quem mudou o quê aparece na trilha ([ADR-018](./adr/018-autenticacao-e-papeis.md)).
- Ver quais mensagens exigem template aprovado e quais ainda não foram aprovados.

### Política de atendimento

- Editar o **expediente de cada dia** — as faixas de horário por dia da semana — e o **SLA**
  de atendimento ([ADR-023](./adr/023-sla-como-dado-do-playbook.md)).
- **Dia sem faixa é fechado**: não existe "aberto 24h" implícito; fora das faixas o relógio do
  SLA pausa e o alerta ao administrativo espera a próxima abertura.
- O **`PUT` substitui o conjunto**: a edição manda todas as faixas e o SLA de uma vez; o que
  não veio deixa de existir.
- A tela **explica o SLA**: prazo interno de gestão, que corre só em horário comercial e
  **nunca** é prometido ao cliente no texto.
- Recusa a faixa que não começa antes de terminar e a **sobreposição** entre faixas do mesmo
  dia — a validação é do servidor, não só do formulário.
- Editada pelo `admin`, com registro na auditoria ([ADR-018](./adr/018-autenticacao-e-papeis.md));
  o `atendente` sente o efeito, mas não edita.

### Acessos e usuários

- Entrar com e-mail e senha; troca obrigatória no primeiro acesso.
- `admin` cria usuário com senha temporária e **desativa** em vez de apagar.
- `admin` redefine a senha de quem a esqueceu: gera nova temporária, derruba as sessões da pessoa e a
  troca volta a ser obrigatória. Sem e-mail transacional, a senha aparece uma vez para o `admin`
  entregar.
- Conceder papel (`admin`, `atendente`, `professora`); o que cada um alcança é decidido no servidor.
- Ver a lista recortada por situação — ativos, desativados ou todos —, com os ativos por padrão.
- Sessão expira por ociosidade; sair encerra a sessão na hora.

### Auditoria

- Ler a trilha do mais recente ao mais antigo, filtrando por **ator** e por **ação**.
- Ver quem autorizou vaga extra, quem publicou playbook e quem enviou script.
- Cada linha diz quando, quem fez, o que fez, sobre quem foi e o que mudou.
- A trilha é só de leitura: não se edita nem se apaga, e não carrega conteúdo de conversa.

### Agenda do dia

- Listar as aulas de hoje com os alunos agendados, por turma e horário.
- Marcar `compareceu` ou `faltou` ali mesmo, sem abrir a conversa.
- Registrar a **avaliação de adaptação** quando a idade está entre 3 e 5 anos:
  aprovada ou não apta. Acima da faixa, a presença basta.
- **Presença não marcada continua na lista no dia seguinte** — não desaparece nem é
  inferida.

### Pendências

Lista derivada de eventos, **sem criação manual de tarefa**:

| Pendência | Aparece quando | Fase |
| --- | --- | --- |
| SLA estourando | conversa esperando humano além do SLA ([ADR-023](adr/023-sla-como-dado-do-playbook.md)) em horário comercial | v0.1 |
| Fechamento pendente | registro da aula concluído, sem matrícula nem encerramento | v0.75 |
| Presença não marcada | aula de ontem sem `compareceu` ou `faltou` | v0.75 |
| Não aprovada aguardando comunicação | avaliação de adaptação reprovada sem contato humano registrado | v0.75 |
| Interesse aguardando vaga | turma aberta para faixa que tem gente na lista | v0.5 |
| Retorno de criança não apta | chegou a data de `retorno_em`; o atendente decide se chama a família — e, se já saiu da faixa, o caminho é matrícula direta | v0.75 |
| Follow-up cancelado sem substituto | job morreu por falta de vaga, elegibilidade ou variável; alguém precisa decidir o próximo passo | v0.5 |
| Reconciliação semanal | desde a última conferência matriculados × leads | v0.75 |

Não existe "criar tarefa" livre: o que já tem data vive na cadência, e o que depende de
alguém vira pendência sozinho.

### Presença e avaliação

- Marcar compareceu ou faltou. **Marcar falta dispara a reoferta em 48h** (automática,
  uma vez).
- Registrar a avaliação de adaptação (aprovada ou não apta). Aprovada **não gera mensagem**:
  a professora comunica na hora, presencialmente.
- **Remarcar aula**: cancelar os lembretes D-1 e D-0 antigos e criar os novos a partir
  da nova data — nunca deixar lembrete da data anterior.

### Fechamento e follow-up

- Enviar o card de planos pela biblioteca de uso humano; fora da janela, só com template de valores fixos.
- **Biblioteca de mensagens aprovadas**: ver os textos marcados como *bot* e como
  *humano*; os de uso humano são enviados por aqui, nunca pelo bot.
- **Dentro da janela de 24h**: inserir o script no compositor e editar antes de enviar.
- **Fora da janela**: escolher o template exato, com categoria e custo visíveis antes de
  confirmar. Texto de template não é editável.
- Todo envio humano registra **quem enviou e qual script** (alimenta os toques humanos e
  a auditoria).
- Registrar a objeção quando o bot não classificou.
- **Ver a cadência agendada** da conversa: o que vai sair, quando e com qual script.
- **Cancelar** um follow-up pendente (caso real: "estou viajando, me chama dia 20").
- **Reagendar** um follow-up, respeitando a âncora do 7º dia.
- Encerrar o fechamento sem matrícula, que é o que inicia a cadência.
- **Nada disso por texto**: pedir ao bot em mensagem não executa ação; toda capacidade
  é botão na tela, com autor registrado ([ADR-015](./adr/015-fronteira-de-confianca.md)).

## Recusas visíveis

Cada linha de `regras.md` precisa de contrapartida na tela. Recusa sem explicação vira
chamado de suporte.

| O sistema recusa | O que a UI mostra |
| --- | --- |
| Turma lotada | a turma não aparece na oferta; se esgotar durante a conversa, aviso "sem vaga, escolha outro horário" e, sem nenhuma restante, oferta de registrar interesse |
| Turma lotada, atendente | permite vaga extra **somente** com registro de autorização e motivo; lotação aparece negativa, nunca escondida |
| Só um horário com vaga | oferta mostra um único horário, sem opção fantasma |
| Quarto plano | botão de adicionar desabilitado com "máximo 3 planos, 1 destacado" |
| Faixa que não começa antes de terminar | faixa recusada, com o motivo no campo |
| Sobreposição entre faixas do mesmo dia | edição recusada, destacando a faixa em conflito |
| Matrícula de criança não aprovada | fechamento bloqueado com "avaliação de adaptação não aprovada"; caminho é comunicação humana e lista com retorno |
| Enviar preço exato na qualificação | não existe campo de texto livre no bot; o playbook é o único caminho |
| Contato sem opt-in | etiqueta "sem opt-in" e envio de marketing bloqueado |
| Marketing para matriculado | etiqueta "aluno", automações desligadas, aviso de que quem responde é humano |
| `perdido` sem motivo | modal exige motivo antes de confirmar |
| Dois agendamentos ativos | mostra o agendamento existente e oferece cancelar para criar outro |
| Envio em conversa de outro atendente | compositor desabilitado com "assumida por [nome]" |
| Ação sem permissão para o papel | item não aparece; se forçada na API, `403` com o motivo |
| Mensagem fora da janela de 24h | compositor bloqueado com "fora da janela: use o template [nome]" |
| Editar template | campo bloqueado: template é texto exato; para personalizar, use texto livre dentro da janela |
| Follow-up agendado para data que não interessa | lista de pendentes com cancelar e reagendar; cancelamento pede motivo |

## Estados de degradação

| Situação | O que a UI precisa fazer |
| --- | --- |
| SSE desconectado | indicador visível de "tempo real desconectado", com reconexão e aviso de que a inbox pode estar desatualizada |
| Provedor de IA indisponível | aviso discreto; classificação de objeção passa a ser manual, sem bloquear o atendimento |
| Template não aprovado | card de planos e lembretes desabilitados, com o motivo; confirmação fora da janela vira pendência em vez de silêncio |
| SLA estourado | destaque na conversa e alerta para o administrativo; a conversa **não** volta ao bot |
| Fora do horário de atendimento | SLA pausado, aviso anexado na primeira resposta e alerta adiado para a abertura; nada de alerta de madrugada |
| Presença não marcada após a aula | vira pendência no dia seguinte; reoferta e cadência **não** disparam enquanto ninguém registrar |
| Webhook pausado ou número desconectado | faixa de alerta no topo da inbox: "canal instável, eventos podem estar atrasados", com o motivo |
| Opt-out total | conversa encerrada, envio bloqueado, tentativa de envio explica o motivo |
| Vaga tomada por outra conversa | mensagem clara de conflito, sem perder o que já foi digitado |

## O que não está aqui

Componentes, hooks, estado local, estilo, acessibilidade e responsividade: vivem no
`apps/web`, onde são testáveis. A regra é do
[padrão de documentação](../../standards/documentation.md).
