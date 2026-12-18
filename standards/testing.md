# Padrão de testes

## Três níveis

| Nível | O que cobre | Dependência | Comando |
| --- | --- | --- | --- |
| unitário | domínio, regra, cálculo de tempo, mapeamento de erro | nenhuma | `make test` |
| integração | repositório, fila, reserva atômica, migração | Postgres via testcontainers | `make test-integration` |
| e2e | jornada no navegador: assumir conversa, agendar, registrar aula | stack de pé | `make e2e` (Playwright) |

O comando é sempre o alvo do Makefile: dentro dele está `go test`, `go test -tags=integration`
e Playwright. Comando de ferramenta em documento diverge em silêncio quando o gerenciador de
pacotes muda — alvo não. Regras do Makefile em [makefile](./makefile.md).

A separação por build tag existe para que o teste rápido não dependa de Docker.

## O que testar em cada nível

- **Unitário**: máquina de estados da conversa, cálculo de `t0 + 20h`/`+4d`/`+7d`,
  reancoragem, janela de 24h, autorização por objeto, tradução de erro, parser de payload.
- **Integração**: claim concorrente de conversa (`409`), reserva da última vaga (`201`+`409`),
  `SKIP LOCKED` da fila, migração ida e volta, soft/hard delete.
- **E2E**: as três jornadas que quebram o produto — inbox assume e responde, agendamento com
  vaga real, presença + avaliação + matrícula.

## Determinismo

- **Relógio injetado**, nunca `time.Now()` no domínio: os prazos (D-1 18h, D-0 2h antes,
  20h, 4d, 7d) são testados com clock falso.
- **Fuso explícito** do playbook nos testes; nunca o fuso da máquina de CI.
- Sem `sleep`: fila é testada chamando o worker com tempo avançado.
- Aleatoriedade e UUID com seed/injeção quando afetarem asserção.

## Fixtures de webhook

- Um arquivo por caso em `testdata/webhook/`: mensagem, `referral`, botão, status,
  `131060`, assinatura inválida, `wamid` repetido.
- Casos derivados de `negocio/roteiros.md` e `negocio/processo.md` — os exemplos de conversa
  viram teste, não documentação morta.
- Payload real só depois de anonimizado: nunca telefone, nome ou mídia de cliente.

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
3. integração (serviço de Postgres);
4. lint do front + `tsc --noEmit`;
5. contrato (spec × rota);
6. e2e em PR que toca fluxo crítico;
7. verificação de migração (up e down).

## Dados de teste

- Nomes fictícios e escola genérica; nunca dado real, nem "só no ambiente de teste".
- Massa criada por factory, não por SQL copiado de produção.
- Banco de integração sempre descartável e recriado por container.

## Teste instável

- Teste que falha de forma intermitente é **quarentena com prazo**, não `retry` na CI.
- `retry` esconde corrida real; a corrida é o bug.
