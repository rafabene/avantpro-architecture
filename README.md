# avantpro-architecture

Arquitetura e decisões da linha AvantPro. Este repositório é a fonte da
verdade para **o que** foi decidido e **como** os produtos funcionam; o código-fonte
vive em repositórios separados, apontados pelo catálogo abaixo.

## Catálogo de produtos

| Produto | Código-fonte | Estado |
| --- | --- | --- |
| [Prospecta](./products/prospecta/README.md) — CRM conversacional (WhatsApp) | [`avantpro-prospecta`](https://github.com/rafabene/avantpro-prospecta) | Em definição |

Toda pasta em `products/` precisa de uma linha aqui. É este catálogo que permite
mover, dividir ou fundir repositórios de código sem quebrar a documentação.

## Estrutura

```text
standards/    # padrões globais: API, erros, dados, integração, IA, frontend, testes, makefile, git, segurança, execução
products/     # um diretório por produto
  _template/  # esqueleto para um produto novo (copiar, não editar)
  _archived/  # produtos descontinuados (criado sob demanda)
```

Não existe pasta `adr/` na raiz. Toda ADR é do produto que ela governa; quando um
segundo produto precisar da mesma decisão, ela é promovida para `adr/` na raiz — e só
então a pasta é criada.

Cada produto segue o mesmo formato:

```text
products/<produto>/
├── README.md          # escopo, responsáveis, repos de código
├── negocio/           # o que o dono do negócio decide
│   ├── processo.md    # fluxo: atores, estados, tempos, métricas
│   ├── regras.md      # políticas que o sistema faz cumprir
│   ├── roteiros.md    # copy das mensagens
│   ├── glossario.md   # vocabulário do negócio (o que é decisão de nome)
│   └── exemplos.md    # cenários de conversa como critério de aceite (opcional)
├── adr/               # decisões de arquitetura, numeradas
├── interface.md       # telas, operações e recusas visíveis
├── arquitetura.md     # como o sistema funciona
├── ROADMAP.md         # cadência de entregas do produto
└── runbooks/          # operação, criado quando o procedimento existir
```

A separação é por natureza da decisão, não por assunto:

| Pergunta | Onde responde |
| --- | --- |
| "A escola promete o quê, para quem, em quanto tempo?" | `negocio/` |
| "Por que o sistema foi construído assim?" | `adr/` |
| "Como o sistema funciona hoje?" | `arquitetura.md` |
| "O que a tela garante e recusa?" | `interface.md` |
| "O que fazer quando algo quebra?" | `runbooks/` |

## Regras de escopo

1. **ADR é decisão de arquitetura.** Qualifica quando muda estrutura, interface,
   modelo de dados, integração ou característica operacional — e continua válida se a
   escola mudar de preço, promessa ou público. Regra de negócio ("quantas vezes
   remarcar"), promessa comercial ("aula de presente no aniversário") e escopo de
   produto **não são ADR**: vão para `negocio/` ou para o `README.md`.
2. **ADR é sempre do produto.** Numeração independente por produto, começando em 001
   e nunca reaproveitada. Decisão que se repete em outro produto é **promovida** para
   `adr/` na raiz só quando o segundo produto existir — até lá, um escopo global vazio
   é promessa sem conteúdo.
3. **Produto novo nasce com escopo.** Só crie `products/<produto>/` com `README.md`
   preenchido e ao menos uma ADR ou uma regra. Pasta vazia com um README de duas
   linhas é dívida, não documentação.
4. **Contrato não mora aqui.** OpenAPI e schemas vivem no repositório de código, em
   `packages/contracts/`, junto de onde são gerados e consumidos. Este repositório
   descreve comportamento, invariantes e decisões — não artefato de build.
5. **Nada de segredo.** Sem tokens, senhas, chaves ou dumps de produção. Variáveis
   de ambiente aparecem só como nome e descrição.
6. **ADR não cita ticket.** Link de Jira vai em `arquitetura.md` ou no README do
   produto; decisão é atemporal.

## Como adicionar um produto

```bash
cp -R products/_template products/<produto>
mv products/<produto>/README.template.md products/<produto>/README.md
```

Depois preencha `README.md`, escreva a primeira ADR em
`products/<produto>/adr/001-<decisao>.md` e adicione a linha no catálogo acima.
