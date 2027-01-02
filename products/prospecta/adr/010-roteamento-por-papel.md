# ADR-010: Roteamento por papel e silêncio do bot para matriculado

## Status

Proposta

Data: 2026-12-15

## Contexto

Todo desenho anterior assume que mensagem recebida é lead novo. Não é. Quem escreve
pode ser:

- responsável por aluno **matriculado** ("vou chegar atrasada", "a aula de amanhã
  acontece?", "esqueci a sapatilha");
- lead em andamento, que já respondeu metade das perguntas;
- desconhecido.

Sem distinguir, o bot roda a qualificação para um cliente que já paga — e, pior, a
cadência de marketing continua ativa para quem já matriculou, enviando convite de aula
experimental para quem acabou de fechar. Isso destrói confiança e gera denúncia, que é
o que derruba a qualidade do número.

## Alternativas consideradas

1. **Bot atende todos com o playbook.** Simples, e errado: trata cliente como lead.
2. **Bot responde o operacional do aluno** (endereço, horário da turma, aviso de
   falta) e escala o resto. Exige conhecer turma do aluno e cria expectativa de
   atendimento automatizado pós-matrícula.
3. **Aluno sempre para humano, bot silencioso.** O produto termina na matrícula.

## Decisão

O webhook resolve o **papel do contato antes de qualquer resposta**:

| Papel | Como é reconhecido | Roteamento |
| --- | --- | --- |
| `aluno` | contato com lead em estágio `matriculado` | conversa criada em `aguardando_humano`, sem passar pelo bot, etiqueta "aluno"; bot só envia o aviso de horário, se for fora do expediente |
| `lead` | conversa ou lead ativo não matriculado | continua o playbook de onde parou |
| `desconhecido` | sem registro (por telefone ou BSUID) | playbook de captação |

Regras:

1. **`matriculado` é estágio terminal do produto.** Ao entrar nele: cadência encerrada,
   follow-ups pendentes cancelados (inclusive aniversário) e conversa encerrada como
   cliente. Nenhuma mensagem automática sai depois disso — com **uma exceção**: o aviso
   de horário de atendimento, quando o aluno escreve fora do expediente.
2. **Bot não envia nada para `aluno`**, exceto o aviso de horário de atendimento quando
   a mensagem chega fora do expediente. Nem endereço, nem horário da turma, nem
   confirmação: quem responde é humano.
3. **Opt-out é a exceção.** Palavra de descadastro é processada para qualquer papel,
   inclusive aluno, antes do roteamento — senão o pedido de parar fica esperando
   atendente.
4. **Opt-out tem dois níveis**: `PARAR`/`SAIR`/`CANCELAR` bloqueia tudo, inclusive
   lembrete; `SEM OFERTAS` bloqueia só marketing. O nível fica registrado com a
   evidência (mensagem e data).
5. **Atendimento pós-matrícula está fora do produto.** Frequência, reposição de aula,
   cobrança e comunicação com aluno matriculado não são escopo — não há cadastro de
   presença de turma regular.
6. **A conversa do aluno entra na fila.** Ela nasce em `aguardando_humano`
   ([ADR-005](./005-handoff-bot-humano.md)), com espera e SLA contando como os de qualquer
   outra. A versão anterior desta ADR a criava em `humano`; sem dono, ela ficaria fora da
   contagem de espera, da pendência e do alerta de SLA, e ninguém seria avisado.
7. **Não existe papel `ex_aluno` no v1.** A versão anterior o reconhecia por "matrícula
   encerrada", mas `matriculado` é terminal e nenhuma operação encerra matrícula: o papel
   nunca aconteceria. Quem já foi aluno continua `aluno` e vai para humano do mesmo jeito.

## Consequências

- **Silêncio fora do horário deixou de ser consequência**: o aluno recebe o aviso de
  horário (texto fixo, sem IA) e o resto continua indo para humano. É a única mensagem
  automática que um matriculado recebe, e ela existe porque conversa de cliente sem
  resposta alguma é pior que uma resposta padronizada.
- O papel é **derivado de `Lead.stage`**, não de uma entidade de matrícula. Se alguém
  mover o estágio errado, o roteamento erra junto: um aluno passa a receber playbook.
  Por isso `matriculado` só muda por ação humana, com autor registrado.
- Um mesmo telefone pode ter aluno matriculado **e** um irmão interessado. Como o
  papel é do contato, a conversa vai para humano; o atendente inicia a captação do
  segundo aluno manualmente. O bot não capta nesse número.
- Conversas de aluno não entram nas métricas de captação, senão a taxa de qualificação
  fica inflada por mensagem de cliente.
- **Gatilho de revisão**: necessidade de atendimento automatizado pós-matrícula
  (agenda, reposição, cobrança) — é outro produto, com outro modelo de dados.
