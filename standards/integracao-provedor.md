# Padrão de integração com provedor

## Fronteira

- Toda chamada passa pela **porta** `internal/whatsapp/port.go`; nenhum pacote de negócio
  importa o cliente do provedor ([ADR-017](../products/prospecta/adr/017-provedor-pilot-status.md)).
- O adaptador normaliza o payload do provedor para o modelo interno. O domínio nunca vê
  `entry[].changes[]`.
- Credencial de serviço, com escopo próprio; nunca sessão de usuário.

## Webhook de entrada

| Regra | Detalhe |
| --- | --- |
| Assinatura | HMAC-SHA256 do **corpo cru**, comparação em tempo constante |
| Replay | exigir timestamp dentro de janela (±5 min) e deduplicar por id estável |
| Resposta | `200` em menos de 5 s; processamento sempre assíncrono |
| Duplicata | `200` sem reprocessar |
| Evento desconhecido | `200` + log `info`, nunca `5xx` |
| Payload inválido | `200` + log `warn` (evita retry infinito de erro permanente) |
| Falha transitória nossa | `5xx` para o provedor reenviar |
| Número de outra instalação | `200` + descarte com `warn` |

Ids para dedupe, em ordem: `wamid` da mensagem, id interno do provedor, id do evento
(`number.*`, `account.*`). **Nunca** deduplicar por conteúdo.

## Envio

- Toda mensagem com `Idempotency-Key` derivada de dado estável (`conversa + regra + janela`).
- Antes de enviar: checar **janela** (`service-window`), opt-out, elegibilidade, posse.
- Template quando fora da janela; texto livre nunca é "quase template".
- `markRead: false` nas mensagens do bot, para o atendente ver a conversa como nova.
- Retry só em timeout, `5xx` e `429` do provedor; `4xx` de negócio não se repete.
- Backoff exponencial com jitter, máximo de 3 tentativas, depois dead letter com alerta.

## Falhas silenciosas

- Varrer falhas por status (`GET .../messages?status=FAILED`), porque nem toda falha chega
  em webhook.
- Monitorar `circuitOpen` (webhook pausado) e `number.disconnected`.
- `131060` é esperado na primeira mensagem: `warn`, não `error`, sem marcar conversa como
  falha.

## Matriz de capacidade

O que o canal faz e o que não faz — para o produto não prometer o impossível:

| Recurso | Suportado | Observação |
| --- | --- | --- |
| texto, mídia, template | sim | mídia é copiada para o nosso storage |
| botões (até 3), lista (até 10) | sim | só em sessão, não em template |
| localização (pin) | sim | só em mensagem livre |
| botão de URL em template | sim | usado no "ver no mapa" |
| **grupos** | **não** | fica no app da escola |
| **chamadas** | **não** | idem |
| insights de template | não em coexistência | métrica sai do nosso banco |

## Testes

- Fixtures de payload real **anonimizado** por caso: texto, mídia, botão, status,
  `referral`, duplicata, assinatura inválida, `131060`.
- Simulador local de webhook no runbook de desenvolvimento.
- Contrato do parser: amostra gravada vira teste; mudança de payload fica vermelha antes de
  virar bug.

## Troca de provedor

Checklist mínimo: adaptador novo conforme a porta, mesmo conjunto de fixtures passando,
número de teste em paralelo, comparação de eventos por uma semana, re-onboarding do número
com janela planejada, e o adaptador antigo disponível por um ciclo.
