# Glossário

Fonte única do vocabulário do produto. **Identificador, rota, campo, enum e tabela seguem
esta tabela** — o texto de tela e a prosa dos documentos usam a forma acentuada normal.

## Regra de idioma

- **Domínio em português.** Rota, campo, enum, tabela e coluna.
- **ASCII, sem acento** em identificador: `matricula`, `nao_apta`, `responsavel`.
- **Plural** no recurso: `/turmas`; singular no campo: `turma_id`.
- **Empréstimo naturalizado fica**: `lead`, `follow-up`, `template`, `status`, `check-in`,
  `wamid`, `bsuid`, `opt-in`. Traduzir piora a leitura de quem trabalha com isso.
- **Termo de plataforma de terceiro não se traduz** (`/v1/messages` do provedor continua
  igual).
- **A UI nunca exibe o valor do enum**: exibe o rótulo do dicionário de interface
  (`nao_apta` → "Não apta"; `sem_vaga` → "Sem vaga").

## Vocabulário canônico

| Termo | Identificador | Não usar | Nota |
| --- | --- | --- | --- |
| aluno | `aluno` | estudante, criança, filho | quem dança; menor, sem cadastro autônomo |
| responsável | `responsavel` | pai, mãe, cliente, contato | quem conversa e paga; é o `contato` do WhatsApp |
| turma | `turma` | classe, cohort, grupo | modalidade + dia + horário + faixa + capacidade |
| aula experimental | `aula_experimental`, `/aulas-experimentais` | trial, visita, aula grátis | gratuito, uma por aluno |
| agendamento | `agendamento` | booking, reserva, appointment | vaga reservada em turma, com data |
| presença | `presenca` | check-in, comparecimento | `compareceu`, `faltou`, `cancelado` |
| avaliação de adaptação | `avaliacao_adaptacao` | teste, avaliação de nível | 3–5 anos; aprovada ou `nao_apta` |
| matrícula | `matricula` | enrollment, inscrição | status no v1, sem contrato/cobrança |
| plano | `plano` | pacote, oferta | até 3, um destacado |
| lead | `lead` | interessado, prospect | empréstimo aceito; não é aluno |
| lista de interesse | `interesse`, `/interesses` | waitlist, fila | motivo: `faixa_inexistente`, `sem_vaga`, `nao_apta` |
| etapa do funil | `etapa` | stage, fase | `novo`, `qualificado`, `aula_agendada`, `compareceu`, `em_fechamento`, `matriculado`, `aguardando_retorno`, `perdido` |
| objeção | `objecao` | motivo de não-fechamento | `preco`, `horario`, `timidez`, `transporte` |
| follow-up | `follow_up`, `/follow-ups` | seguimento, cadência | empréstimo aceito |
| conversa | `conversa` | chat, thread, atendimento | posse por um atendente |
| mensagem | `mensagem` | texto, msg | tem `wamid` |
| janela de 24h | `janela` | — | duração, não dia de calendário |
| número de teste | `numero_teste` | sandbox | responde sem persistir |

## Ambiguidades que o glossário resolve

| Confusão comum | Decisão |
| --- | --- |
| "cliente" = aluno? responsável? escola? | **cliente** é a escola (contratante). Quem compra aula é o **responsável** |
| "interessado" = lead? aluno? | é **lead**; vira aluno só depois da matrícula |
| "visita" = aula experimental? | não existe visita: quem conhece, faz a aula (ADR-001 de negócio: um caminho só) |
| "aula dada" = presença? | **presença** é o registro; a aula é o evento |
| "não apta" = perdido? | não: é `aguardando_retorno`; perdido é desfecho |
| "avaliação" = nota? | não: é decisão de adaptação (aprovada/não apta) |

## Onde a regra se aplica

| Camada | Exemplo |
| --- | --- |
| Rota | `/api/v1/turmas`, `/conversas/{id}/assumir` |
| Campo JSON | `nome_aluno`, `data_nascimento`, `turma_id` |
| Enum | `aula_agendada`, `nao_apta`, `sem_vaga` |
| Código de erro | `TURMA_SEM_VAGA`, `JANELA_FECHADA` |
| Tabela/coluna | `aluno`, `turma_id`, `criado_em` |
| Texto de tela | "Não apta", "Sem vaga", "Aula experimental" (com acento) |
