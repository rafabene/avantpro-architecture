# Padrão de observabilidade

Complementa [logging](./logging.md): aqui ficam métricas, saúde e alerta.

## Health

| Rota | Responde | Conteúdo |
| --- | --- | --- |
| `/health/live` | o processo está vivo | `200` com `{"status":"ok"}` |
| `/health/ready` | pode receber tráfego | banco, fila e presença de credencial |

`ready` devolve só `ok`/`falha` por dependência — nunca versão de banco, host ou erro
interno:

```json
{"status": "ok", "dependencies": {"database": "ok", "credential": "ok"}}
```

`200` quando todas as dependências estão `ok`, `503` quando qualquer uma está `fail`.
Dependência nova entra no objeto sem mudar o formato; dependência que ainda não existe no
runtime **não** entra — check que responde `ok` sempre é mentira e esconde a falha que
deveria pegar.

`live` responde **só** `status`, e essa restrição é regra: nada de dependência, versão,
uptime ou commit. Campo novo ali vira contrato e, pior, motivo para o orquestrador
reiniciar um processo saudável — liveness que depende de algo não é liveness.

## Nomear métrica

Métrica de negócio em português, métrica técnica em inglês, `_total` no acumulador — a
fronteira é a mesma dos identificadores ([glossário](./glossario.md)). Rótulo **nunca** tem
PII: id de recurso ou de pessoa em métrica é proibido (alta cardinalidade **e** dado pessoal).

## O que medir

A lista de métricas, os limiares de alerta com dono e os alvos de SLO são **decisão do
produto** — vivem no `arquitetura.md` dele. O que este padrão fixa:

- **toda métrica tem dono e ação**: alerta sem dono e sem o que fazer é ruído, não observabilidade;
- **SLO é interno**. Ele mede, não promete: nenhum alvo vira promessa ao cliente na tela ou no
  texto;
- **painel de operação e painel de negócio são separados**. Misturar faz quem olha latência
  olhar conversão, e ninguém olha o que importa;
- **retenção de métrica e de log** é decisão de LGPD do produto
  ([ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md)); o número vive lá,
  não aqui.

## O que não é métrica

- Contagem sem denominador: cresce com o uso e não diz se melhorou.
- Total do que só aumenta, sem taxa nem janela.
- Qualquer coisa por indivíduo — vira dado pessoal e cardinalidade alta ao mesmo tempo.
