# Padrão de git

## Branches

- `main` é sempre publicável.
- Trabalho em branch `<TICKET>-descricao-curta` ou, sem ticket, `docs/descricao-curta`.
- Um PR resolve um assunto. PR de documentação que mistura dois produtos dificulta o review
  por owner.

## Mensagens de commit: Conventional Commits

Formato que o **release-it** consome para versionar e gerar changelog:

```text
<tipo>(<escopo>)[!]: <descrição no imperativo>

[corpo opcional]

[rodapé opcional]
```

O repositório de **código** roda os três hooks da tabela. O de **arquitetura** não tem código
para formatar, testar ou compilar: roda só o `pre-push`, com a recusa de commit sem assinatura e
nada mais. `links` fica na CI porque depende de rede, e `markdownlint` porque já é rápido lá — os
dois são proibidos no `pre-commit` pela regra 2 ou pela 1. O guard de assinatura é **o mesmo
script** nos dois repositórios, e é o único que a `main` exige dos dois.

Regras:

- **descrição**: imperativa, minúscula, sem ponto final, até 72 caracteres.
- **escopo**: módulo ou área (`api`, `web`, `<módulo do produto>`) ou a chave do ticket
  quando o commit resolve um. O release-it ignora o escopo para versionar.
- **`!`** e/ou rodapé `BREAKING CHANGE:` marcam quebra de compatibilidade.
- Rodapé `Refs:` / `Closes:` liga ao GitHub; a chave do Jira vai no escopo.

### Tipos e efeito na versão

| Tipo | Quando | Versão |
| --- | --- | --- |
| `feat` | funcionalidade nova | **minor** |
| `fix` | correção de comportamento | **patch** |
| `perf` | melhoria de desempenho | patch |
| `revert` | reverte commit anterior | patch |
| `docs` | documentação | nenhuma |
| `refactor` | reestrutura sem mudar comportamento | nenhuma |
| `test` | teste | nenhuma |
| `build` | build, dependência, tooling | nenhuma |
| `ci` | pipeline | nenhuma |
| `chore` | manutenção que não é código de produto | nenhuma |
| `style` | formatação | nenhuma |
| `!` ou `BREAKING CHANGE:` | quebra de contrato | **major** |

### Enquanto o produto é 0.x

Política deliberada: em `0.x`, quebra de compatibilidade gera **minor**, não major. O
primeiro `1.0.0` é uma decisão de produto, não consequência de um commit.

### Exemplos

```text
feat(api): permite assumir o recurso com posse atômica
fix(scheduler): reancora a cadência após resposta
feat(channel)!: troca o adaptador do provedor

BREAKING CHANGE: variável de provedor passa a ser obrigatória.
```

## Hooks locais

Configurados em **`lefthook.yml` na raiz de cada repositório**, versionado e revisado como
código. Hook editado à mão em `.git/hooks` não sobrevive a clone e não existe para o próximo
dev.

| Hook | Roda | Meta |
| --- | --- | --- |
| `pre-commit` | format + lint do que está **staged** + **secret scan** | < 5 s |
| `commit-msg` | regex de Conventional Commits | instantâneo |
| `pre-push` | `go vet` + unitário do pacote alterado + recusa de commit sem assinatura | < 60 s |

Regras:

1. **Hook previne, CI garante.** Hook é local e ignorável (`--no-verify`); o que precisa
   valer sempre está na CI. Nunca criar regra que só exista no hook.
2. **Proibido no `pre-commit`**: teste de integração, e2e, migração e chamada de rede.
   Passa de 5 s e o time aprende a commitar com `--no-verify`.
3. **Hook não altera semântica.** Formatar e corrigir lint são seguros; reescrever código,
   reordenar com efeito colateral ou aplicar migração não são.
4. **`--no-verify` é permitido**, mas o PR continua obrigado a passar na CI, e o commit
   feito com bypass é revisado antes do push.
5. **`lefthook install`** é passo de setup dos dois repositórios: no de código está exposto
   como `make setup` ([makefile](./makefile.md)), e no de arquitetura é o comando direto, porque
   lá não há Makefile. Sem ele, cada dev tem um conjunto diferente de hooks.

## Assinatura

- Todo commit é assinado (`git commit -S`), inclusive os gerados pelo release-it: configure
  `git.commitArgs`/`sign` na ferramenta, senão o release quebra a regra.
- Sem `Co-Authored-By` e sem atribuição de ferramenta ou IA no commit, no código ou no PR.
- **Atualizar a branch tem dois caminhos, e só um perde a assinatura.** O ruleset exige
  `required_signatures` **e** status atualizado, então atualizar é obrigatório quando a `main`
  anda. Pelo **merge** (`gh pr update-branch`, sem `--rebase`; na UI é *Update with merge commit*,
  que ela esconde quando `required_linear_history` está ligado, mas a API aceita) quem cria o
  commit é o GitHub, **assinado**, e os seus não são tocados — o squash achata o merge depois, e a
  `main` continua linear. Pelo **rebase** — a variante que a UI põe na frente — os commits são
  **reescritos sem assinatura**, e o merge fica bloqueado pelo ruleset que a atualização existia
  para permitir. Quando o rebase for inevitável (conflito, ou histórico que precisa mudar), ele é
  **local**, com a chave, e o push é `--force-with-lease`. O check `signature` avisa cedo, na PR,
  em vez de no botão de merge.

## Pull request

- **O título do PR segue Conventional Commits**, porque o merge é **squash** e o título vira
  a mensagem do commit — é dele que o release-it lê o changelog.
- **Os métodos de merge do repositório são só squash** (merge e rebase desligados): é essa
  configuração que faz o título virar a mensagem do commit, e é ela que tira da UI a variante de
  `Update branch` que reescreve os commits **sem assinatura**. Configuração que contradiz o
  padrão não dá erro na hora — aparece no merge seguinte, quando a mensagem do commit vem de
  outro lugar (ou quando o merge é bloqueado por `required_signatures`).
- Descrição com: o que mudou e como testar.
- **Vincule a issue no corpo do PR**, com a palavra-chave certa:

  | Situação | Sintaxe | Efeito |
  | --- | --- | --- |
  | issue no **mesmo repositório** do PR | `Closes #12` | fecha no merge |
  | issue em **outro repositório** (board) | `Refs owner/repo#42` | cria o vínculo, **não fecha** |
  | PR que depende de outra issue sem resolvê-la | `Refs #30` | só vincula |

- `Closes owner/repo#42` **também** fecha issue de outro repositório: o GitHub aceita
  `KEYWORD OWNER/REPOSITORY#N`. Ainda assim o board usa `Refs`, por outro motivo — a issue
  de board é a feature, que só fecha quando **todos** os filhos fecharem, e um PR de
  implementação não deve encerrá-la. O fechamento é manual, com a evidência no comentário.
- Exceção: PR automática de dependência não cita issue; o título identifica a mudança.
- PR que cria `products/<produto>/` atualiza catálogo e `CODEOWNERS` no mesmo PR.

## Merge

- Squash merge em `main`; histórico da branch não precisa estar limpo, o título precisa.
- Sem force-push depois que a revisão começou: correções entram como novos commits.
- Rebase só para resolver conflito.

## Tags e release

- Tag `vX.Y.Z` criada pelo release-it, com changelog gerado dos commits.
- O commit de release (`chore(release): vX.Y.Z`) também é assinado.
- Nenhuma tag é criada à mão.
