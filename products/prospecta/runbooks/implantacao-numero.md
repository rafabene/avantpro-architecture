# RUNBOOK-001: Implantação do número (coexistência)

Dois caminhos para o mesmo destino: colocar o número da escola rodando **no WhatsApp
Business app e na Cloud API ao mesmo tempo** ([ADR-016](../adr/016-coexistencia-app-e-api.md)).

| Caminho | Quando | Tempo |
| --- | --- | --- |
| **A. Pilot Status** (agregador) | agora, no piloto ([ADR-017](../adr/017-provedor-pilot-status.md)) | dias |
| **B. App próprio** (Tech Provider) | migração, quando valer a pena | 2 a 6 semanas + re-onboarding |

---

## A. Caminho do piloto (Pilot Status)

### A1. Pré-requisitos

- Conta no Pilot Status com **plano pago** — no Free, ao estourar 100 mensagens as
  **mensagens recebidas param de chegar no webhook**.
- Ser **admin do portfólio de negócio** da escola no Meta (a coexistência pede isso).
- WhatsApp **Business** ≥ 2.24.17 no celular da escola, com o app aberto no momento da
  conexão.

### A2. Conectar o número

1. Dashboard → **Numbers** → **Connect Number**.
2. Escolher **Official Meta API (Coexistence)** (nunca a conexão por QR code).
3. **Connect with Facebook** e concluir o fluxo da Meta, concedendo as permissões do
   WhatsApp Business. A Meta configura o webhook sozinha.
4. Conferir o status **Connected** e a etiqueta de provedor **Embedded Signup**.
5. Revincular os devices que a Meta desvinculou no onboarding (exceto Windows e WearOS).

### A3. Webhooks

Criar **dois** webhooks, ambos por número:

| Webhook | Eventos | Para quê |
| --- | --- | --- |
| conversas | `messages`, `smb_message_echoes`, `message.reaction`, `message.edited`, `message.deleted` | inbox, posse humana e alterações |
| monitoramento | `*` | saúde do número, fila, erros |

Guardar o **signing secret** na criação — ele só aparece uma vez. Validar
`x-pilot-status-signature` como HMAC-SHA256 do corpo cru.

### A4. O que configurar no código

1. **Dedupe** por `wamid` **e** por id interno; em número oficial o `Idempotency-Key` do
   webhook não vem no envelope da Meta.
2. **Mídia**: baixar do `mediaLink` e gravar no nosso storage **logo depois do aceite** — o
   download não entra no tempo de resposta do webhook.
3. **Janela de 24h**: consultar `GET /v1/service-window` antes de enviar, com fallback
   pela última mensagem inbound.
4. **Status**: ler `statuses[]` do envelope **e** varrer `GET /v1/messages?status=FAILED`.
5. **Templates**: criar/submeter pelo dashboard ou `/v1/templates`; manter o catálogo
   nosso. Nunca `aiRewriteEnabled`.
6. **Agendamento**: o nosso. Ignorar `deliverAt`/`deliverUntil`.
7. **`markRead: false`** nas mensagens do bot, para o atendente ver a conversa como nova.

### A5. Checklist de aceite (piloto)

- [ ] número **Connected** com etiqueta Embedded Signup
- [ ] mensagem enviada pelo app aparece na inbox como saída humana
- [ ] bot silencia depois do echo do app
- [ ] mídia recebida copiada para o nosso storage
- [ ] `service-window` consultado antes de cada envio
- [ ] template de teste aprovado e enviado
- [ ] assinatura do webhook rejeitando payload adulterado
- [ ] alerta de desconexao testado: `account_update` com `disconnection_info.reason` e
      `initiated_by`
- [ ] `circuitOpen` acompanhado **fora** do webhook: o provedor **segura** a entrega nesse
      estado, entao ele e lido, e nao entregue ([#52](https://github.com/rafabene/avantpro-prospecta/issues/52))

---

## B. Caminho direto (quando migrar)

### B1. Pré-requisitos da Meta

| Item | Detalhe |
| --- | --- |
| App Meta | caso de uso WhatsApp + portfólio de negócio conectado |
| Verificação de negócio | documentos da escola (CNPJ, endereço, site, e-mail no domínio) |
| App Review | ícone, política de privacidade, categoria, **2 vídeos** (enviar e criar template) |
| Permissões | `whatsapp_business_messaging` e `whatsapp_business_management` em **acesso avançado** |
| Cartão | no WhatsApp Business Platform da escola |

### B2. Onboarding (janela crítica de 24h)

1. Embedded Signup **v4+** com `featureType: "whatsapp_business_app_onboarding"` e
   session logging.
2. A escola confirma o código recebido e **aceita compartilhar o histórico**.
3. Concluir sem registrar o número de novo.
4. Sincronizar em até **24h**: `smb_app_data` com `smb_app_state_sync` e depois `history`.
   Passou o prazo → offboard e repetir.
5. App aberto e celular por perto durante a sincronização.
6. Conferir `is_on_biz_app = true` e `platform_type = CLOUD_API`:

```bash
curl 'https://graph.facebook.com/<VERSAO>/<PHONE_NUMBER_ID>?fields=is_on_biz_app,platform_type' \
  -H "Authorization: Bearer <TOKEN>"
```

### B3. Webhooks da Meta

Assinar `messages`, `smb_message_echoes`, `history`, `smb_app_state_sync` e
`account_update`.

### B4. Eventos de conexão

| Motivo | Ação |
| --- | --- |
| `PRIMARY_INACTIVITY` (~14 dias) | orientar a escola a abrir o app; reconectar |
| `COMPANION_INACTIVITY` (~30 dias) | revincular o device |
| `CHANGE_NUMBER` | novo onboarding |
| `BUSINESS_DOWNGRADE` | número foi para o WhatsApp comum; refazer onboarding |
| `ACCOUNT_DISCONNECTED` | verificar enforcement; se conta apagada, onboarding novo |

Desconexão **não** se resolve por API de deregister: quem desconecta é a escola, em
**Configurações → Conta → Business Platform → Desconectar**.

---

## Limites que a escola precisa saber

- Grupos **não** são sincronizados e não podem ser operados pela API — ficam no app.
- Chamadas de voz e vídeo continuam só no app.
- Temporárias, "ver uma vez" e localização ao vivo ficam desativadas nos chats 1:1.
- Listas de transmissão são desativadas.
- Mensagem pelo app é gratuita; pela API, cobrada por categoria.
- A janela de 24h vale só para a API — resposta pelo app não abre nem estende janela.
- Insights de template **não existem** em coexistência: as métricas saem do nosso banco.
