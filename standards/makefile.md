# Padrão de Makefile do monorepo

O Makefile é a **interface de execução** do repositório de código: o que a pessoa digita e
o que a CI executa são o mesmo comando. Sem isso, o comando documentado e o comando da CI
divergem em silêncio — foi assim que `pnpm test:e2e` sobreviveu num repositório que usa npm.

Regra que sustenta o resto: **a CI chama alvo do Makefile, nunca comando cru.**

## Contrato de alvos

Nomes estáveis, porque documentação e pipeline passam a depender deles.

| Alvo | Garante | Requer | Usado pela CI |
| --- | --- | --- | --- |
| `help` | lista de alvos; é o alvo default | — | — |
| `setup` | dependências instaladas, `.env` criado, hooks instalados | rede | — |
| `dev` | banco **migrado**, API com recarregamento e front de pé | Docker | não |
| `build` | binário único com o front embutido | Go e Node | sim, compila |
| `start` | binário de `build` rodando | `.env` | não |
| `config-check` | ambiente atual é válido; falha com todos os erros juntos | `.env` ou ambiente | sim |
| `config-help` | contrato de cada variável: aceita, default de dev e valor em uso | — | não |
| `generate` | código gerado a partir do contrato | rede | sim |
| `generate-check` | falha se o gerado divergir do contrato | rede | sim |
| `format` | escreve formatação e corrige lint | — | não |
| `lint` | verifica estilo, tipos, contrato e análise estática, sem escrever | — | sim |
| `test` | teste unitário de todos os apps | — | sim |
| `test-integration` | banco, fila e migração reais | Docker | sim |
| `test-e2e` | jornada no navegador, no Playwright UI (espera você) | Docker e browser | não |
| `test-e2e-headless` | o mesmo, headless | Docker e browser | sim, em PR de fluxo crítico |
| `run` | processo de desenvolvimento da API, com recarregamento | `.env` | não |
| `web` | processo de desenvolvimento do front | — | não |
| `db-up` | Postgres local pronto para uso | Docker | como serviço do job |
| `db-down` | Postgres local derrubado | Docker | — |
| `db-reset` | banco local recriado do zero | Docker | — |
| `migrate-up` | schema aplicado | banco | — |
| `migrate-down` | última migração revertida | banco | — |
| `clean` | artefato gerado e baixado removido | — | — |

Alvo fora dessa lista é permitido; alvo dessa lista que não existe é dívida, e alvo que
existe e não faz o que a tabela promete é bug.

O agregado é o **único** alvo de verificação: `lint` cobre todos os apps e o contrato, e
`test` cobre o unitário de todos os apps. Não existe derivado por área (`lint-api`,
`test-web`): era um segundo nome para o mesmo comando, e nomes que se sobrepõem divergem em
silêncio — a área que falhou se lê no log, não numa etiqueta de check. Alvo de migração
(`migrate-up`, `migrate-down`) só existe a partir da primeira migração; antes disso, a
ausência é esperada e não é dívida.

Alvos usam o vocabulário do Make (`test`, `lint`, `run`), não tradução: identificador de
negócio fica em português, mecanismo fica em inglês
([ADR-021](../products/prospecta/adr/021-idioma-de-identificador.md)), e comando é
mecanismo.

## Regras

1. **`make` sem argumento roda `help`.** `.DEFAULT_GOAL := help` e uma descrição `##` por
   alvo; o `help` é a lista autoritativa. Alvo novo entra com descrição no mesmo commit.
2. **Todo alvo é não interativo.** Nunca espera `y/n`, nunca abre editor, nunca pede dado.
   O que precisa de decisão humana é outro alvo, com nome explícito.
3. **Exit code propaga.** Nada de `|| true`, nada de `;` engolindo falha. Cada linha de
   receita é um shell separado: encadeie com `&&` ou use `.ONESHELL`.
4. **Sem instalação global e sem `sudo`.** Ferramenta vem de `go run tool@versao` ou
   `npx tool@versao`; a máquina de quem clona não é alterada.
5. **Versão de ferramenta pinada.** `@latest` é proibido: transforma o build em algo não
   reproduzível e deixa a CI vermelha sem commit nenhum. Versão mora no `Makefile` ou em
   `tools/`, e é atualizada por PR.
6. **Pré-requisito declarado.** Alvo que precisa de Docker, `gitleaks` ou `.env` falha com
   mensagem dizendo o que falta, não com erro de conexão três camadas abaixo.
7. **Alvo destrutivo avisa o que apaga.** `db-reset` e `clean` dizem o escopo na descrição
   do `help`; alvo destrutivo nunca aceita host remoto por variável.
8. **Nenhum segredo no Makefile.** Configuração vem do ambiente e do `.env`, que é local.
9. **Receita é curta e legível.** Uma linha por app, sem laço esperto: quem lê o `Makefile`
   entende o que a CI faz.
10. **Alvo chama alvo** quando o encadeamento é semântico (`test-integration` pode depor
    sobre `db-up`), mas `make` não vira orquestrador de deploy.
11. **Alvo de longa duração não deixa filho órfão.** `dev` sobe processos e precisa
    derrubá-los no `Ctrl-C` (trap em `INT`/`TERM`); sem isso a porta fica ocupada e o
    próximo `make dev` falha com erro que não aponta para a causa. Ferramenta de
    recarregamento que cria processo filho próprio entra na mesma conta: ela pode pôr o
    filho num grupo à parte, e aí matar o grupo não basta — a limpeza precisa alcançar o
    processo por outro critério. Se ela **sobrevive ao processo que a lançou**, sinal
    nenhum chega (não há `PDEATHSIG` para todos os sistemas) e o sintoma seguinte é `porta
    ocupada`; encerrar pelo terminal é o caminho. E o alvo de desenvolvimento **migra o
    banco** antes de subir, para schema velho com código novo não virar erro longe da
    causa.
12. **Verificação falha, diagnóstico relata.** Alvo com sufixo `-check` (`config-check`,
    `generate-check`) verifica e retorna código de erro: é o que a CI usa. Alvo `-help`
    (`config-help`) imprime e retorna `0` **mesmo com ambiente inválido** — ele existe para
    explicar o erro, não para repeti-lo.
13. **Alvo de verificação novo entra em job existente.** Criar job é criar check
    obrigatório: o nome do job vira contexto de proteção, e renomear depois quebra o merge
    até alguém ajustar o ruleset ([git-repository](./git-repository.md)). `config-check`
    roda no job que já valida a API.
14. **Recarregamento não derruba o que está de pé, nem ressuscita o que morreu.** Ferramenta de
    recarregamento que **mata** o processo quando o build falha transforma erro de compilação em
    API fora do ar: o alvo de desenvolvimento serve o **último build bom** até o próximo que
    compile. E ela **não** reinicia processo que morreu — só a próxima mudança de arquivo o traz de
    volta; a API some sem ninguém ter mexido, e o sintoma é o alarme.

## `setup`

Um alvo que deixa a máquina pronta, idempotente, sem surpresa:

1. baixa dependências (`go mod download`, `npm ci`, o browser do Playwright);
2. copia `.env.example` para `.env` **só se `.env` não existir** — nunca sobrescreve;
3. roda `lefthook install`;
4. roda `config-check` para provar que a configuração copiada é válida;
5. imprime o próximo passo (`make db-up`, `make run`).

O passo 4 é o que transforma "copiei o exemplo" em "a cópia funciona". Sem ele, o erro
aparece no primeiro `make dev`, longe da causa.

`setup` **instala** hooks, não os executa: execução é do Git, no `pre-commit`, e as regras
de hook estão em [git-workflow](./git-workflow.md). `setup` também não configura conta,
chave ou credencial — isso não é papel do repositório.

## `format` e `lint`

São dois alvos porque têm contratos opostos:

| | `format` | `lint` |
| --- | --- | --- |
| Efeito | escreve no arquivo | só lê |
| Quem chama | hook de `pre-commit` | CI |
| Pode falhar? | por erro de ferramenta | por violação de regra |

`lint` que reescreve arquivo esconde violação e faz a CI passar num diff que ninguém viu.
Hook que só verifica obriga a pessoa a rodar dois comandos para commitar.

Exceção deliberada: o hook pode chamar a ferramenta **por arquivo staged** em vez do alvo,
porque precisa restagear o que corrigiu (`stage_fixed`). Nesse caso, o comando do hook e o
comando do alvo são os mesmos, só muda o escopo — divergir de ferramenta continua proibido.

## Testes

- `test` roda o unitário de **todos** os apps, sem Docker, sem rede e sem serviço externo;
  se passa só na máquina de quem escreveu, não é unitário. Meta: menos de 60 s.
- `test-integration` exige Docker e pode ser lento; nunca entra em `pre-push`.
- `test-e2e` e `test-e2e-headless` exigem Docker e o browser, e são os mais frágeis dos três.
  São dois alvos com contratos opostos: `test-e2e` abre o **Playwright UI** e fica esperando
  (depurar), `test-e2e-headless` roda e termina — e é o que a CI executa em PR de fluxo crítico.
- `test-e2e` é de longa duração: como o `dev`, precisa derrubar o banco dele no `Ctrl-C`
  (regra 11) — o UI não roda o teardown num `SIGINT`.
- App sem teste não ganha alvo próprio: o alvo é do monorepo e falha se um app ficar sem
  cobertura de unitário.

Níveis e o que cada um cobre estão em [testing](./testing.md).

## Geração e contrato

- `generate` é **determinístico e idempotente**: rodar duas vezes sem mudar o contrato
  produz o mesmo byte, e o resultado é commitado junto com a mudança do contrato.
- `generate-check` roda `generate` e falha se sobrar diff. A CI usa esse alvo em vez de
  escrever `git diff --exit-code` no YAML: a regra fica num lugar, testável localmente.
- Código gerado nunca é editado à mão, e o cabeçalho do arquivo diz de onde ele vem.

## `help`

O `help` é documentação executável. Além dos alvos, imprime os pré-requisitos da máquina
(versão de Go e Node, Docker, `gitleaks`) para que o primeiro erro seja legível.

`help` indexa **alvos**; `config-help` descreve **configuração** (o que cada variável aceita
e o valor em uso). São perguntas diferentes, e misturar as duas num alvo só faz o `help`
virar despejo.

```console
$ make
Alvos:
  help               Lista os alvos
  setup              Instala dependências, cria .env e instala os hooks
  ...
Requisitos: Go 1.27, Node 22, Docker (testes de integração e banco)
```

## O que não entra no Makefile

| Não entra | Onde fica |
| --- | --- |
| Executar hook | Git, via `lefthook` — ver [git-workflow](./git-workflow.md) |
| `git push`, `git tag`, abrir PR | pessoa ou agente, com `git`/`gh` |
| Deploy e operação de produção | runbook do produto |
| Release, versão e changelog | `release-it`, a partir dos títulos de PR |
| Segredo, token, conta | ambiente da pessoa, nunca o repositório |
| Comando destrutivo em alvo remoto | proibido |

Makefile que começa a virar painel de operação é sinal de que faltou um runbook.

## Conformidade

Divergência entre este padrão e o repositório de código é bug em um dos dois, e vive no
board — não aqui. Tabela de dívida dentro do padrão envelhece, mente e ninguém atualiza.
