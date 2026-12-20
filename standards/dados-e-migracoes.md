# Padrão de dados e migrações

## Nomes

- Tabela de negócio no **singular**, português, ASCII: `contato`, `aluno`, `turma`,
  `agendamento`, `plano`, `interesse`, `conversa`, `mensagem`, `lead`, `follow_up`.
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
| BSUID | `text` | `unique` quando presente, `null` quando não |
| Dinheiro | `bigint` | centavos, nunca `float` nem `numeric` |
| Data/hora | `timestamptz` | nunca `timestamp` sem fuso ([tempo](./tempo-e-fuso.md)) |
| Enum | `text` + `CHECK` | ver seção abaixo |
| Booleano | `boolean` | `not null default false` |
| JSON | `jsonb` | só para dado sem consulta relacional; nunca PII de conversa |

### Por que `text` + `CHECK` e não `enum`

```sql
CREATE TABLE lead (
  id    uuid PRIMARY KEY,
  etapa text NOT NULL,
  CONSTRAINT ck_lead_etapa CHECK (
    etapa IN ('novo','qualificado','aula_agendada','compareceu',
              'em_fechamento','matriculado','aguardando_retorno','perdido')
  )
);
```

| | `enum` do Postgres | `text` + `CHECK` |
| --- | --- | --- |
| Adicionar valor | `ALTER TYPE ... ADD VALUE`, fora de transação | `DROP`/`ADD CONSTRAINT`, transacional |
| Remover valor | exige recriar o tipo e as colunas | remove da lista e migra os dados |
| Migração reversível | difícil | `down` é o inverso |

`enum` compensa para conjunto imutável; etapa de funil não é.

Alteração segura, sem lock longo na tabela:

```sql
ALTER TABLE lead DROP CONSTRAINT ck_lead_etapa;
ALTER TABLE lead ADD CONSTRAINT ck_lead_etapa CHECK (
  etapa IN (..., 'novo_valor')
) NOT VALID;

ALTER TABLE lead VALIDATE CONSTRAINT ck_lead_etapa;  -- passo separado
```

`NOT VALID` vale imediatamente para registros novos e deixa a validação do histórico para
depois.

O que isso **não** resolve: rótulo (a tela traduz `nao_apta` para "Não apta") e duplicação
da lista entre migração e código — coberta por um teste que insere cada valor da constante.

Conjunto que a escola edita (etapas, motivos) não cabe em `CHECK`: aí é tabela de domínio
com FK. As nossas listas são fixas por decisão.

## Chaves e unicidade

- `mensagem.wamid` **unique** — é a idempotência da Meta.
- `follow_up.idempotency_key` **unique** — evita job duplicado.
- `contato.telefone` **unique**; `sessao.token_hash` **unique**.
- Índice único parcial para "um ativo por aluno": `unique (aluno_id) where estado = 'agendado'`.

## Exclusão

| Caso | Comportamento |
| --- | --- |
| Conversa, mensagem, mídia | **hard delete** por retenção ([ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md)) |
| Usuário | **desativação** (`ativo = false`), nunca delete — auditoria precisa do autor |
| Contato com aluno matriculado | mantém o mínimo legal; conteúdo é apagado |
| Interesse | `estado = descartado` + motivo, depois hard delete |

Soft delete genérico (`deletado_em` em tudo) foi rejeitado: transforma toda consulta em
filtro e briga com o direito de eliminação.

## Auditoria

`audit_log` só cresce, e isso é regra do **banco**, não do código: um gatilho **falha** em
`UPDATE` e em `DELETE`, para bug de aplicação não apagar prova.

- A única porta é a retenção de 5 anos
  ([ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md)), ligada por flag
  explícita na transação de quem a aplica (`app.audit_purge`). Sem porta, a auditoria
  cresceria para sempre; com exceção implícita, a retenção seria invisível.
- `actor_id` referencia o usuário com `RESTRICT`: o autor continua resolvível porque usuário
  é desativado, nunca apagado.
- **Ato e prova são uma transação**: ação privilegiada que não consegue registrar auditoria
  não acontece.
- Guarda **ato, alvo e motivo**; nunca conteúdo de conversa, telefone ou nome.
- A regra do log **não vale aqui**, e a diferença é decisão, não descuido: o log de aplicação
  nunca guarda o e-mail completo (leitura ampla, 90 dias), enquanto a auditoria guarda o
  **endereço alegado** na falha de login — é ele que responde "que conta está sendo sondada",
  e o dado já vive em `app_user` pelo mesmo período. Segue sendo dado de fora: teto de tamanho
  na entrada e escape na tela.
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

- **Forward-only**, numeradas (`0001_cria_contato.sql`), uma por PR, nunca editadas depois
  de aplicadas — correção é migração nova.
- `up` e `down` **testados** na CI: aplicar, reverter, reaplicar.
- Mudança em tabela viva segue **expand/contract**:
  1. adiciona coluna nullable (ou com default) e escreve nos dois lugares;
  2. migra os dados em job separado;
  3. torna obrigatória;
  4. remove o que sobrou.
- Renomear coluna nunca num passo só: criar nova, copiar, apagar depois.
- Migração não faz chamada externa nem envia mensagem.
- Seed de desenvolvimento separado da migração, nunca em produção.

## Transações e concorrência

- Transação curta; nada de chamada HTTP dentro dela.
- Reserva de vaga: `SELECT ... FOR UPDATE` na turma ([ADR-007](../products/prospecta/adr/007-reserva-atomica-de-vaga.md)).
- Fila de follow-up: `SELECT ... FOR UPDATE SKIP LOCKED` ([ADR-003](../products/prospecta/adr/003-scheduler-duravel-de-follow-up.md)).
- Envio de mensagem **fora** da transação: grava estado `pendente`, envia, atualiza — com
  idempotency key para o retry.
- Contador materializado é proibido onde dá para derivar (`available_seats` é consulta).

## Consultas

- FK sempre indexada; índice em coluna de filtro frequente (`estado`, `agendado_para`).
- `EXPLAIN` antes do merge em consulta nova sobre tabela grande.
- Paginação sempre; sem `SELECT *` em endpoint público.
- N+1 é bug: carregar relação em lote, não em laço.

## Verificação

- [ ] `timestamptz` em toda data, centavos em todo dinheiro, `uuid` em toda chave
- [ ] `unique` onde a regra é "só um"
- [ ] `down` da migração roda e reaplica
- [ ] FK indexada e `CHECK` no banco, não só no código
- [ ] nenhuma PII em `jsonb` de auditoria ou log
