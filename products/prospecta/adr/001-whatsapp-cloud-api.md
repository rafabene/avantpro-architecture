# ADR-001: WhatsApp Cloud API oficial

## Status

Proposta

Data: 2026-12-15

## Contexto

O canal é o produto. A escolha de como enviar e receber mensagens define risco de
bloqueio, custo recorrente e o que é possível automatizar.

- **Cloud API oficial (Meta)**: contrato com a Meta, número dedicado, verificação de
  negócio, templates aprovados, cobrança por mensagem/conversa conforme categoria.
- **Bibliotecas não oficiais** (Baileys, whatsapp-web.js): sobem rápido e não cobram
  por mensagem, mas violam os termos de uso, não têm garantia e podem banir o número
  sem aviso — inclusive o número comercial da operação.
- **Híbrido**: começar não oficial e migrar. Reduz o tempo até o primeiro teste e
  transfere o custo para depois, com risco de perder o histórico e o número.

## Alternativas consideradas

| Critério | Oficial | Não oficial |
| --- | --- | --- |
| Risco de ban | Baixo, com opt-in | Alto e sem recurso |
| Custo | Por mensagem/categoria | Nenhum por mensagem |
| Templates e reengajamento | Suportado e necessário | Sem controle real |
| Aprovação para começar | Verificação de negócio e revisão | Imediata |
| Suporte | Existe | Inexistente |

## Decisão

Adotamos a **Cloud API oficial** com número dedicado à operação.

- Toda chamada à Meta sai de um único módulo em `apps/api`, dono do token.
- Webhook público em HTTPS, com verificação por `hub.challenge` e validação de
  assinatura.
- Templates versionados no repositório de código e submetidos para aprovação; o
  status de aprovação é dado de plataforma, não presumido.
  **Nota**: a regra dos templates foi revista pela
  [ADR-025](./025-o-produto-submete-os-templates.md) — o template **nasce do
  playbook**, e o produto o **submete**. O status continua sendo dado de
  plataforma, e não presumido; o que muda é **de onde o conteúdo vem**.
- Desenvolvimento usa o número de teste do app Meta; produção usa número dedicado,
  nunca o pessoal de alguém da equipe.

Não usar bibliotecas não oficiais, nem como atalho de protótipo, porque o histórico
de conversa e o número são ativos que não se recuperam depois de um ban.

## Consequências

- Existe um processo novo, não técnico: verificação de negócio, revisão de nome de
  exibição e aprovação de template. Isso entra no caminho crítico do lançamento.
- Reengajar fora da janela de 24h custa dinheiro, por template e por categoria. O
  custo por conversa precisa ser medido antes do piloto, não depois.
- Mensagem fora da janela sem template é rejeitada pela Meta. O sistema precisa
  decidir isso **antes** de tentar enviar, senão a falha vira log de erro recorrente.
- A tabela de preços da Meta muda. Antes de fechar orçamento, validar a tabela
  vigente na documentação oficial; este ADR não fixa valores de propósito.
- No piloto, as chamadas passam por um agregador que fala a Cloud API por nós
  ([ADR-017](./017-provedor-pilot-status.md)); o adaptador é trocável sem mudar o negócio.
- O número **não é exclusivo da API**: com coexistência ([ADR-016](./016-coexistencia-app-e-api.md)),
  o mesmo número segue no WhatsApp Business app para grupos e chamadas, e as conversas
  1:1 são espelhadas.
- **Gatilho de revisão**: custo por conversa inviabilizar a operação, ou necessidade
  de um canal que a Cloud API não cobre.
