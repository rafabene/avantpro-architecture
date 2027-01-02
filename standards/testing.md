# Padrão de testes

## Três níveis

| Nível | O que cobre | Dependência | Comando |
| --- | --- | --- | --- |
| unitário | domínio, regra, cálculo de tempo, mapeamento de erro | nenhuma | `make test` |
| integração | repositório, fila, reserva atômica, migração | Postgres via testcontainers | `make test-integration` |
| e2e | jornada crítica no navegador | Docker e o browser | `make test-e2e-headless` (o da CI); `make test-e2e` abre o Playwright UI |

O comando é sempre o alvo do Makefile: dentro dele está `go test`, `go test -tags=integration`
e Playwright. Comando de ferramenta em documento diverge em silêncio quando o gerenciador de
pacotes muda — alvo não. Regras do Makefile em [makefile](./makefile.md).

A separação por build tag existe para que o teste rápido não dependa de Docker.

## O que testar em cada nível

- **Unitário**: regra de domínio, cálculo de tempo, máquina de estados, autorização por
  objeto, tradução de erro, parser de payload de terceiro.
- **Integração**: concorrência real (dois pedidos pela mesma linha), unicidade no banco, fila
  com `SKIP LOCKED`, migração ida e volta, exclusão.
- **E2E**: as poucas jornadas que quebram o produto — as mais caras, e as que ninguém percebe
  quebradas. A lista é do produto (`negocio/processo.md`).

## Determinismo

- **Relógio injetado**, nunca `time.Now()` no domínio: todo prazo e toda fórmula de tempo do
  produto (`negocio/regras.md`) é testado com clock falso.
- **Fuso explícito** nos testes — o do negócio, fixo; nunca o da máquina de CI.
- Sem `sleep`: fila é testada chamando o worker com tempo avançado.
- Aleatoriedade e UUID com seed/injeção quando afetarem asserção.

## Fixtures de webhook

- Um arquivo por caso em `testdata/webhook/`: mensagem, mídia, botão, status, duplicata,
  assinatura inválida. As fixtures concretas ficam com o contrato do produto.
- Os exemplos do produto viram teste, não documentação morta: caso de `negocio/` que ninguém
  testa é caso que ninguém garante.
- Payload real só depois de anonimizado: nunca telefone, nome ou mídia de pessoa real.

## Contrato

- Resposta validada contra a spec OpenAPI na CI (rota sem spec quebra o build).
- Parser do provedor testado com amostra real gravada — mudança de payload vira teste
  vermelho, não bug em produção.
- O bot é determinístico: com texto fixo, a saída é comparável por igualdade; a classificação
  de IA é testada por **evals** (conjunto rotulado), não por igualdade.

## Cobertura

- Domínio e autorização: mínimo **80%** de linha.
- Handler: coberto pelo teste de integração da rota; número absoluto não é meta.
- Cobertura não substitui teste de comportamento: teste que só chama função para subir o
  número é ruído.

## Gates da CI

1. build + `go vet` + `staticcheck`;
2. unitário;
3. integração (Postgres via testcontainers), com as migrações (`up` e `down`);
4. lint do front + `tsc --noEmit`;
5. contrato (spec × rota);
6. e2e — em **todo** PR: check obrigatório que não reporta trava o merge
   ([git-repository](./git-repository.md)).

## Isolamento do ambiente

O teste não compartilha recurso com o ambiente de desenvolvimento — banco, portas (API e front),
volume: tudo é dele, e **fixo**, porque o teste precisa saber onde as coisas estão.

Recurso compartilhado faz o teste apagar ou ocupar o que a pessoa está usando, e o acoplamento é
invisível até doer: o banco do dev some, ou a API do dev cai porque a porta estava tomada.

## Dados de teste

- Nomes fictícios, sempre; nunca dado real, nem "só no ambiente de teste".
- Massa criada por factory, não por SQL copiado de produção.
- Banco de integração sempre descartável e recriado por container.

## Teste instável

- Teste que falha de forma intermitente é **quarentena com prazo**, não `retry` na CI.
- `retry` esconde corrida real; a corrida é o bug.
