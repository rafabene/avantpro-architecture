# ADR-024: Playbook de versão única, editado no lugar

## Status

Proposta

Data: 2026-12-29

Substitui a [ADR-008](./008-playbook-configuravel.md).

## Contexto

A [ADR-008](./008-playbook-configuravel.md) decidiu que o playbook é **dado**, e a sua
regra 2 pediu **publicação versionada**: editar cria rascunho, publicar incrementa
`version`, e a conversa termina na versão com que começou. A intenção era proteger a
conversa em andamento de uma edição que trocasse o roteiro no meio dela.

De lá para cá o produto ficou definido, e ficou **menor** do que a regra supunha: **uma
escola**, um playbook, editado pela própria escola e por poucas pessoas. A versionagem
cobrou o preço sem entregar o benefício: um rascunho, um número de versão, um vínculo em
**toda** conversa, um passo "publicar" na tela e um histórico que ninguém lê — máquina
inteira para proteger de um risco que quem edita controla (é a escola que edita, e ela
edita quando e como quer).

## Alternativas consideradas

1. **Manter a publicação versionada** (a de hoje) — o playbook acumula versões e cada
   conversa fica presa à sua. Ganha a garantia de que editar não toca a conversa em
   andamento. Custa o rascunho, o número, o vínculo por conversa, o passo de publicar, o
   histórico e a decisão de quando uma versão antiga pode sair.
2. **Versão única, com rascunho e publicar** — um playbook só, editado num rascunho que o
   publicar substitui. Guarda o "não muda no meio da edição" sem histórico nem vínculo.
   Ainda exige o conceito de rascunho, o passo de publicar e uma regra para a edição que
   ninguém publicou.
3. **Versão única, edição direta** — um playbook só, e **salvar vale na hora**. O ato
   auditado é a própria edição. Custa expor uma edição malfeita — que a auditoria mostra,
   e que a escola corrige pela mesma tela em que errou.

As opções 1 e 2 pagam, em esquema e em tela, por uma proteção que o tamanho do produto não
exige; a 3 aceita o risco pelo que ele é — um erro visível e reversível — em vez de
construir máquina contra ele.

## Decisão

**O playbook é um só, editado no lugar: uma linha, sem versão, sem rascunho e sem
publicar.** Salvar vale na hora, e a conversa — em andamento ou não — lê o playbook como
ele está.

Regras:

1. **Playbook como dado.** O roteiro é configuração em banco, editado pela escola sem
   deploy — a decisão de fundo da [ADR-008](./008-playbook-configuravel.md) continua. Ele
   reúne o que a escola decide sobre o próprio atendimento: palavras-chave de entrada,
   perguntas de qualificação em ordem, textos com categoria, **os textos da escola** (o dado
   que cada marcador resolve), turmas com capacidade, horário de atendimento, faixa
   da avaliação de adaptação, prazo de retorno, números de teste e as coordenadas com o link
   do mapa. O roteiro guarda o **marcador**; o valor dele é dado da escola.
2. **Um playbook, uma linha.** Não há histórico de versões nem rascunho. A edição é o que a
   escola vê, e é o que a conversa usa no momento seguinte.
3. **Cada edição é um ato auditado** ([ADR-018](./018-autenticacao-e-papeis.md)): quem
   mudou, quando e o antes → depois. É o que a versão daria, sem o custo da versão.
4. **Fluxo linear no v1.** A sequência é fixa; o banco guarda ordem, textos, **opções** e
   valores — não o grafo. Ramificação condicional é v2.
5. **A pergunta declara o que espera.** Cada pergunta diz se é **aberta** (texto livre) ou
   **fechada**, e uma pergunta fechada diz **de onde vêm as alternativas**: de uma **lista
   fixa**, que a escola edita, ou de um **derivado** do próprio sistema — as turmas com
   vaga, os motivos de objeção. A alternativa tem **id e rótulo**, porque é o id que
   continua o fluxo. O que é derivado não se copia: quem manda na vaga é a turma.
6. **Invariantes no servidor, não no formulário**: palavras-chave sem ambiguidade, oferta
   apenas de turma com vaga. Violação é recusa, nunca estado inconsistente salvo.
7. **Categoria de template explícita** em cada mensagem — `service`, `utility` ou
   `marketing` —, porque define custo e risco no provedor
   ([ADR-001](./001-whatsapp-cloud-api.md)).
8. **Cada mensagem declara apenas o que é estável**: o texto agendado **não afirma fato
   volátil** (vaga, preço, lotação) — pergunta. E **marcador vazio não envia**: se o dado
   não resolve, a mensagem é cancelada, não sai com lacuna. O vazio que cancela é o **valor
   não escrito** do texto da escola; o **marcador** é vocabulário do produto — a escola
   escreve o valor, não acrescenta marcador.

## Consequências

- **O esquema perde a versão, o rascunho e o vínculo da conversa.** Deixa de existir o
  número de versão, o estado rascunho/publicado e a referência da conversa ao playbook: a
  leitura é a do playbook único.
- **Editar afeta a conversa em andamento** — o risco que a ADR-008 quis evitar, agora
  aceito de propósito. O que o torna pequeno: quem edita é a escola, na hora que escolhe, e
  a **auditoria** mostra o que mudou e quando; a correção é a mesma tela.
- **A tela do playbook perde o "publicar versão"** e o passo de rascunho: editar é o ato, e
  ele vale.
- **A [ADR-008](./008-playbook-configuravel.md) fica substituída por esta** e recebe o
  status; o que ela decidiu de durável — regras 1, 3, 4 e 5 — passa a viver aqui. A
  [ADR-023](./023-sla-como-dado-do-playbook.md), que citava a "publicação versionada",
  recebe uma nota apontando para esta decisão.
- **Custo assumido**: uma migração que colapsa o playbook em uma linha e remove o vínculo da
  conversa, e a perda do histórico de versões — se ele um dia for pedido, volta como
  funcionalidade, não como regra de fundo.
- **Nota (2027-01-01)**: os **planos do fechamento** saíram do produto — a escola não guarda
  catálogo de planos, e o card de planos saiu do roteiro. A regra 1 não cita mais planos; a
  decisão de fundo (o playbook como dado) continua.
- **Gatilho de revisão**: um **segundo cliente** com playbook próprio e isolamento (o
  multi-tenant da ADR-008 volta), ou a necessidade real de **editar sem ir ao ar** —
  preparar uma mudança grande, ou testá-la —, ou a de manter duas versões em uso ao mesmo
  tempo. Qualquer um deles reabre esta decisão.
