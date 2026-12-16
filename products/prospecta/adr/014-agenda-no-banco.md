# ADR-014: Agenda no banco, sem Cal.com e sem Google Calendar bidirecional

## Status

Proposta

Data: 2026-12-16

## Contexto

O agendamento do Prospecta não é "escolher um horário livre na agenda de alguém". É
**reservar uma vaga numa turma que já existe**: o aluno entra numa aula regular com
capacidade própria ([ADR-007](./007-reserva-atomica-de-vaga.md)).

Quem precisa *ver* o agendamento: o atendente, na inbox, e a professora, no dia da
aula. Daí a pergunta sobre Google Calendar ou Cal.com.

## Alternativas consideradas

| Opção | Encaixe no domínio | Custo | Risco |
| --- | --- | --- | --- |
| **Banco + UI própria** | Exato: vaga em turma com capacidade | Nenhum | Nenhum |
| Cal.com / Calendly | Agenda individual por pessoa; "vaga em turma" vira evento de grupo com trabalho extra | Assinatura + webhooks | Duas fontes de capacidade, reserva atômica perdida |
| Google Calendar bidirecional | Agenda é de pessoa, não de turma | OAuth por escola, refresh token, manutenção | Disponibilidade passa a ter dois donos |
| Google Calendar só envio | Bom o suficiente para a professora ver o dia | OAuth + token | Um evento duplicado ou perdido por falha de API |
| **Feed ICS somente leitura** | Assinatura de calendário, sem credencial | ~zero | Nenhum: é só leitura |

## Decisão

**A agenda vive no banco** e a UI da inbox é a interface. Nenhuma agenda externa é
fonte de verdade.

- **Cal.com e similares: rejeitados.** O produto deles é agendar reunião entre duas
  partes; o nosso é ocupar assento em turma com capacidade. Adotar Cal.com significaria
  manter a capacidade em dois lugares e perder a reserva atômica — o problema que a
  ADR-007 resolveu.
- **Google Calendar bidirecional: rejeitado.** Disponibilidade pertence à turma, não ao
  calendário pessoal de alguém. Bidirecional cria segundo dono da vaga: alguém bloqueia
  o horário no calendário e o bot continua oferecendo.
- **Feed ICS somente leitura: aceito como conveniência, no v1.1.** Um endpoint
  `GET /calendar.ics` com os agendamentos do dia, que a escola assina no Google
  Calendar, Apple Calendar ou Outlook. Dá visibilidade à professora sem OAuth, sem token
  e sem risco de escrever errado.
- **Google Calendar API: só se houver exigência de escrita** (evento no calendário
  pessoal de cada professora, com notificação própria). Nesse caso, envio unidirecional
  a partir do nosso banco, com o banco continuando como fonte da verdade.

## Consequências

- Durante o piloto, a professora consulta a inbox ou o feed ICS. Se ela já usa a agenda
  do SisDança ([ADR-013](./013-fronteira-com-sisdanca.md)), o ICS pode até ser
  redundante — decidir depois de ver como a escola trabalha.
- Sem OAuth, não há risco de credencial expirada derrubar a visão da agenda: feed ICS
  quebrado é um link que para de atualizar, não um fluxo de reserva interrompido.
- Se a escola exigir escrita em calendário, entra um item de infraestrutura: conta de
  serviço, permissão por calendário e falha de API para tratar. É por isso que isso
  fica fora do v1.
- **Gatilho de revisão**: professora precisando de evento no calendário pessoal com
  antecedência própria, ou escola pedindo para bloquear horário no Google e refletir
  no produto.
