# ADR-016: Coexistência — app no telefone e Cloud API no mesmo número

## Status

Proposta

Data: 2026-12-16

## Contexto

A recepção precisa de coisas que a Cloud API não faz: **grupos**, **chamadas** e uso
natural de foto e áudio no celular. Se o número migrasse para a API pura, o app sairia
de cena e a escola perderia esses recursos — o que inviabiliza o piloto.

A Meta oferece **coexistência** (documentação: *Onboard WhatsApp Business app users*):
o mesmo número roda no WhatsApp Business app e na Cloud API, com conversas 1:1
espelhadas e histórico de até 6 meses sincronizado.

Limites e requisitos confirmados na documentação oficial (consultada em 2026-12):

| Item | Situação |
| --- | --- |
| App exigido | **WhatsApp Business** ≥ 2.24.17 (não o WhatsApp comum) |
| Quem pode habilitar | Tech Provider ou Solution Partner da Meta |
| Onboarding | Embedded Signup v4+, `featureType: whatsapp_business_app_onboarding` |
| Webhooks adicionais | `history`, `smb_app_state_sync`, `smb_message_echoes`, `account_update` |
| Sincronização inicial | contatos + 6 meses de 1:1, em até 24h após o onboarding |
| Grupos | **não suportados nem sincronizados** — seguem só no telefone |
| Chamadas de voz/vídeo | **só no app** |
| Temporárias, ver uma vez, localização ao vivo | desativadas nos chats |
| Listas de transmissão | desativadas |
| Vazão | **20 mensagens/s** |
| Preço | mensagem pelo app **grátis**; pela API, preço da Cloud API |
| Janela de 24h | vale **só** para mensagens da API |

## Alternativas consideradas

1. **Número exclusivo da API.** Inbox com paridade total, mas a escola perde grupos e
   chamadas — e a API não cobre.
2. **Dois números** (app para atendimento, API para campanha). Preserva o app, mas
   quebra a experiência: o lead fala com um número e o humano com outro.
3. **API não oficial** para ter grupos. Viola os termos, sem suporte e com risco de ban.
4. **Coexistência.** Mantém app e API no mesmo número, com limites conhecidos.

## Decisão

Adotamos **coexistência**, habilitada no piloto pelo agregador Pilot Status
([ADR-017](./017-provedor-pilot-status.md)) e, depois, pelo app próprio.

- O Prospecta usa a Cloud API para captação, bot, lembretes e inbox de texto.
- O **app continua sendo** o lugar de grupos, chamadas e mídia pesada no piloto.
- O v0.1 trata **texto**; mídia estruturada entra no v0.5 (até lá, o atendente vê foto e
  áudio no app).

Consequências técnicas obrigatórias:

1. **Consumir `smb_message_echoes`.** Toda mensagem que o atendente envia pelo app tem
   que aparecer na thread e **pausar o bot** — é humano respondendo fora da nossa UI.
2. **Identidade por BSUID quando faltar telefone.** Nos webhooks de coexistência a Meta
   identifica o usuário por `user_id` e **pode omitir o número**; o `Contato` precisa de
   chave alternativa.
3. **Tratar erro `131060`** (unsupported messages): ocorre na primeira mensagem de um
   usuário e em companion não suportado. Descartar em silêncio esconde lead real.
4. **Monitorar `account_update`.** Inatividade do dispositivo principal por ~14 dias
   desconecta a coexistência; sem alerta, o canal cai sem ninguém perceber.
5. **Sincronização em 24h.** Se o onboarding não sincronizar nesse prazo, é preciso
   refazer o fluxo — é etapa de implantação, com dono e checklist
   ([runbook](../runbooks/implantacao-numero.md)).
6. **Tratar `edit` e `revoke`.** Na coexistência a Meta passa a suportar edição (até
   15 min) e exclusão (até 2 dias) de mensagem; sem isso a thread mostra texto que o
   usuário já corrigiu.

## Consequências

- A escola mantém grupos e chamadas onde sempre estiveram, e o produto não promete o que
  a API não faz.
- Ganhamos dois donos da conversa: nossa inbox e o app. A regra de posse passa a valer
  para os dois lados, e o bot tem que aprender a se calar quando o app fala.
- Mensagem pelo app é gratuita; isso muda o custo: atendimento humano pelo celular não
  consome janela nem crédito.
- O número fica preso às regras da coexistência: sem temporárias, sem broadcast, vazão
  limitada. Para o volume de uma escola, 20 msg/s é folgado.
- **Implante com o app aberto e o celular por perto**: a sincronização depende disso.
- **Gatilho de revisão**: Meta passar a suportar grupos na API, encerrar a coexistência,
  ou o vazão de 20 msg/s virar limite real.
