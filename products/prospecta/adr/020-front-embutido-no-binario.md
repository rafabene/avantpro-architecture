# ADR-020: Servir o front a partir do binário Go

## Status

Proposta

Data: 2026-12-18

## Contexto

O front é uma SPA React com build próprio ([ADR-006](./006-frontend-react-spa.md)) e a API é
um binário Go. Nada ainda decide **como o `dist` chega ao navegador**, e essa lacuna já
aparece como consequência no ADR-006: "configuração de base URL em produção".

O produto é um app interno de uma escola, com poucos usuários simultâneos, atrás de login,
sem SEO e sem CDN. Isso muda o cálculo: otimização de cache global vale pouco, e cada peça
móvel a mais (origem, proxy, segundo deploy) custa mais que o ganho.

As opções reais são três: hospedar o `dist` separado, colocar um proxy reverso na frente dos
dois, ou embutir o `dist` no binário Go.

## Alternativas consideradas

1. **Hospedagem estática separada (CDN ou bucket)** — cache global e deploy de front
   independente. Custo: segunda origem, CORS, cookie de sessão com `SameSite=None`, duas
   implantações para uma release e o fallback da SPA configurado fora do repositório.
2. **Proxy reverso (nginx/traefik) na frente de API e estáticos** — mesma origem, front
   separado. Custo: dois processos e mais um artefato para versionar, além de desabilitar
   buffering na rota de SSE.
3. **`go:embed` do `dist` dentro do binário da API** — um artefato, uma origem, uma
   implantação. Custo: mudança de front exige rebuild do binário, e o build da API passa a
   depender do build do front.
4. **Servir só a API, sem o front** — não atende: a inbox é o produto.

A opção 1 paga CORS e cookie cruzado por um cache que este produto não precisa. A opção 2
resolve origem mas mantém dois artefatos e um proxy cuja única função é juntar o que pode
nascer junto.

## Decisão

**O binário da API serve o front, embutido com `go:embed`.**

Detalhamento que não é opcional:

1. **Pacote dedicado**: `apps/api/internal/webui` guarda o embed e o handler de estático. O
   `dist` versionado é só um `.gitkeep`, com o conteúdo ignorado pelo Git — `//go:embed`
   não compila se o diretório não existir, e clone limpo precisa compilar.
2. **Build declara o que embutiu**: `make build` falha se o que está no embed for apenas o
   placeholder. Binário com placeholder serve 404 em toda tela, e isso não pode passar como
   build válido.
3. **Ordem do build**: front primeiro, cópia do `dist` para o pacote, `go build` depois. É um
   alvo só (`make build`), nunca três comandos manuais.
4. **Fallback da SPA restrito**: rota desconhecida devolve `index.html` **exceto** em
   `/api/*`, `/health/*` e na rota de SSE. Rota de API errada precisa dar 404 de API, não
   HTML 200 — senão o erro aparece como "JSON inválido" no front.
5. **Cache**: asset com hash no nome vai `immutable`; `index.html` vai `no-cache`. Sem isso,
   cliente antigo continua abrindo bundle antigo depois do deploy.
6. **Mesma origem em dev e produção**: front chama caminho relativo (`/api/...`), e o Vite
   faz proxy em desenvolvimento. Não existe variável de base URL, nem CORS em produção.
7. **Migração é forward-only**: binário e schema viajam juntos, então reverter o binário sem
   reverter o banco precisa ser seguro; migração que só funciona em par com o código anterior
   é proibida.

Em desenvolvimento o front **não** é servido pelo binário: `make dev` sobe Vite com proxy e
hot reload. O embed existe para o artefato, não para o dia a dia.

## Consequências

- **Um artefato, uma implantação, um rollback**: voltar versão é trocar o binário.
- **Sem CORS, sem cookie cruzado, sem proxy**: SSE e sessão funcionam na mesma origem, e o
  problema de buffering na rota de eventos deixa de existir.
- **Mudar texto de tela exige rebuild e redeploy** — mitigado porque preço, horário e copy de
  campanha vivem no playbook em banco ([ADR-008](./008-playbook-configuravel.md)).
- **O job de API na CI passa a precisar de Node** antes do `go build`; a ordem do pipeline
  vira parte do build, não detalhe.
- **Binário maior** (centenas de kB) e **editor quebrado em clone limpo** se o placeholder
  não estiver versionado — por isso ele é obrigatório.
- **Rollback não é livre**: migração aplicada permanece. Exige backup antes do deploy e
  migração compatível com a versão anterior.
- **Gatilho de revisão**: se o front passar a ser consumido por mais de um cliente (app
  mobile, portal público), se houver necessidade real de deploy independente do front, ou se
  o volume de asset estático justificar CDN.
