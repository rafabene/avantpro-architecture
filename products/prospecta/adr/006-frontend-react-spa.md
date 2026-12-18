# ADR-006: Frontend React (SPA) com SSE

## Status

Proposta

Data: 2026-12-15

## Contexto

O front do Prospecta é, na prática, duas telas que importam: a **inbox** de conversa
e o **kanban** do funil. O resto (contatos, cadências, configuração de template) é
formulário e tabela.

Formulário e tabela resolvem-se bem com renderização no servidor (Go + templates +
htmx + Tailwind): uma linguagem só, sem build de SPA. A pergunta é se a inbox e o
kanban cabem nesse padrão sem virar um arquivo gigante de JavaScript sem framework.

Requisitos que pesam:

| Requisito | Por que é difícil em HTMX |
| --- | --- |
| Append em tempo real com scroll ancorado | Manter posição e "colar no fim" exige JS manual |
| Kanban com drag & drop entre etapas | Sem lib de sortable, vira código artesanal |
| Envio otimista com retry visual | HTMX faz, mas com ginástica de estado |
| Preview de mídia e lista longa | Virtualização é o ponto fraco real |
| Inbox é a tela principal, não a exceção | O caso difícil é o caminho comum |

## Alternativas consideradas

1. **Go + templ/htmx** — renderização no servidor, uma linguagem só. Rejeitado porque
   as duas telas críticas acabam com JavaScript sem framework, e o "uma linguagem só"
   vira meia verdade.
2. **React + Vite** — ecossistema de chat, drag & drop e cache de servidor maduro.
3. **Vue 3 + Vite** — equivalente em capacidade, menos libs prontas para chat.
4. **Angular** — a experiência prévia da equipe reduz a curva de aprendizado, mas é o
   mais pesado dos quatro para um app interno de duas telas.
5. **Next.js** — SSR não traz ganho atrás de login e adiciona um servidor Node entre o
   navegador e o backend Go.

## Decisão

**React + Vite**, SPA, sem SSR e sem Next.js.

- **Tipagem estrita** no front, com tipos gerados de `packages/contracts` (ADR-004).
- **TanStack Query** como cache de servidor — é a fonte de verdade do estado remoto;
  nenhum store global até existir motivo concreto.
- **dnd-kit** para o kanban; **Tailwind** para estilo.
- **SSE** (`EventSource`) para receber mensagem nova, mudança de estado da conversa e
  mudança de posse. Envio continua `POST`.
- **Playwright** para E2E no navegador.

Detalhes de desenho que não são opcionais:

1. **`Last-Event-ID`**: cada evento SSE tem `id`; ao reconectar, o cliente envia o
   último visto e o servidor reenvia o que faltou. Sem isso, mensagem recebida durante
   queda de conexão desaparece da tela até o refresh.
2. **Proxy do Vite em dev** (`/api` → `localhost:8080`), para não depender de CORS em
   desenvolvimento e não precisar de origem liberada no backend.
3. **Reconexão com backoff** e indicador visível de "tempo real desconectado". Inbox
   silenciosamente desatualizada é pior que inbox desatualizada com aviso.

## Consequências

- Duas toolchains no monorepo (ADR-004) e a necessidade de gerar o client tipado.
- O `apps/web` precisa de rota de proxy em dev e de configuração de base URL em
  produção; nenhum dos dois é complexo, mas ambos precisam existir no v0.1.
- Perde-se a renderização no servidor: primeira carga é mais lenta que HTMX, o que é
  irrelevante para app interno com poucos usuários.
- SSE em vez de WebSocket também é decisão de infraestrutura: um proxy ou load
  balancer com buffer precisa desabilitar buffering nessa rota, senão o evento chega
  em lote.
- **Gatilho de revisão**: se a inbox passar a exigir colaboração em tempo real de
  várias pessoas na mesma tela (cursores, edição simultânea), reavaliar WebSocket.

> **Atualização:** o empacotamento e a origem ficam decididos na
> [ADR-020](./020-front-embutido-no-binario.md) — front embutido no binário Go, com caminho
> relativo em vez de base URL configurável.
