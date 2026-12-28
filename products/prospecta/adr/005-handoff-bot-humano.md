# ADR-005: Handoff bot → humano com posse de conversa

## Status

Proposta

Data: 2026-12-15

## Contexto

O bot qualifica e o humano assume. Isso significa que dois atores podem responder a
mesma conversa. Sem regra explícita, o resultado conhecido é: o atendente assume, o
bot não sabe, e o lead recebe o passo 3 da qualificação junto com a resposta humana.

Também há o caso inverso: o lead qualifica de madrugada, ninguém assume, e ele fica
sem resposta — que é exatamente o problema que o produto existe para resolver.

## Alternativas consideradas

1. **Bot e humano escrevem livremente** — simples, e produz mensagem contraditória.
2. **Bot sempre responde, humano só observa** — elimina a autonomia do atendente, que
   é o motivo de existir handoff.
3. **Estado de conversa com posse única** — um dono por vez, troca explícita.

## Decisão

A `Conversa` tem `estado` e `dono`, e **só o dono atual pode enviar mensagem**:

| Estado | Quem envia | Transição |
| --- | --- | --- |
| `bot` | bot | critérios atendidos → `aguardando_humano`; opt-out → `encerrada` |
| `aguardando_humano` | bot (mensagem de espera, se configurado) | atendente assume → `humano`; SLA estourado → **alerta, sem voltar ao bot** |
| `humano` | atendente com posse | atendente encerra → `encerrada` |
| `encerrada` | ninguém, exceto nova campanha | novo lead reabre como `bot` |

Mecânica:

- Assumir é operação atômica: dois atendentes não assumem a mesma conversa, e quem perde
  fica sabendo quem está com ela.
- Assume-se a conversa da fila e também a humana **sem dono na inbox** — a que alguém
  respondeu pelo app ([ADR-016](./016-coexistencia-app-e-api.md)). Sem isso, ela ficaria fora
  do alcance da inbox até encerrar.
- Só o dono libera, e liberar devolve a conversa à fila **sem perder o lugar**: a espera
  conta de quando começou, não de quando foi solta.
- A posse tem TTL e precisa de heartbeat da inbox aberta; sem heartbeat, a conversa
  volta para a fila. Isso evita conversa presa com atendente que foi almoçar. A expiração
  fica na trilha de auditoria sem ator, dizendo de quem era a posse.
- Todo envio que **nós** fazemos grava `autor` (`bot` ou `usuario_id`) na `Mensagem`.
  Auditoria de quem falou o quê não é opcional em atendimento.
- O bot nunca envia se `estado = humano`, mesmo que a regra de cadência dispare.
- Fila de espera visível na inbox, ordenada por tempo de espera, não por chegada.

## Consequências

- Duas máquinas de estado passam a existir: a do funil e a da conversa. Misturá-las
  em um único campo `status` é a forma mais rápida de criar bug de transição
  impossível. Ficam separadas.
- Exige infraestrutura de tempo real para a inbox refletir posse e novas mensagens
  sem `F5`. A decisão foi **SSE**, não WebSocket, por ser push unidirecional
  servidor → cliente (ver [ADR-006](./006-frontend-react-spa.md)).
- SLA estourado **não** devolve a conversa ao bot: ela permanece na fila e gera
  alerta. Devolver ao bot faria ele responder por cima de um atendente ocupado, que é
  exatamente o erro que esta ADR existe para evitar.
- A **escalação notifica a fila na hora**; o alerta de 20 minutos é a segunda rede. Sem
  notificação imediata, o lead espera em silêncio até o SLA estourar — e "deixei sua
  conversa com a equipe" vira mentira.
- **Resposta enviada pelo WhatsApp Business app também é posse humana.** Com coexistência
  ([ADR-016](./016-coexistencia-app-e-api.md)), o webhook `smb_message_echoes` avisa que
  alguém respondeu pelo celular; o bot silencia a conversa como faria ao assumir na inbox.
  Essa mensagem **não tem `autor`**: quem respondeu estava no celular, e não sabemos qual
  pessoa — o que diz que ela saiu da nossa UI, e não da API, é a `origem` (`app`, contra `api`
  no que sai por nós).
- **O SLA é meta interna, nunca promessa no texto.** Nenhuma mensagem diz prazo ao lead.
- **Nota**: a classificação do SLA foi revista pela
  [ADR-023](./023-sla-como-dado-do-playbook.md) — o prazo deixou de ser meta interna fixa e
  passou a ser dado editável da escola. A decisão de handoff desta ADR segue valendo.
- Como a conversa pode ficar parada esperando humano, o alerta precisa de destino
  (administrativo) e de registro de tempo de espera; sem isso, o SLA de 20 minutos é
  só uma frase em `negocio/regras.md`.
- **Gatilho de revisão**: mais de um atendente precisando colaborar na mesma
  conversa (aí o modelo de posse única precisa de co-dono ou nota interna).
