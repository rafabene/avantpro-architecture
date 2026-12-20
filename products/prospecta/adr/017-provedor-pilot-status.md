# ADR-017: Provedor de WhatsApp — Pilot Status no piloto, API própria depois

## Status

Proposta

Data: 2026-12-16

## Contexto

A coexistência ([ADR-016](./016-coexistencia-app-e-api.md)) exige Tech Provider ou
Solution Partner — status que leva de 2 a 6 semanas entre verificação de negócio e App
Review. A escola é da própria AvantPro, então a verificação não é obstáculo de terceiro:
dá para fazê-la quando fizer sentido.

O que ainda pesa é o tempo até o piloto. O Pilot Status já é parceiro, suporta
coexistência e oferece API, webhooks assinados, catálogo de templates e logs de entrega.
A documentação deles foi auditada (2026-12): idempotência, `service-window`, BSUID,
mídia re-hospedada e catálogo de erros por código.

O risco a controlar não é "usar terceiro": é **ficar preso a ele**.

## Alternativas consideradas

1. **Tech Provider próprio desde já** — controle total, 2 a 6 semanas antes da primeira
  mensagem.
2. **Agregador no piloto, API própria depois** — começa em dias, exige disciplina de
  portabilidade.
3. **API não oficial (QR)** — grupos e mídia como aplicativo, mas viola os termos da Meta.
  Rejeitada.

## Decisão

**Pilot Status no piloto**, com as regras abaixo. A via não oficial **não** é usada.

### Portabilidade desde o primeiro commit

```text
apps/api/internal/whatsapp/
├── port.go      # interface: Enviar, EnviarTemplate, BaixarMidia, JanelaAberta,
│                #            Templates, Capabilities
├── pilot/       # implementação atual (HTTP + webhook do agregador)
└── meta/        # implementação direta (Graph API), quando migrar
```

O resto do sistema importa **apenas `port.go`**. Nenhum pacote de negócio conhece o
provedor.

A neutralidade é para a **rota oficial**: `pilot` e `meta` entregam o mesmo envelope da Meta,
e é isso que torna a migração barata. A via não oficial (alternativa 3) segue rejeitada — ela
não tem webhook assinado, template aprovado nem `service-window`, e preparar a porta para ela
seria carregar no domínio o que a plataforma garante hoje.

### Regras de uso que preservam a saída

1. **Identidade em três campos**: `internal_id` (id do 202), `wamid` (id da Meta) e
   `bsuid`. Dedupe por `wamid` **e** por `internal_id` — em número oficial o
   `Idempotency-Key` do webhook **não** vem no envelope da Meta.
2. **Mídia é nossa**: baixar o arquivo do `mediaLink` e gravar no nosso storage **logo depois do
   aceite**, e não durante ele. O link deles é conveniência, não arquivo — e foto de criança não
   pode depender de URL pública de terceiro. O que a ingestão grava ao aceitar é o ponteiro e a
   conferência (`sha256`); os bytes são trabalho seguinte, porque o aceite tem prazo do provedor
   e não pode esperar download.
3. **Templates**: nosso catálogo é a fonte da verdade; o `templateId` é ponteiro.
   Proibido `marketingOptions.aiRewriteEnabled` — copy é aprovada, não reescrita.
   Mudança de copy = template novo (nome fica reservado ~30 dias após excluir).
4. **Agendamento é nosso**: ignorar `deliverAt`/`deliverUntil`. A cadência precisa da
   revalidação no envio ([ADR-003](./003-scheduler-duravel-de-follow-up.md)).
5. **Janela de 24h**: consultar `GET /v1/service-window` antes de enviar, com fallback
   local pela última mensagem inbound.
6. **Status em número oficial**: ler `statuses[]` do envelope da Meta **e** varrer
   `GET /v1/messages?status=FAILED` — há falha que não chega em webhook
   (`MESSAGE_RECOVERY_FAILED`).
7. **Webhook**: validar `x-pilot-status-signature` (HMAC do corpo cru), deduplicar e
   monitorar `circuitOpen` — eles pausam a entrega se nosso endpoint falhar e guardam
   eventos por no máximo 48h.
8. **Nada de recurso exclusivo do agregador** no core: grupos, canais e stories ficam no
   app. Se um dia forem usados, entram como dependência declarada.
9. **Capacidade é declarada, não presumida**: a porta responde o que o provedor faz
   (`Capabilities`), e o domínio **pergunta**. Sem isso, um provedor sem template aprovado ou
   sem janela obrigaria a mudar regra de negócio para trocar de canal — que é exatamente o
   que a porta existe para impedir.

## Migração para a API própria

Pré-requisito: Tech Provider aprovado (rota da ADR-016, agora viável porque a escola é
própria).

| Etapa | Trabalho |
| --- | --- |
| 1 | Implementar `meta/` contra a Graph API, reaproveitando o parser do envelope nativo que já é usado hoje |
| 2 | Rodar em paralelo com número de teste; comparar eventos e status |
| 3 | Re-onboarding do número (Embedded Signup da coexistência), com app aberto e sync de até 24h |
| 4 | Virar a configuração do provedor; manter o adaptador antigo por um ciclo |
| 5 | Validar echo do app, templates e mídia |

O prazo de re-onboarding é a única parte que exige janela planejada — o código migra sem
reescrita de negócio.

## Consequências

- Piloto em dias, sem App Review e sem Tech Provider.
- Custo fixo baixo (plano pago + mensagens da Meta), com dependência de terceiro no
  caminho crítico.
- **Insights de template não existem em coexistência** — métricas de template saem do
  nosso banco.
- O provedor processa dados da escola: precisa de contrato de operador e retenção
  definida, mesmo sendo negócio da casa.
- **Gatilho de revisão**: custo por mensagem acima do aceitável, mudança de preço do
  plano, necessidade de controle de payload, ou segunda escola (aí Tech Provider deixa de
  ser opcional).
