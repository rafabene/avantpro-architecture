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
| aula experimental | `aula_experimental`, `/aulas-experimentais` | trial, visita, aula grátis | gratuito, uma por aluno |
| agendamento | `agendamento` | booking, reserva, appointment | vaga reservada em turma, com data |
| presença | `presenca` | check-in, comparecimento | `compareceu`, `faltou`, `cancelado` |
| avaliação de adaptação | `avaliacao_adaptacao` | teste, avaliação de nível | 3–5 anos; aprovada ou `nao_apta` |
| matrícula | `matricula` | enrollment, inscrição | status no v1, sem contrato/cobrança |
| plano | `plano` | pacote, oferta | até 3, um destacado |
| lead | `lead` | interessado, prospect, cliente | empréstimo aceito; não é aluno |
| lista de interesse | `interesse`, `/interesses` | waitlist, fila | motivo: `faixa_inexistente`, `sem_vaga`, `nao_apta` |
| etapa do funil | `etapa` | stage, fase | `novo`, `qualificado`, `aula_agendada`, `compareceu`, `em_fechamento`, `matriculado`, `aguardando_retorno`, `perdido` |
| objeção | `objecao` | motivo de não-fechamento | `preco`, `horario`, `timidez`, `transporte` |
| follow-up | `follow_up`, `/follow-ups` | seguimento, cadência | empréstimo aceito |
| conversa | `conversa` | chat, thread, atendimento | posse por um atendente |
| mensagem | `mensagem` | texto, msg | tem `wamid` |
| janela de 24h | `janela` | — | duração, não dia de calendário |
| número de teste | `numero_teste` | sandbox | responde sem persistir |

### Empréstimos naturalizados

Ficam como estão, e é esta lista que decide: `lead`, `follow-up`, `template`, `status`,
`check-in`, `wamid`, `bsuid`, `opt-in`.

## Ambiguidades que o glossário resolve

| Confusão comum | Decisão |
| --- | --- |
| "cliente" = o interessado, o aluno ou o responsável? | A palavra **não vira identificador**: é usada para os três — e também para a **escola**, no sentido comercial de "um cliente, single-tenant". No código cada um tem o seu (`lead`, `aluno`, `responsavel`), e a escola não é entidade no v1. **Desambigue sempre.** |
| "interessado" = lead? aluno? | é **lead**; vira aluno só depois da matrícula |
| "visita" = aula experimental? | não existe visita: quem conhece, faz a aula (ADR-001 de negócio: um caminho só) |
| "aula dada" = presença? | **presença** é o registro; a aula é o evento |
| "não apta" = perdido? | não: é `aguardando_retorno`; perdido é desfecho |
| "avaliação" = nota? | não: é decisão de adaptação (aprovada/não apta) |
