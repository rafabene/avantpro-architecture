# Produtos

Índice dos produtos cobertos por este repositório. Cada pasta aqui tem um dono
(ver `CODEOWNERS`) e um repositório de código associado no catálogo do `README.md`.

| Produto | Pasta | Dono | Estado |
| --- | --- | --- | --- |
| Prospecta | [`prospecta/`](./prospecta/README.md) | Rafael | Em definição |

## Como um produto entra aqui

1. `cp -R _template <produto>` e renomeie `README.template.md` para `README.md`.
2. Preencha o escopo no README: qual problema resolve, quem usa, quais repos de
   código compõem a entrega.
3. Escreva a primeira ADR em `<produto>/adr/001-<decisao>.md`. Produto sem decisão
   registrada ainda é ideia, não produto.
4. Adicione a linha nas duas tabelas: aqui e no catálogo do `README.md` raiz.
5. Adicione o owner no `CODEOWNERS`.

## Como um produto sai

Não delete a pasta: mova para `products/_archived/<produto>/` e marque o estado no
catálogo. Histórico de decisão de produto descontinuado ainda explica o presente.
