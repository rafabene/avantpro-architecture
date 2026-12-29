# ADR-023: SLA de atendimento como dado do playbook

## Status

Proposta

Data: 2026-12-28

## Contexto

O prazo para um humano assumir a conversa nasceu como meta interna do time: entrou no
código como constante e, nas regras, como referência de gestão. Só que quem responde por
esse tempo é a **escola** — é ela que contrata a recepção, define o expediente e decide o
que é aceitável para a própria operação. Hoje a escola não tem onde editar esse número:
mudá-lo é deploy do time, e a política pela qual ela responde fica fora do alcance dela.

O horário de atendimento já é política editável da escola
([ADR-008](./008-playbook-configuravel.md)); o SLA, que só corre dentro desse horário,
ficou para trás. Este documento corrige a classificação: o prazo é do mesmo dono do
horário, não do time.

## Alternativas consideradas

| Opção | Ganho | Custo |
| --- | --- | --- |
| **Constante no código, com ADR** (a de hoje) | sem tela, contrato ou migração; o valor é um só e está onde o time mexeu | a escola não edita o que é dela; trocar o prazo vira deploy, e a mudança espera alguém com acesso ao ambiente |
| **Variável de ambiente** (`.env`) | troca sem deploy de código | trata política da escola como "como esta instância roda": mora com o time, por deploy, sem tela, autor ou auditoria — e fixa um valor que deveria ser de cada escola |
| **Dado, editado na tela junto do horário** | a escola muda o próprio prazo, com autor e auditoria, sem deploy | contrato, tabela e migração, validação no servidor, permissão por papel, auditoria, cache (leitura por requisição) e teste |

O ambiente é o mais barato dos dois errados e o mais enganoso: resolve o "sem deploy" e
mantém a decisão longe de quem responde por ela. O custo da tela é o mesmo que a
[ADR-008](./008-playbook-configuravel.md) já assumiu para o horário — e o SLA é o par do
horário, não um caso à parte.

## Decisão

**O SLA de atendimento é política da escola: dado do playbook, editado junto do horário.**
O valor inicial é **20 minutos**, e ele passa a morar onde a escola já edita a política de
atendimento.

Regras:

1. **Um lugar, uma definição.** O prazo tem um dono único no playbook; a derivação das
   pendências e a varredura do alerta leem esse mesmo valor. Não sobra cópia do prazo no
   código nem no ambiente.
2. **Editado com o horário.** O SLA acompanha a política de atendimento na mesma tela e na
   mesma publicação versionada ([ADR-008](./008-playbook-configuravel.md)); mudar um não
   deixa o outro para trás.
3. **Valor inicial de 20 minutos.** Enquanto a escola não editar, vale o que já valia; a
   edição é da escola, não um novo default de código
   ([ADR-022](./022-default-de-configuracao.md)).
4. **A regra do relógio não muda.** O que muda é de onde vem o número, não como ele é
   aplicado: o prazo só corre em horário comercial e o alerta não dispara fora dele
   ([regras de negócio](../negocio/regras.md)).

## Consequências

- **O valor passa a ser lido por requisição**, não uma vez na subida: a derivação das
  pendências e a varredura do alerta leem o dado atual, em vez de capturar a constante de
  startup.
- **Mudar o SLA vira ato auditado**: quem editou, quando e de quanto para quanto
  ([ADR-018](./018-autenticacao-e-papeis.md)). O prazo deixa de ser um valor anônimo.
- **A permissão entra na tabela de papéis da [ADR-018](./018-autenticacao-e-papeis.md)**:
  `admin` edita a política de atendimento — horário e SLA; o `atendente` sente o efeito — o
  destaque da inbox e as pendências —, mas não edita.
- **Os documentos que classificavam o SLA como regra do time mudam**: a referência de
  gestão em `negocio/regras.md`, a menção a "regra de negócio" em
  `standards/tempo-e-fuso.md` e a classificação de "meta interna" na
  [ADR-005](./005-handoff-bot-humano.md) passam a apontar para esta decisão. Na ADR-005 o
  ajuste é uma nota, porque a decisão de handoff de lá continua valendo. O prazo deixa de
  ser meta interna fixa e passa a ser o valor inicial de uma política editável.
- **Custo assumido**: contrato de leitura e escrita do campo, migração com o valor
  inicial, permissão de quem edita, registro de auditoria, cache da leitura e teste — o
  mesmo pacote de qualquer dado com tela
  ([dado, ambiente ou segredo](../../../standards/dado-ambiente-ou-segredo.md)).
- **Nota**: a "publicação versionada" que a regra 2 citava foi revista pela
  [ADR-024](./024-playbook-de-versao-unica.md) — o playbook passou a ser de **versão única**,
  editado no lugar, e a edição vale na hora. O que continua igual: o SLA é editado junto do
  horário, e mudar um não deixa o outro para trás.
- **Gatilho de revisão**: se a escola precisar de prazos diferentes por fila, canal ou
  turno, o campo único deixa de bastar e a decisão volta — provavelmente como tabela de
  prazos, não como variável de ambiente.
