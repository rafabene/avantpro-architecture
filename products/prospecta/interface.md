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
| v0.5 | **Playbook** | escola | editar o roteiro: perguntas, mensagens, textos da escola, palavras-chave e ajustes |
| v0.5 | **Lista de interesse** | atendente | consultar por faixa etária e modalidade |
| v0.75 | **Agenda do dia** | professora e atendente | aulas de hoje, com alunos agendados, para marcar presença e avaliação |
| v0.75 | **Fechamento** | atendente | registrar objeção e matrícula |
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

O roteiro da escola como **dado**, editado no lugar e salvo **de uma vez** — o `PUT` do conjunto
([ADR-024](./adr/024-playbook-de-versao-unica.md)). **Salvar vale na hora**: não há rascunho nem
publicar, e a edição passa a valer na mensagem seguinte, **inclusive na conversa em andamento**. Cada
edição é um **ato auditado** ([ADR-018](./adr/018-autenticacao-e-papeis.md)); a tela é do `admin`, e
nem o `atendente` nem a `professora` a alcançam.

- **O resumo no topo é o que a escola abre a tela para ver**: cada linha diz o que **falta** — textos
  da escola em branco, perguntas sem texto, mensagens que ainda não saem, palavras-chave, números de
  teste e ajustes — e leva à seção; a seção que o servidor recusou ganha o selo *corrija aqui*. A
  conta é do **rascunho**, e não do banco: o que está na tela é o que será salvo.
- **Mensagem com texto da escola em branco não sai** ([ADR-024](./adr/024-playbook-de-versao-unica.md),
  regra 8): o valor que a escola ainda não escreveu **cancela** a mensagem que o usa, em vez de sair
  com a lacuna. É por isso que o resumo conta quantas mensagens não saem hoje, e a linha de cada uma
  diz o motivo pelo nome que a escola usa — *"falta o endereço"*, *"espera o WhatsApp aprovar"*.
- **Os textos da escola são perguntas, e não rótulos de marcador**: a tela pede *"Qual o endereço da
  escola?"* e guarda o valor no lugar de `[ENDEREÇO]`. O marcador e as mensagens que o usam ficam no
  *detalhe técnico*; o campo ainda em branco diz **quantas** mensagens ele para.
- **As mensagens vêm em grupos, com busca e filtro**: cada mensagem é agrupada pelo momento do
  atendimento — nove grupos, da entrada à equipe —, e a que o produto ainda não conhece vai para
  *"Outras mensagens"*. Cada linha diz quando a mensagem sai e se ela sai — *"pode sair"*, ou *"ainda
  não sai"* com o que falta —, e o filtro *"Mostrar só as que precisam de atenção"* abre o que precisa.
  Os grupos e as mensagens nascem **fechados** — a página abre curta —, e abrem no clique, no filtro,
  ou sozinhos quando o servidor recusa um campo lá dentro.
- **A ordem é a lista, e a chave é detalhe técnico**: a pergunta sobe e desce por `Para cima` e
  `Para baixo` — o ordinal (`1ª`, `2ª`) é derivado, e ninguém digita posição. A **chave** (`q_nome`, o
  nome do template) existe para o **envio** e para a aprovação do template no provedor
  ([ADR-025](./adr/025-o-produto-submete-os-templates.md)), não para a escola: ela desce ao *detalhe
  técnico*, junto do `escolha_id` de cada opção.
- **Cada pergunta declara o que espera** ([ADR-024](./adr/024-playbook-de-versao-unica.md), regra 5):
  aberta (texto livre) ou fechada, e a fechada diz de onde vêm as opções — da **lista que a escola
  escreve** ou de um **derivado** do sistema (as turmas com vaga, as modalidades, os motivos de
  objeção). O derivado não se copia: quem manda na vaga é a turma.
- **O pin do mapa é um par**: o **link** do botão *"Ver no mapa"* e as **coordenadas** andam juntos —
  as duas ou nenhuma. O link é o que o botão das mensagens lê; a coordenada vazia é *"sem pin"*, e não
  zero.
- **A língua da categoria é a da escola**: *Só dentro da conversa* (`service`, só na janela de 24h),
  *Aviso que pode chegar depois* (`utility`) e *Oferta* (`marketing`). Fora da conversa, `utility` e
  `marketing` só saem com o **template aprovado**; a tela diz quais esperam essa aprovação e quais
  ainda não saem.
- **"Como a conversa começa"** guarda as **palavras-chave** de entrada: o que a pessoa escreve no
  primeiro contato e o bot reconhece como assunto. O bot compara a palavra só com a **primeira
  mensagem** da conversa, e a reconhece quando a mensagem **é** a palavra (igualdade, caixa e acento
  à parte) — quem escreve "quanto custa a aula?" não chega pela palavra AULA. Duas palavras que casam
  a mesma entrada são recusadas — o bot não saberia por qual começar.
- **O salvar fica no rodapé, colado**: diz o estado — *"Há alterações que ainda não foram salvas."* ou
  *"As mudanças valem na hora, sem rascunho nem publicar — e ficam na auditoria."*
- **O `422` do conjunto volta ao campo e reabre o grupo que o escondia**: o campo recusado pode estar
  num grupo ou num cartão fechados — a tela reabre o grupo e o cartão, cola o motivo no campo, marca
  *corrija aqui* na seção e na linha do resumo, e rola até o primeiro erro. A gravação é tudo ou
  nada: nada é gravado nem auditado na violação.
- **O `404` é estado, não falha**: sem playbook, a tela diz que ele ainda não foi configurado e
  oferece *Configurar o playbook*, que começa um roteiro novo com os marcadores vazios. Salvar
  **cria** o playbook; a edição seguinte o substitui.
- **A tela é do roteiro, e não do cadastro**: turmas e vagas não se editam aqui — a tela de turmas é
  a da v0.5 —, e o produto **não tem** planos nem catálogo comercial: os planos saíram do produto
  ([ADR-024](./adr/024-playbook-de-versao-unica.md), nota).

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
| Faixa que não começa antes de terminar | faixa recusada, com o motivo no campo |
| Sobreposição entre faixas do mesmo dia | edição recusada, destacando a faixa em conflito |
| Matrícula de criança não aprovada | fechamento bloqueado com "avaliação de adaptação não aprovada"; caminho é comunicação humana e lista com retorno |
| Enviar preço exato na qualificação | não existe campo de texto livre no bot; o playbook é o único caminho |
| Playbook salvo com campo inválido (palavra-chave que casa a mesma entrada, texto de mensagem vazio) | a recusa do **conjunto** volta ao campo e reabre o grupo que o escondia, com "corrija aqui" na seção e no resumo; o banco não fica meio-editado, e a violação não é auditada |
| Mensagem que usa marcador sem valor escrito | a mensagem **não sai**; a linha diz "ainda não sai — falta o endereço", e o resumo do topo conta quantas não saem |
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
| Template não aprovado | lembretes desabilitados, com o motivo; confirmação fora da janela vira pendência em vez de silêncio |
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
