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

Regras:

- **descrição**: imperativa, minúscula, sem ponto final, até 72 caracteres.
- **escopo**: módulo (`inbox`, `scheduler`, `whatsapp`, `api`, `ui`) ou a chave do ticket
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
feat(inbox): permite assumir conversa com posse atômica
fix(scheduler): reancora o follow-up de 7 dias após resposta
feat(whatsapp)!: troca o adaptador do provedor

BREAKING CHANGE: variável WA_PROVIDER passa a ser obrigatória.
```

## Assinatura

- Todo commit é assinado (`git commit -S`), inclusive os gerados pelo release-it: configure
  `git.commitArgs`/`sign` na ferramenta, senão o release quebra a regra.
- Sem `Co-Authored-By` e sem atribuição de ferramenta ou IA no commit, no código ou no PR.

## Pull request

- **O título do PR segue Conventional Commits**, porque o merge é **squash** e o título vira
  a mensagem do commit — é dele que o release-it lê o changelog.
- Descrição com: o que mudou, como testar, e link do ticket.
- PR que cria `products/<produto>/` atualiza catálogo e `CODEOWNERS` no mesmo PR.

## Merge

- Squash merge em `main`; histórico da branch não precisa estar limpo, o título precisa.
- Sem force-push depois que a revisão começou: correções entram como novos commits.
- Rebase só para resolver conflito.

## Tags e release

- Tag `vX.Y.Z` criada pelo release-it, com changelog gerado dos commits.
- O commit de release (`chore(release): vX.Y.Z`) também é assinado.
- Nenhuma tag é criada à mão.
