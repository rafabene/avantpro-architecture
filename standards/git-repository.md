# Padrão de configuração do repositório

Dois assuntos que se confundem: **fluxo de trabalho** (branches, commits, PR) está em
[git-workflow](./git-workflow.md); aqui ficam as **configurações e proteções** do
repositório no GitHub.

## Estratégia de merge

| Configuração | Valor | Motivo |
| --- | --- | --- |
| Squash merge | **habilitado** | histórico linear, um commit por PR, e o **corpo da PR** no `git log` — a razão da mudança fica na história; é o que o `release-it` lê |
| Título do commit de squash | **título da PR** (`PR_TITLE`) | com uma branch de um commit só, o padrão do GitHub usa a mensagem do commit, e o título validado na PR não chega à `main` |
| Corpo do commit de squash | **corpo da PR** (`PR_BODY`) | é o que põe a razão da mudança no `git log`; por isso o template da PR é curto, sem comentário nem checklist |
| Merge commit | **desabilitado** | polui o histórico e quebra o changelog |
| Rebase merge | **desabilitado** | cada commit da branch entraria solto no changelog, e o **corpo da PR** — a razão — não entraria na história |
| Atualização da branch | **rebase local, assinado** | não é exigida (`strict` desligado); quando há conflito, o rebase é local, e não o do servidor |
| Auto-delete da branch após merge | habilitado | evita branch morta |
| Auto-merge | habilitado | permite deixar o PR pronto esperando o último check |

O **`strict` está desligado**: a PR não precisa estar em dia com a `main` para mergear. O motivo é
o custo de mantê-lo — com ele, toda PR que a `main` deixava para trás exigia uma atualização de
branch, e a única forma que preserva a assinatura é o rebase local (abaixo): um comando a mais em
cada PR. O preço é conhecido e aceito: **a CI valida a branch contra a base do momento em que
rodou**, e não a `main` de agora — dois PRs podem passar separados e quebrar juntos.

Resumindo o que se pede: **entra com squash**; quando precisar, a branch se atualiza local, e
assinada.

### O rebase de atualização é **local**, com a chave

Atualizar deixou de ser obrigatório, mas continua sendo o caminho quando há conflito — e aí ele é
**local**: o botão *Update branch* reescreve os commits nos servidores do GitHub, **que não têm a
sua chave**, e eles saem sem assinatura (`verified=false`) — o `required_signatures` recusa no
merge, e o check `signature` acusa na PR antes dele.

```bash
git fetch origin && git rebase origin/main
git push --force-with-lease
```

O `--force-with-lease` é seguro **aqui**: o que ele substitui é justamente o rebase sem
assinatura. E a regra de não fazer `force-push` depois que a revisão começou segue valendo — não
há revisão a preservar quando o commit nem assina.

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
| Checks obrigatórios | sim; **sem** exigir branch atualizada (`strict` desligado) |
| Métodos de merge aceitos | só `squash` |
| Bypass | administrador do repositório, para incidente, e **só por PR** (`pull_request`): push direto na `main` é recusado até para ele |

Sem bypass de admin, um check quebrado deixa o repositório sem saída de emergência. Com
bypass, o administrador mergeia a PR apesar do check; a mudança continua passando por PR, e
fica registrada. No modo `always`, um `git push` distraído entraria na `main` sem PR e sem CI.

**Aprovação obrigatória em repositório solo não funciona**: o GitHub não permite aprovar o
próprio PR, então todo merge exigiria bypass — e bypass em todo merge é o mesmo que não ter
proteção. Por isso: `0` enquanto solo, `1` (com CODEOWNERS) a partir da segunda pessoa.

## Checks obrigatórios

O contexto do check é o **nome do job**, não `<workflow> / <job>`. Duas consequências:

1. **Nome de job é único no repositório** — dois jobs chamados `lint` viram o mesmo
   contexto e a proteção fica ambígua.
2. Renomear job quebra a proteção: o PR fica esperando um check que não existe mais.

### Repositório de documentação (este)

| Contexto | Workflow |
| --- | --- |
| `markdownlint` | `markdown-lint.yml` |
| `links` | `links.yml` |
| `pr-title` | `pr-title.yml` — valida Conventional Commits no título do PR |

Os três rodam em **todo PR**, sem filtro de caminho: check que não reporta bloqueia merge.

Nos dois repositórios roda também o `signature` (`signature.yml`), que **não** é obrigatório de
propósito: quem garante a assinatura é o `required_signatures`, e o check só antecipa o aviso.

### Repositório de código

O **contexto** é o que a proteção referencia, e continua sendo o nome do job: a coluna
`Contexto` é o que entra no ruleset, e `Workflow / job` é só o rótulo que o GitHub mostra no
PR. Vale a mesma regra de unicidade acima — dois jobs com o mesmo nome deixam a proteção
ambígua.

| Workflow | Contexto | Verifica |
| --- | --- | --- |
| Build | `build` | compila o binário com o front embutido, e o `.env.example` valida |
| Lint | `lint` | `go vet` (com e sem a tag de integração) + `staticcheck` + `eslint` + `tsc --noEmit` + a spec OpenAPI (redocly) |
| Unit | `test` | unitário da API e do front |
| Integration | `integration` | Postgres via testcontainers, e as migrações (`up` aplica e `down` desfaz, em container descartável) |
| Contract | `spec` | o gerado em dia com o contrato (a validação da spec roda no `Lint`) |
| Secrets | `secrets` | segredo vazado no diff |
| E2E | `e2e` | Playwright com a stack inteira |
| PR Title | `pr-title` | Conventional Commits no título do PR, que vira o commit na `main` |

Pontos em que a implementação corrigiu o que esta tabela prescrevia, registrados para
não voltarem:

- **`E2E` não pode ter job `test`.** A tabela pedia `Unit / test` e `E2E / test`; como o
  contexto é o nome do job, os dois virariam `test` e a proteção ficaria ambígua — a
  armadilha que a regra de unicidade logo acima descreve. O unitário fica com o nome.
- **`check` e `scan` não nomeiam nada.** O check de segredo virou `secrets`: o nome é a
  única pista do que ele faz.
- **O check `migrations` saiu.** Ele rodava `up` e `down` num container descartável, e o
  `integration` já rodava `./...` com a tag de integração — duas entradas para a mesma
  cobertura só somam tempo de CI. As migrações seguem verificadas, dentro do `integration`.
- **`E2E` roda em todo PR, não só no que toca fluxo crítico.** Check obrigatório que não
  reporta trava o merge para sempre — a mesma armadilha que a seção deste repositório já
  avisa ("check que não reporta bloqueia merge"). Rodar condicionalmente exige um job que
  reporte sucesso quando o e2e é pulado; enquanto ele não existir, roda sempre.

`staticcheck` é analisador **externo**, e lê o `export data` do compilador com uma cópia do
`golang.org/x/tools`: a versão precisa conhecer o formato do Go em uso. **Subir o Go obriga a
subir o `staticcheck` no mesmo PR**, senão o `Lint` quebra com "export data version ... is
greater than maximum supported version ...". `go vet` não tem esse acoplamento porque o
`cmd/vet` vem dentro da distribuição.

## Higiene de segurança do repositório

| Item | Valor |
| --- | --- |
| Secret scanning + push protection | habilitado (repo público) |
| Dependabot alerts | habilitado |
| Dependabot security updates | habilitado |
| CodeQL | quando houver código; para documentação não faz sentido |
| Tags `v*` | protegidas contra exclusão e force, no repositório que versiona |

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
  -F allow_auto_merge=true \
  -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=PR_BODY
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
    { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "pull_request" }
  ],
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "required_linear_history" },
    { "type": "required_signatures" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true,
        "allowed_merge_methods": ["squash"]
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [
          { "context": "markdownlint" },
          { "context": "links" },
          { "context": "pr-title" }
        ]
      }
    }
  ]
}
```

O JSON é o do repositório **solo**. Com a segunda pessoa, `required_approving_review_count` vai
para `1` e `require_code_owner_review` para `true`. No repositório de código, os contextos são os
da tabela dele.

### Ruleset das tags

```json
{
  "name": "tags de release",
  "target": "tag",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/tags/v*"], "exclude": [] } },
  "bypass_actors": [],
  "rules": [{ "type": "deletion" }, { "type": "update" }]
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
- [ ] commit de squash com o título e o corpo da PR (`PR_TITLE`, `PR_BODY`)
- [ ] auto-delete da branch e auto-merge ligados
- [ ] ruleset da `main` ativo, com bypass de admin só por PR
- [ ] checks obrigatórios com nome conferido em um PR real
- [ ] CODEOWNERS com owner por área
- [ ] secret scanning + push protection
- [ ] Dependabot (alerts + security updates)
- [ ] tag `v*` protegida, quando o repo versionar
