# Padrão de execução

Como o trabalho é organizado no board. Ele mostra **status**, não decisão: o porquê está nas
ADRs e o "o que entra em cada fase" está no roadmap do produto.

## Colunas

| Coluna | Significado |
| --- | --- |
| `Backlog` | não começou |
| `Pronto` | especificado, sem bloqueio pendente |
| `Em andamento` | em execução |
| `Em revisão` | PR aberto |
| `Concluído` | mergeado e verificado |

Campos do item: fase, área, tamanho, ADR relacionada e alvo (data, usada no roadmap).

## Hierarquia

- **Status mora na filha; a pai é resumo.** A feature só sai de `Backlog` quando a primeira
  filha começa.
- **Nada de item duplicado.** A filha aparece no board **e** na lista de sub-issues da pai; não
  precisa de linha na descrição.
- **Sem sincronização automática de status.** A feature é atualizada à mão, e só em dois
  momentos: ao começar a primeira filha (`Em andamento`) e ao fechar a última (`Concluído`). A
  direção inversa — pai mandar nas filhas — marcaria como "em andamento" trabalho que ninguém
  começou.

## Views

Views são criadas na interface, não por API. O conjunto mínimo:

| View | Layout | Filtro | Agrupamento |
| --- | --- | --- | --- |
| **Agora** (padrão) | Board | aberto, sem backlog nem concluído, sem feature | status |
| Backlog | Board | aberto, em `Backlog`, sem feature | issue pai |
| **Features** | Tabela | só features | fase |
| Roadmap | Roadmap | features abertas | fase, data = alvo |
| Por área | Tabela | aberto | área → fase |
| Bugs | Tabela | aberto, de bug | área |
| Feito | Tabela | concluído nos últimos 30 dias | — |

Acima de ~60 itens, filtrar por fase ou área em vez de esconder sub-ticket: esconder filha é o
que faz "faltar infraestrutura" no backlog.

## Automação

Só o que o Project oferece **nativo** (Project → Workflows): auto-add de sub-issues e item
fechado → concluído. Status que dependa de script vira status que ninguém audita.
