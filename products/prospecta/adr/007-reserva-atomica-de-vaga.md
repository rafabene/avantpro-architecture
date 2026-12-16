# ADR-007: Reserva atômica de vaga em turma

## Status

Proposta

Data: 2026-12-15

## Contexto

O bot oferece dois horários ao lead, e a escolha acontece no WhatsApp — portanto sem
coordenação entre conversas. Duas pessoas podem escolher a última vaga da mesma turma
no mesmo segundo.

Além disso, o produto precisa saber a lotação real para nunca oferecer turma cheia, e
precisa derivar disponibilidade a partir de reservas existentes, não de um contador
mantido à mão.

## Alternativas consideradas

1. **Contador `vagas_disponiveis` na turma, decrementado no agendamento.** Simples de
   ler, e erra em concorrência: leitura e escrita não são uma operação só.
2. **Reserva otimista, com verificação depois.** Menos código, mas duas reservas na
   última vaga viram inconsistência detectada tarde.
3. **Derivar disponibilidade e serializar a reserva na linha da turma.** Uma transação
   curta com `SELECT ... FOR UPDATE` na turma, reconferindo a lotação antes do insert.

## Decisão

`available_seats` é **derivado**: `capacity` menos agendamentos em estado `agendado` ou
`compareceu`. Não existe coluna de contador.

A reserva é atômica:

```text
BEGIN
  SELECT capacity FROM class WHERE id = :class_id FOR UPDATE;
  SELECT count(*) FROM appointment
    WHERE class_id = :class_id AND state IN ('agendado','compareceu');
  -- se count < capacity, insere; senão aborta
INSERT INTO appointment (...) VALUES (...);
COMMIT
```

Regras de integridade:

- O bot só oferece turma com **vaga disponível**. Duas escolhas simultâneas da última
  vaga resultam em **um `201` e um `409`** — nunca duas reservas.
- Um aluno tem no máximo **um agendamento ativo** por vez, garantido por índice único
  parcial. Novo agendamento exige cancelar o anterior.
- Cancelamento libera a vaga imediatamente, porque não há contador a corrigir.
- Não existe reserva com expiração no v1.

### Vaga extra autorizada por humano

A capacidade é **rígida para o bot** e **flexível para o atendente**:

- O bot nunca ultrapassa `capacity`. Se a turma está cheia, o lead vai para a lista de
  interesse com motivo `sem_vaga` ([ADR-012](./012-lista-de-interesse.md)).
- O atendente pode autorizar **uma vaga extra**, com registro obrigatório de quem
  autorizou, quando e por quê. Sem esse registro, o agendamento é recusado.
- Como `available_seats` é derivado, autorizar vaga extra faz o valor ficar **negativo**
  — e isso é intencional: a tela mostra `-1` em vez de esconder o excesso de lotação.
- Enquanto houver vaga extra autorizada, o bot continua sem oferecer a turma: a
  decisão de exceder é humana, não uma consequência de contagem.

Isso é decisão da escola, não do sistema: a sala tem limite físico, e quem sabe se cabe
mais uma criança é quem está lá.

## Consequências

- É o único ponto do sistema com contenção real: todas as reservas da mesma turma
  serializam. Para o volume de uma escola, é folgado; se crescer, é o primeiro lugar a
  olhar.
- Como a vaga é reservada no momento da escolha, lead que não aparece ocupa vaga até
  alguém marcar falta. Isso precisa estar visível na tela de turmas, senão a escola
  descobre que a turma "cheia" tem lugar vazio.
- `available_seats` derivado significa uma consulta de agregação por listagem de
  turma. Com índice em `(class_id, state)`, é barato.
- **Gatilho de revisão**: reserva com prazo de expiração, lista de espera, ou check-in
  automático por QR na porta.
