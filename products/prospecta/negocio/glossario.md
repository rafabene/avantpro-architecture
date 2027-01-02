# Prospecta — Glossário

Vocabulário de negócio do produto. **Identificador, rota, campo, enum e tabela seguem esta
tabela** — texto de tela e prosa usam a forma acentuada normal.

A **regra** de idioma (negócio em português, mecanismo em inglês, ASCII, plural no recurso) e o
glossário do **mecanismo** vivem em
[`standards/glossario.md`](../../../standards/glossario.md); este arquivo é o lado do negócio,
que é decisão do produto.

## Vocabulário canônico

| Termo | Identificador | Não usar | Nota |
| --- | --- | --- | --- |
| aluno | `aluno` | estudante, criança, filho, cliente | quem dança; menor, sem cadastro autônomo |
| responsável | `responsavel` | pai, mãe, cliente, contato | quem conversa e paga; é o `contato` do WhatsApp |
| turma | `turma` | classe, cohort, grupo | modalidade + dia + horário + faixa + capacidade |
| professora | `professora` | instrutora, teacher | quem dá a aula e recebe a aula experimental; é dado da **turma** — não confundir com o papel de acesso `professora` do `app_user` (ADR-018) |
| aula experimental | `aula_experimental`, `/aulas-experimentais` | trial, visita, aula grátis | gratuito, uma por aluno |
| agendamento | `agendamento` | booking, reserva, appointment | vaga reservada em turma, com data |
| presença | `presenca` | check-in, comparecimento | `compareceu`, `faltou`, `cancelado` |
| avaliação de adaptação | `avaliacao_adaptacao` | teste, avaliação de nível | 3–5 anos; aprovada ou `nao_apta` |
| matrícula | `matricula` | enrollment, inscrição | status no v1, sem contrato/cobrança |
| lead | `lead` | interessado, prospect, cliente | empréstimo aceito; não é aluno |
| lista de interesse | `interesse`, `/interesses` | waitlist, fila | motivo: `faixa_inexistente`, `sem_vaga`, `nao_apta` |
| etapa do funil | `etapa` | stage, fase | `novo`, `qualificado`, `aula_agendada`, `compareceu`, `em_fechamento`, `matriculado`, `aguardando_retorno`, `perdido` |
| mudança de etapa | `lead_etapa` | log, evento | o histórico: de, para, autor e horário; só recebe inclusão |
| autor da mudança | `autor`, `autor_id` | ator, origem | `bot` (toda mudança automática, inclusive a de prazo) ou `usuario` |
| origem do lead | `origem` | source, canal | `anuncio` (veio com `referral`), `palavra_chave`, `qr`, `direto`; nula quando não se sabe |
| campanha | `campanha` | anúncio, campaign | a campanha do anúncio que trouxe o lead |
| dono do lead | `dono_id` no `lead` | responsável, vendedor | quem da equipe cuida do lead; não expira — o `dono_id` da `conversa` é a posse, e expira |
| objeção | `objecao` | motivo de não-fechamento | `preco`, `horario`, `timidez`, `transporte` |
| follow-up | `follow_up`, `/follow-ups` | seguimento, cadência | empréstimo aceito |
| conversa | `conversa` | chat, thread, atendimento | posse por um atendente |
| mensagem | `mensagem` | texto, msg | tem `wamid` |
| janela de 24h | `janela` | — | duração, não dia de calendário |
| número de teste | `numero_teste` | sandbox | responde sem persistir |
| playbook | `playbook` | roteiro, script | o roteiro da escola **como dado**, editado no lugar (ADR-024); empréstimo naturalizado, como `lead` |
| palavra-chave | `palavra_chave` | gatilho, keyword | a **primeira mensagem** de uma conversa nova que o bot reconhece como assunto; casa **por igualdade** — a mensagem inteira, caixa e acento à parte —, não por aparição na frase; sem ambiguidade na mesma versão |
| pergunta de qualificação | `pergunta` | question, etapa | o fluxo linear guarda a posição (`ordem`), não o grafo |
| tipo de resposta | `tipo_resposta` | — | `aberta` (texto livre) ou `fechada`; a fechada traz alternativas, a aberta não |
| fonte das alternativas | `fonte_alternativas` | — | de onde vêm as alternativas de uma fechada: `lista_fixa` (dado, editável) ou `turmas`, `modalidades` e `objecoes` (derivado — **não se copia**) |
| opção de resposta | `opcao_pergunta` | alternativa, botão, item | a alternativa da pergunta fechada de **lista fixa**; tem `escolha_id` e `rotulo` |
| escolha | `escolha_id` | valor, chave | o id que mandamos no menu e que continua o fluxo (`mensagem.escolha_id`); na alternativa, sobrevive à edição |
| rótulo | `rotulo` | texto, label | o que a pessoa lê na alternativa |
| mensagem do playbook | `mensagem_playbook` | template, texto | o texto do playbook com categoria de envio; **não** é a `mensagem` da conversa |
| categoria de template | `categoria` | tipo, class | `service` só na janela de 24h; `utility` e `marketing` exigem template aprovado (ADR-001) |
| marcador | `marcador` | placeholder, variável, tag | o dado do roteiro entre colchetes no texto (`[NOME]`, `[IDADE]`); o índice da repetição não faz parte do nome (`[DIA E HORÁRIO 2]` é `DIA E HORÁRIO`). O servidor aceita os **conhecidos**; a escola escreve só os **da escola**, e esse conjunto é **fechado** |
| texto da escola | `texto_da_escola`, `textos_da_escola` | dado do cliente, copy | o que a escola **escreve** sobre si mesma, endereçado pelo **marcador**; a chave é `(playbook, marcador)`, e **valor vazio não envia** |
| valor | `valor` | conteúdo, texto | o que a escola escreve para o marcador; **vazio é estado válido**, e é ele que mantém a mensagem parada ([ADR-024](../adr/024-playbook-de-versao-unica.md), regra 8) |
| exige template | `exige_template` | — | **derivado, só de leitura**: `utility` e `marketing` exigem template aprovado no provedor; `service` não |
| template aprovado | `template_aprovado` | — | **derivado, só de leitura**: se o template do canal de **mesmo nome** está aprovado para envio |
| faixa da avaliação de adaptação | `avaliacao_idade_min`, `avaliacao_idade_max` | faixa de teste, faixa de nível | em anos; abaixo do mínimo é aniversário, acima do máximo não há avaliação |
| prazo de retorno | `retorno_meses` | — | meses até a pendência de retorno da criança não apta; par de `retorno_em` |
| localização da escola | `latitude`, `longitude`, `link_mapa` | endereço, mapa | o pin nativo e o link do botão "Ver no mapa" |

### Empréstimos naturalizados

Ficam como estão, e é esta lista que decide: `lead`, `follow-up`, `template`, `status`,
`check-in`, `wamid`, `bsuid`, `opt-in`, `playbook`.

## Ambiguidades que o glossário resolve

| Confusão comum | Decisão |
| --- | --- |
| "cliente" = o interessado, o aluno ou o responsável? | A palavra **não vira identificador**: é usada para os três — e também para a **escola**, no sentido comercial de "um cliente, single-tenant". No código cada um tem o seu (`lead`, `aluno`, `responsavel`), e a escola não é entidade no v1. **Desambigue sempre.** |
| "interessado" = lead? aluno? | é **lead**; vira aluno só depois da matrícula |
| "visita" = aula experimental? | não existe visita: quem conhece, faz a aula (ADR-001 de negócio: um caminho só) |
| "aula dada" = presença? | **presença** é o registro; a aula é o evento |
| "não apta" = perdido? | não: é `aguardando_retorno`; perdido é desfecho |
| "avaliação" = nota? | não: é decisão de adaptação (aprovada/não apta) |
