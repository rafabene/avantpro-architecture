# RUNBOOK-001: Implantação do número (coexistência app + API)

Procedimento para colocar o número da escola rodando **no WhatsApp Business app e na
Cloud API ao mesmo tempo** ([ADR-016](../adr/016-coexistencia-app-e-api.md)).

Tempo realista: **2 a 6 semanas** — a verificação de negócio e o App Review da Meta são o
caminho crítico, não o código.

## 1. Pré-requisitos da Meta

| Item | Detalhe |
| --- | --- |
| App Meta | caso de uso WhatsApp + portfólio de negócio conectado |
| **Verificação de negócio** | CNPJ, endereço, telefone, e-mail, site; documentos se não localizarem |
| **App Review** | ícone, política de privacidade publicada, categoria; **2 vídeos** (enviar mensagem e criar template) |
| Permissões | `whatsapp_business_messaging` e `whatsapp_business_management` em **acesso avançado** |
| Cartão | cadastrado no WhatsApp Business Platform da escola (mensagens da API são cobradas) |
| App da escola | WhatsApp **Business** ≥ 2.24.17 (o comum não serve) |

Sem Tech Provider ou Solution Partner, a coexistência **não** pode ser habilitada.

## 2. Onboarding (janela crítica de 24h)

1. Embedded Signup **v4+** com `featureType: "whatsapp_business_app_onboarding"` e
   **session logging** habilitado.
2. A escola informa o número que já usa no app e confirma o código recebido.
3. A escola **aceita compartilhar o histórico** (se recusar, chega `history` com erro
   `2593109` — estado válido, mas sem histórico).
4. Concluir o onboarding **sem registrar o número de novo**: ele já está registrado.
5. **Sincronizar em até 24 horas**: `smb_app_data` com `smb_app_state_sync` e depois com
   `history`. Passou o prazo → offboard e repetir o fluxo.
6. Manter o **app aberto e o celular por perto** durante a sincronização; avisar a escola
   de que pode levar minutos.
7. Conferir o resultado: `is_on_biz_app = true` e `platform_type = CLOUD_API`.

```bash
curl 'https://graph.facebook.com/<VERSAO>/<PHONE_NUMBER_ID>?fields=is_on_biz_app,platform_type' \
  -H "Authorization: Bearer <TOKEN>"
```

Depois do onboarding, os **devices vinculados são desvinculados**; a escola precisa
revincular (exceto WhatsApp para Windows e WearOS).

## 3. Webhooks a assinar

| Campo | Para quê |
| --- | --- |
| `messages` | mensagens recebidas e status de entrega |
| `smb_message_echoes` | mensagens que a escola envia **pelo app** — posse humana |
| `history` | histórico de 6 meses, em fases e chunks |
| `smb_app_state_sync` | contatos do app |
| `account_update` | conexão caiu, offboard, reconexão |

## 4. O que tratar no código

1. **Echo do app** → gravar como saída, autor humano, **pausar bot e cancelar cadência**.
2. **Histórico** → processar assíncrono, idempotente por `wamid`, ordenar por
   `phase`/`chunk_order`, guardar `progress` até 100. Mídia só dos últimos 14 dias.
3. **Contatos** → semear `Contato`; telefone pode faltar, então gravar **BSUID**.
4. **`account_update`** → alertar por motivo (tabela abaixo) e abrir incidente.
5. **`131060`** → registrar como aviso e aguardar reenvio; **não** marcar conversa como
   falha.
6. **`edit` e `revoke`** → atualizar ou marcar a mensagem; sem isso a thread mostra texto
   que o usuário já corrigiu.

## 5. Eventos de conexão e o que fazer

| Motivo | Ação |
| --- | --- |
| `PRIMARY_INACTIVITY` (~14 dias) | orientar a escola a abrir o app; reconectar pelo Embedded Signup |
| `COMPANION_INACTIVITY` (~30 dias) | revincular o device |
| `CHANGE_NUMBER` | novo onboarding com o número novo |
| `BUSINESS_DOWNGRADE` | número foi para o WhatsApp comum; refazer onboarding |
| `ACCOUNT_DISCONNECTED` | verificar enforcement; se conta apagada, onboarding novo |

Desconexão **não** se resolve pela API de deregister: quem desconecta é a escola, em
**Configurações → Conta → Business Platform → Desconectar**.

## 6. Checklist de aceite

- [ ] `is_on_biz_app = true` e `platform_type = CLOUD_API`
- [ ] histórico sincronizado até `progress = 100` (ou erro `2593109` aceito)
- [ ] contatos importados com telefone ou BSUID
- [ ] mensagem enviada pelo app aparece na inbox como saída humana
- [ ] bot silencia após echo do app
- [ ] alerta de `account_update` testado com evento simulado
- [ ] throughput validado (limite: 20 msg/s)
- [ ] grupos confirmados como **fora** da API (ficam no app)
- [ ] template de teste aprovado e enviado

## 7. Limites que a escola precisa saber

- Grupos **não** são sincronizados e não podem ser operados pela API.
- Chamadas de voz e vídeo continuam só no app.
- Mensagens temporárias, "ver uma vez" e localização ao vivo ficam desativadas nos chats 1:1.
- Listas de transmissão são desativadas.
- Mensagem pelo app é gratuita; pela API, cobrada por categoria.
- A janela de 24h vale só para a API — resposta pelo app não abre nem estende janela.
