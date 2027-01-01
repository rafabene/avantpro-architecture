# Padrão de dados e migrações

## Nomes

- Tabela de negócio no **singular**, português, ASCII. A lista real é o schema, e o schema
  vive nas migrações do repositório de código.
- Tabela de mecanismo em inglês: `session`, `audit_log`, `migration`. O usuário do sistema
  segue o identificador `user` (rota `/users`, tipo `User`), mas a **tabela** chama-se
  `app_user`: `user` é palavra reservada no PostgreSQL e exigiria quoting em toda query. A
  fronteira é o [glossário](./glossario.md)
  ([ADR-021](../products/prospecta/adr/021-idioma-de-identificador.md)).
- Coluna de negócio em `snake_case`, português: `turma_id`, `valor_centavos`,
  `data_nascimento`.
- Coluna técnica em inglês: `created_at`, `updated_at`, `deleted_at`, `request_id`.
- FK sempre `<tabela>_id`; índice `idx_<tabela>_<coluna>`; unique
  `uniq_<tabela>_<coluna>`.

## Tipos

| Dado | Tipo | Regra |
| --- | --- | --- |
| Chave primária | `uuid` | v7 quando gerado por nós |
| Telefone | `text` | E.164, `unique`, normalizado na borda |
| Identificador externo opcional | `text` | `unique` quando presente, `null` quando não |
| Dinheiro | `bigint` | centavos, nunca `float` nem `numeric` |
| Data/hora | `timestamptz` | nunca `timestamp` sem fuso ([tempo](./tempo-e-fuso.md)) |
| Enum | `text` + `CHECK` | ver seção abaixo |
| Booleano | `boolean` | `not null default false` |
| JSON | `jsonb` | só para dado sem consulta relacional; nunca PII de terceiro |

### Por que `text` + `CHECK` e não `enum`

```sql
CREATE TABLE pedido (
  id     uuid PRIMARY KEY,
  estado text NOT NULL,
  CONSTRAINT ck_pedido_estado CHECK (
    estado IN ('aberto', 'pago', 'cancelado')
  )
);
```

| | `enum` do Postgres | `text` + `CHECK` |
| --- | --- | --- |
| Adicionar valor | `ALTER TYPE ... ADD VALUE`, fora de transação | `DROP`/`ADD CONSTRAINT`, transacional |
| Remover valor | exige recriar o tipo e as colunas | remove da lista e migra os dados |
| Migração reversível | difícil | `down` é o inverso |

`enum` compensa para conjunto imutável; conjunto que a regra de negócio muda, não.

Alteração segura, sem lock longo na tabela:

```sql
ALTER TABLE pedido DROP CONSTRAINT ck_pedido_estado;
ALTER TABLE pedido ADD CONSTRAINT ck_pedido_estado CHECK (
  estado IN (..., 'novo_valor')
) NOT VALID;

ALTER TABLE pedido VALIDATE CONSTRAINT ck_pedido_estado;  -- passo separado
```

`NOT VALID` vale imediatamente para registros novos e deixa a validação do histórico para
depois.

O que isso **não** resolve: rótulo (a tela traduz o valor pelo dicionário de interface) e
duplicação da lista entre migração e código — coberta por um teste que insere cada valor da
constante.

Conjunto que o próprio negócio edita não cabe em `CHECK`: aí é tabela de domínio com FK. Lista
fixa por decisão, sim.

## Chaves e unicidade

- Chave de idempotência **unique** — é o que impede job ou mensagem duplicada.
- Identificador de terceiro **unique** quando é a chave de deduplicação do evento.
- `unique` onde a regra é "só um" (telefone, token), no banco e não só no código.
- Índice único **parcial** para "um ativo por X": `unique (<x>_id) where estado = 'ativo'`.

## Exclusão

| Caso | Comportamento |
| --- | --- |
| Dado pessoal de terceiro | **hard delete** ao fim da retenção ([ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md)) |
| Usuário | **desativação** (`ativo = false`), nunca delete — auditoria precisa do autor |
| Registro com guarda legal | mantém o mínimo legal; o conteúdo é apagado |
| Registro descartado | estado + motivo, depois hard delete |

Soft delete genérico (`deletado_em` em tudo) foi rejeitado: transforma toda consulta em
filtro e briga com o direito de eliminação.

## Auditoria

`audit_log` só cresce, e isso é regra do **banco**, não do código: um gatilho **falha** em
`UPDATE` e em `DELETE`, para bug de aplicação não apagar prova.

- A única porta é a retenção decidida na
  [ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md), ligada por flag
  explícita na transação de quem a aplica (`app.audit_purge`). Sem porta, a auditoria
  cresceria para sempre; com exceção implícita, a retenção seria invisível.
- `actor_id` referencia o usuário com `RESTRICT`: o autor continua resolvível porque usuário
  é desativado, nunca apagado.
- **Ato e prova são uma transação**: ação privilegiada que não consegue registrar auditoria
  não acontece.
- Guarda **ato, alvo e motivo**; nunca conteúdo de mensagem, telefone ou nome.
- O alvo de uma falha de login é o **endereço alegado**, em claro: é ele que responde "que
  conta está sendo sondada", e o dado já vive em `app_user` pelo mesmo período. Diverge do log
  de propósito — lá a leitura é ampla e a retenção, 90 dias. Segue sendo dado de fora: teto de
  tamanho na entrada e escape na tela.
- O **motivo é dado da operação**, não anotação de quem chama a API. Ele existe quando a
  operação tem um (autorizar vaga extra, avaliação não aprovada), e nasce do formulário
  daquela operação; criar usuário não tem motivo, porque o ato já é o registro. Texto livre
  de fora não vira prova num registro de cinco anos.

## Migrações

### Ferramenta e fluxo

- **goose** (`pressly/goose`), SQL com `-- +goose Up` / `-- +goose Down`.
- Migrações **embutidas** no binário (`go:embed`) e executadas por `apps/api/cmd/migrate`:
  não existe CLI externa nem passo de "instalar ferramenta".
- `make migrate-up`, `make migrate-down`, `make migrate-status`; o comando carrega a mesma
  configuração validada da aplicação, sem default.
- Nome `NNNN_descricao.sql`, numeração sequencial — a ordem é o prefixo.
- Diretório vazio é válido: sem migração, `up`/`down` é no-op e diz isso. A primeira
  migração entra junto com a primeira tabela; ferramenta não se testa inventando schema de
  negócio.
- Teste de integração usa **migração de fixture** em container descartável e prova
  `up` → `up` repetido (no-op) → `down`.

### Regras

- **Forward-only**, numeradas (`0001_cria_<tabela>.sql`), uma por PR, nunca editadas depois
  de aplicadas — correção é migração nova.
- **A exceção enquanto não existe banco fora do desenvolvimento**: as migrações podem ser
  unificadas numa só (`0001_esquema_inicial.sql`), e essa migração — enquanto a condição valer —
  pode ser **reescrita**: correção de seed, texto ou dado do piloto. A unificação exige que o
  esquema resultante seja idêntico ao das migrações que ela substitui (colunas, constraints com os
  mesmos nomes, índices, gatilhos e funções), e a reescrita exige que o banco local **nasça de
  novo** (`make db-reset`): o goose só olha o número da versão, e um banco na versão anterior não
  vê o que mudou.

  O primeiro banco **fora** das máquinas de desenvolvimento **encerra a exceção**: a partir dele
  vale o *forward-only* sem a válvula — correção é migração nova, e a migração unificada nunca
  mais é tocada.
- `up` e `down` **testados** na CI: aplicar, reverter, reaplicar.
- Mudança em tabela viva segue **expand/contract**:
  1. adiciona coluna nullable (ou com default) e escreve nos dois lugares;
  2. migra os dados em job separado;
  3. torna obrigatória;
  4. remove o que sobrou.
- Renomear coluna nunca num passo só: criar nova, copiar, apagar depois.
- Migração não faz chamada externa nem envia mensagem.
- Seed de **desenvolvimento** separado da migração, nunca em produção: as conversas de exemplo do
  `make db-seed` e os números de teste não sobem com o esquema. O seed do **roteiro** é parte da
  migração unificada, e é ele que faz o banco novo nascer com o roteiro em vez de um formulário em
  branco — o vazio é estado válido, e o marcador vazio cancela a mensagem em vez de sair com
  lacuna ([ADR-024](../products/prospecta/adr/024-playbook-de-versao-unica.md), regra 8).

## Transações e concorrência

- Transação curta; nada de chamada HTTP dentro dela.
- Recurso escasso: `SELECT ... FOR UPDATE` na linha disputada, não no agregado inteiro.
- Fila: `SELECT ... FOR UPDATE SKIP LOCKED`.
- Chamada de saída (mensagem, webhook) **fora** da transação: grava estado `pendente`, envia,
  atualiza — com idempotency key para o retry.
- Contador materializado é proibido onde dá para derivar: disponibilidade é consulta.

## Consultas

- FK sempre indexada; índice na coluna de filtro frequente (`estado`, data de agenda).
- `EXPLAIN` antes do merge em consulta nova sobre tabela grande.
- Paginação sempre; sem `SELECT *` em endpoint público.
- N+1 é bug: carregar relação em lote, não em laço.

## Verificação

- [ ] `timestamptz` em toda data, centavos em todo dinheiro, `uuid` em toda chave
- [ ] `unique` onde a regra é "só um"
- [ ] `down` da migração roda e reaplica
- [ ] FK indexada e `CHECK` no banco, não só no código
- [ ] nenhuma PII em `jsonb` de auditoria ou log
