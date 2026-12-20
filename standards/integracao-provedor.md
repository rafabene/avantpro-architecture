# Padrão de integração com provedor

## Fronteira

- Toda chamada passa por uma **porta**; nenhum pacote de negócio importa o cliente do
  provedor ([ADR-017](../products/prospecta/adr/017-provedor-pilot-status.md)).
- O adaptador normaliza o payload do provedor para o modelo interno: **o domínio nunca vê o
  payload de terceiro**.
- Credencial de serviço, com escopo próprio; nunca sessão de usuário.

## Webhook de entrada

| Regra | Detalhe |
| --- | --- |
| Assinatura | HMAC-SHA256 do **corpo cru**, comparação em tempo constante |
| Replay | provedor que manda timestamp: exigir dentro da janela (±5 min). Provedor que **não** manda: a defesa é a dedupe pela chave da entrega, e o atraso máximo possível é o do retry dele — não há janela a conferir |
| Resposta | `200` significa **gravado**: processe na requisição. Só o que é lento — a reação, com bot, IA e envio — fica fora dela, porque amarra o aceite a terceiros. Guardar o corpo cru para processar depois é guardar conteúdo de mensagem em repouso (ADR-019) |
| Duplicata | `200` sem reprocessar: a dedupe é da ingestão, na mesma transação do efeito, e repetir não pode duplicar efeito |
| Evento desconhecido | `200` + log `info`, nunca `5xx` |
| Payload inválido | `200` + log `warn` (evita retry infinito de erro permanente) |
| Falha transitória nossa | `5xx` para o provedor reenviar |
| Número de outra instalação | `200` + descarte com `warn` |

Ids para dedupe, em ordem de confiabilidade: id da mensagem no provedor, id interno dele, id
do evento. **Nunca** deduplicar por conteúdo.

## Envio

- Toda mensagem com `Idempotency-Key` derivada de dado **estável** do domínio — nunca de
  timestamp nem de texto.
- Antes de enviar: checar **estado do canal e do destinatário** (janela de sessão, opt-out,
  elegibilidade, quem atende). Envio em estado inválido é bug de fluxo, não erro do provedor.
- O que o canal exige por tipo de mensagem é contrato de integração: vive com o produto.
- Retry só em timeout, `5xx` e `429` do provedor; `4xx` de negócio não se repete.
- Backoff exponencial com jitter, máximo de 3 tentativas, depois dead letter com alerta.

## Falhas silenciosas

Nem toda falha do provedor chega por webhook: varrer por status e monitorar o canal pausado e
o número desconectado. Código do provedor que significa "aguarde" é `warn`, não `error`. Os
códigos concretos e o que cada um significa são contrato de integração do produto.

## Testes

- Fixtures de payload real **anonimizado**, um por caso que dói: texto, mídia, botão, status,
  duplicata, assinatura inválida. As fixtures concretas ficam com o produto.
- Simulador local de webhook no runbook de desenvolvimento.
- Contrato do parser: amostra gravada vira teste; mudança de payload fica vermelha antes de
  virar bug.

## Troca de provedor

Checklist mínimo: adaptador novo conforme a porta, mesmo conjunto de fixtures passando,
número de teste em paralelo, comparação de eventos por uma semana, re-onboarding do número
com janela planejada, e o adaptador antigo disponível por um ciclo.
