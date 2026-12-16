# ADR-003: Scheduler durável de follow-up

## Status

Proposta

Data: 2026-12-15

## Contexto

"Se ela não responder, retoma amanhã e encerra em uma semana" é o coração do produto. O
agendamento precisa sobreviver a restart, deploy, falha de rede e indisponibilidade da
Meta, e não pode enviar duas vezes a mesma mensagem quando o worker reinicia no meio.

## Alternativas consideradas

1. **`cron` no processo da API** — simples, mas perde o job quando o processo cai, e
   dispara duplicado se houver mais de uma instância.
2. **`asynq` (Redis)** — biblioteca madura em Go: delay, retry, dead letter e painel
   (asynqmon). Rejeitada por causa do item 1 de "Por que não", abaixo; vira o caminho
   de migração quando o volume justificar.
3. **Fila no PostgreSQL com claim atômico** — mesma garantia de "exatamente um worker
   pega o job", usando o banco que já existe.

### Por que não Redis no v1

1. **Escrita dupla.** O follow-up nasce dentro de uma transação de negócio (mudar o
   estado da conversa e agendar o próximo passo). Em Postgres isso é um `INSERT` na
   mesma transação; em Redis é um enqueue separado, que pode falhar depois do commit
   sem deixar rastro. A correção canônica é outbox em tabela — que já é a solução
   escolhida, então o Redis não pagaria por si.
2. **O job agendado é o produto.** Cadência de 30 dias em Redis depende de persistência
   configurada, `maxmemory-policy noeviction` e nenhum `FLUSH` acidental. Na tabela,
   entra no backup que já existe.
3. **Infraestrutura nova.** Um Redis dedicado é mais um componente para operar,
   monitorar e incluir no backup, com as próprias políticas de retenção e eviction.

## Decisão

Começamos com **fila no PostgreSQL**, tabela `follow_up`:

- Colunas de controle: `agendar_para`, `estado` (`pendente`, `enviado`, `falhou`,
  `cancelado`), `tentativas`, `idempotency_key` única, `proximo_em`.
- Worker reivindica com `SELECT ... FOR UPDATE SKIP LOCKED LIMIT n`, o que permite
  rodar mais de uma instância sem duplicar envio.
- Retry com backoff exponencial; após N tentativas o job vai para dead letter e gera
  alerta, sem bloquear a fila.
- `idempotency_key` derivada de (conversa, regra, janela) impede duplicata quando a
  regra roda duas vezes.

Antes de enviar, o worker revalida as condições que mudaram desde o agendamento:

1. contato não pediu opt-out (nem total, nem de marketing);
2. conversa **não** está em posse de humano;
3. janela de 24h permite mensagem livre, ou existe template aprovado;
4. lead **não** matriculou nesse meio-tempo;
5. o caso continua **elegível para venda** — criança com avaliação de adaptação
   reprovada nunca entra em cadência, mesmo que o fechamento tenha sido encerrado
   sem matrícula.

Job que não passa na revalidação é cancelado com motivo, não é "tentado de novo". A
condição 5 existe porque a cadência é de venda: texto que promete vaga para quem não
pode ser matriculado é pior que silêncio.

Não há checagem de vaga na revalidação: os textos agendados **não afirmam** que existe
vaga, apenas perguntam. É por isso que não é preciso um guarda para cada fato volátil.

**Cancelar não pode significar perder.** Job cancelado sem substituto abre pendência
para o atendente, ou leva o lead a um desfecho explícito. Sem isso, cada peça faz o
certo e o lead desaparece do funil em silêncio.

## Consequências

- Não há infraestrutura nova para operar enquanto o volume couber no banco.
- O banco passa a ser também fila: picos de envio competem com queries da inbox. Se
  isso aparecer, a saída é migrar para `asynq` — a abstração de repositório de fila
  precisa existir desde o começo para tornar essa troca barata.
- Revalidar no envio é obrigatório e não é otimização: sem isso, o sistema manda
  template pago para quem pediu para sair da lista.
- A mesma fila carrega jobs de **até 12 meses** à frente (aula-presente de aniversário,
  descrita em `negocio/regras.md`). Job longo não tem tratamento especial, mas não pode
  ter expiração nem limpeza automática por idade.
- **Gatilho de revisão**: mais de ~50 jobs/s sustentados, latência do worker, ou
  contenção no banco por causa da fila. Aí migra para `asynq`, mantendo a interface
  do repositório de fila.
