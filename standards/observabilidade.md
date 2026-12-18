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

## Métricas mínimas

| Grupo | Métrica | Para quê |
| --- | --- | --- |
| Fila | `fila_pendentes`, `fila_idade_maxima_segundos`, `fila_dead_letter_total` | detectar worker parado antes do cliente |
| Envio | `mensagens_enviadas_total{categoria}`, `mensagens_falhas_total{motivo}` | custo e saúde do canal |
| Webhook | `webhooks_recebidos_total`, `webhooks_duplicados_total`, `webhook_atraso_segundos` | ingestão saudável |
| Atendimento | `conversas_aguardando`, `espera_p95_segundos` | SLA real, não prometido |
| Canal | `numero_desconectado_total`, `circuit_open` | canal caiu |
| Custo | `templates_enviados_total{categoria}` | fatura previsível |
| Negócio | `agendamentos_total`, `comparecimentos_total`, `matriculas_total` | funil |

Nome de métrica segue o [glossário](./glossario.md): métrica de negócio em português
(`fila_pendentes`, `conversas_aguardando`), métrica técnica em inglês
(`http_requests_total`, `circuit_open`), `_total` no acumulador. Rótulo nunca tem PII — id de conversa em métrica é proibido (alta cardinalidade
e dado pessoal).

## Alertas (com limiar e dono)

| Alerta | Limiar | Dono |
| --- | --- | --- |
| Dead letter | `> 0` por 5 min | dev |
| Fila parada | mais antigo `> 10 min` | dev |
| Webhook pausado | `circuit_open = 1` | dev |
| Número desconectado | evento recebido | dev + escola |
| Falha de envio | `> 5%` em 15 min | dev |
| Espera no atendimento | `p95 > 20 min` em horário comercial | escola |
| Erro `5xx` | `> 1%` em 15 min | dev |
| Backup atrasado | sem backup há 24h | dev |

Alerta sem dono e sem ação definida é ruído; se não há o que fazer, não alertar.

## SLO

| Serviço | Alvo | Janela |
| --- | --- | --- |
| Inbox disponível em horário comercial | 99% | 30 dias |
| Envio de mensagem aceito | 99% | 30 dias |
| Ingestão de webhook (p95) | < 2 s | 7 dias |
| Fila drenada (p95) | < 5 min | 7 dias |

**SLO é interno.** Nada disso vira promessa ao lead — a regra da
[ADR-005](../products/prospecta/adr/005-handoff-bot-humano.md) continua valendo: o texto
não promete prazo.

## Dashboards

Dois, separados:

1. **Operação** — fila, canal, erros, espera. Quem olha é o dev.
2. **Negócio** — funil, no-show, fora do roteiro, toques humanos. Quem olha é a escola.

Misturar os dois faz o dono olhar latência e o dev olhar conversão.

## O que não é métrica

- Total de mensagens sem contexto (cresce com o uso e não indica saúde).
- Número de leads sem taxa (não diz se melhorou).
- Qualquer contagem por conversa individual.

## Retenção

Métricas agregadas: 13 meses. Logs: 90 dias ([ADR-019](../products/prospecta/adr/019-lgpd-retencao-e-eliminacao.md)).
