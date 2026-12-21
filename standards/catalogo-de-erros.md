# Catálogo de erros

Código estável, público e legível por máquina. O front faz `switch` no `code`; **nunca na
mensagem**. Uma vez publicado, um código não é renomeado — nasce outro.

## Formato

`DOMINIO_MOTIVO`, em maiúsculas e ASCII. O idioma segue a regra do
[glossário](./glossario.md) ([ADR-021](../products/prospecta/adr/021-idioma-de-identificador.md)):

| Tipo de erro | Idioma | Exemplos |
| --- | --- | --- |
| regra de negócio | português | `TURMA_SEM_VAGA`, `JANELA_FECHADA` |
| mecanismo | inglês | `UNAUTHENTICATED`, `NOT_FOUND`, `INVALID_SIGNATURE`, `VERSION_CONFLICT` |

O código diz **o que o cliente deve fazer**, não onde o erro nasceu: `TURMA_SEM_VAGA` é
negócio, `VERSION_CONFLICT` é protocolo.

## Onde o catálogo vive

O **catálogo concreto** vive no contrato, em `packages/contracts/erros.md` do repositório de
código: uma **tabela** com `code`, `http` e `retry` por linha, agrupada por domínio. Este padrão
define a convenção — a lista é contrato, e contrato não mora aqui (regra 4 do `README.md`).

A tabela é de propósito. O arquivo **não tem leitor de código**, e formato de máquina sem
consumidor é estrutura hipotética: ele nasceu YAML quando foi movido para cá, e voltou a ser
tabela. Colunas fixas servem às duas pontas — quem lê de cima a baixo e a checagem que ainda vai
existir.

A divisão existe para não haver segunda fonte: a revisão de código confere que o `code` novo
está lá, em vez de manter duas tabelas que envelhecem em ritmos diferentes.

## Regras

1. `code` é contrato público: renomear quebra o front. Criar código novo e manter o antigo
   como alias por um ciclo.
2. Um `code` ↔ um `type` da RFC 9457 ↔ uma entrada no catálogo.
3. `HTTP` e `Retry` são decididos no catálogo, não no handler.
4. A mensagem para o usuário vem do **corpo**: `detail` no erro de topo, `errors[].message`
   no de campo — os dois escritos para o usuário. O `code` decide comportamento, não texto
   ([frontend](./frontend.md)).
5. Código novo entra no mesmo PR que o cria, com teste do caminho que o produz.

## Como adicionar

1. Escolher domínio e motivo (`<DOMINIO>_<MOTIVO>`) e o idioma pela regra de
   [glossário](./glossario.md): regra de negócio em português, mecanismo em inglês.
2. Definir HTTP e se é retryável.
3. Adicionar a linha em `packages/contracts/erros.md`.
4. Criar a constante no código, com o mesmo nome.
5. Testar a resposta: status, `code` e `type`.
