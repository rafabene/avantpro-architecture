# Padrão de configuração do repositório

Dois assuntos que se confundem: **fluxo de trabalho** (branches, commits, PR) está em
[git-workflow](./git-workflow.md); aqui ficam as **configurações e proteções** do
repositório no GitHub.

## Estratégia de merge

| Configuração | Valor | Motivo |
| --- | --- | --- |
| Squash merge | **habilitado** | histórico linear e um commit por PR, que é o que o release-it lê |
| Merge commit | **desabilitado** | polui o histórico e quebra o changelog |
| Rebase merge | **desabilitado** | cada commit da branch entraria solto no changelog |
| Atualização da branch | **rebase** (`strict` nos checks) | exige branch atualizada antes do merge, sem merge commit de `main` |
| Auto-delete da branch após merge | habilitado | evita branch morta |
| Auto-merge | habilitado | permite deixar o PR pronto esperando o último check |

Resumindo o que se pede: **atualiza com rebase, entra com squash**.

## Proteção da `main` (ruleset)

| Regra | Valor |
| --- | --- |
| Exigir pull request | sim; **0 aprovações enquanto solo**, 1 quando houver segunda pessoa |
| Descartar aprovação em novo push | sim |
| Exigir review de **CODEOWNERS** | **não enquanto solo** — ninguém aprova o próprio PR; ligar junto com a segunda pessoa |
| Exigir resolução de conversa | sim |
| Exigir histórico linear | sim |
| Bloquear force push | sim |
| Bloquear exclusão da branch | sim |
| Exigir commits assinados | sim |
| Checks obrigatórios | sim, com **branch atualizada** (`strict`) |
| Bypass | apenas administrador do repositório, para incidente |

Sem bypass de admin, um check quebrado deixa o repositório sem saída de emergência. Com
bypass, o caminho normal continua sendo PR.

**Aprovação obrigatória em repositório solo não funciona**: o GitHub não permite aprovar o
próprio PR, então todo merge exigiria bypass — e bypass em todo merge é o mesmo que não ter
proteção. Por isso: `0` enquanto solo, `1` (com CODEOWNERS) a partir da segunda pessoa.

## Checks obrigatórios

O contexto do check é o **nome do job**, não `<workflow> / <job>`. Duas consequências:

1. **Nome de job é único no repositório** — dois jobs chamados `lint` viram o mesmo
   contexto e a proteção fica ambígua.
2. Renomear job quebra a proteção: o PR fica esperando um check que não existe mais.

### Repositório de documentação (este)

| Check | Workflow |
| --- | --- |
| `markdownlint` | `markdown-lint.yml` |
| `lychee` | `links.yml` |
| `pr-title` | `pr-title.yml` — valida Conventional Commits no título do PR |

Os três rodam em **todo PR**, sem filtro de caminho: check que não reporta bloqueia merge.

### Repositório de código

| Check | Verifica |
| --- | --- |
| `Build / build` | compila |
| `Lint / vet` | `go vet` + `staticcheck` |
| `Unit / test` | testes rápidos |
| `Integration / test` | Postgres via testcontainers |
| `Frontend / lint` | `eslint` + `tsc --noEmit` |
| `Contract / spec` | rota × spec OpenAPI |
| `Migrations / check` | `up` e `down` aplicam |
| `Secrets / scan` | segredo vazado no diff |
| `E2E / test` | só em PR que toca fluxo crítico (condicional, mas obrigatório quando aplicável) |

## Higiene de segurança do repositório

| Item | Valor |
| --- | --- |
| Secret scanning + push protection | habilitado (repo público) |
| Dependabot alerts | habilitado |
| Dependabot security updates | habilitado |
| CodeQL | quando houver código; para documentação não faz sentido |
| Tags `v*` | protegidas contra exclusão e force |

## CODEOWNERS

Um owner por área:

```text
*                          @rafabene
/standards/                @rafabene
/products/<produto>/       @owner-do-produto
/products/_template/       @rafabene
```

## Como aplicar

### Estratégia de merge

```bash
gh api -X PATCH repos/rafabene/avantpro-architecture \
  -F allow_squash_merge=true -F allow_merge_commit=false \
  -F allow_rebase_merge=false -F delete_branch_on_merge=true \
  -F allow_auto_merge=true
```

### Ruleset da `main`

```bash
gh api -X POST repos/rafabene/avantpro-architecture/rulesets \
  --input ruleset-main.json
```

```json
{
  "name": "main protegida",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "bypass_actors": [
    { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always" }
  ],
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "required_linear_history" },
    { "type": "required_signatures" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 1,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": true,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": true,
        "required_status_checks": [
          { "context": "markdownlint" },
          { "context": "lychee" },
          { "context": "pr-title" }
        ]
      }
    }
  ]
}
```

## Ordem de aplicação (importa)

1. Fazer o push dos workflows novos.
2. Confirmar que cada check já rodou ao menos uma vez (nome existente).
3. Só então criar o ruleset.

Proteção criada antes do check existir bloqueia o repositório: o PR fica esperando para
sempre um status que nunca aparece.

## Checklist de repositório novo

- [ ] merge só por squash; merge commit e rebase merge desligados
- [ ] auto-delete da branch e auto-merge ligados
- [ ] ruleset da `main` ativo, com bypass de admin
- [ ] checks obrigatórios com nome conferido em um PR real
- [ ] CODEOWNERS com owner por área
- [ ] secret scanning + push protection
- [ ] Dependabot (alerts + security updates)
- [ ] tag `v*` protegida, quando o repo versionar
