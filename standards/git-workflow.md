# Padrão de git

## Branches

- `main` é sempre publicável.
- Trabalho em branch `<TICKET>-descricao-curta` ou, sem ticket, `docs/descricao-curta`.
- Um PR resolve um assunto. PR de documentação que mistura dois produtos dificulta
  o review por owner.

## Commits

- Mensagem no imperativo, com o escopo quando ajudar: `adr: registra escolha de banco`.
- Commits assinados (`git commit -S`).
- Sem atribuição de ferramenta ou IA no commit.

## Pull request

- Título com a chave do ticket quando existir.
- O PR que cria `products/<produto>/` também adiciona a linha no catálogo do
  `README.md` e no `CODEOWNERS`.
