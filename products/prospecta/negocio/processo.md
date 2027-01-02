# Prospecta — Processo de atendimento

Desenho do fluxo que o produto executa, do primeiro contato até a matrícula. É a
fonte da verdade do **comportamento**; as decisões de arquitetura ficam nas ADRs.

## Atores

| Ator | Responsabilidade |
| --- | --- |
| **Bot** | captação, qualificação, oferta de horário, confirmação, lembretes, follow-up |
| **Atendente** | exceções, negociação de horário, registro da aula, fechamento |
| **Professora** | dá a aula experimental, avalia adaptação (3–5 anos) e fala com a família na hora |
| **Escola** | abre e fecha vaga por turma |
| **Responsável** | quem conversa e paga; pode ser o **próprio aluno** (o adolescente que fala por si, ou o adulto). Quando é criança, o aluno é outra pessoa |

## Entrada: quem está falando

Antes de qualquer resposta, o sistema resolve o papel do contato
([ADR-010](../adr/010-roteamento-por-papel.md)). Isso vem antes do playbook:

| Papel | Reconhecido por | Destino |
| --- | --- | --- |
| **aluno** | contato com lead em estágio `matriculado` | atendente, direto na fila; bot só envia o aviso de horário, se for fora do expediente |
| **lead** | conversa ou lead ativo não matriculado | continua o playbook de onde parou |
| **desconhecido** | sem registro | captação normal |

Duas exceções que acontecem **antes** do roteamento:

- **Palavra de descadastro** é processada para qualquer papel, inclusive aluno.
- **Já fez aula experimental**: não ganha segunda aula gratuita. Vai para atendente
  com o histórico, mesmo sendo número desconhecido.

## Fluxo

```mermaid
flowchart TD
  A0["Mensagem recebida"] --> R{"Quem está falando?"}
  R -- "aluno" --> H0["ATENDENTE · atendimento de aluno<br/>bot não responde"]
  R -- "lead ou desconhecido" --> A["Captação · palavra BALLET<br/>ou anúncio click-to-WhatsApp"]
  A --> B["BOT · boas-vindas"]
  B --> C["BOT · uma pergunta por vez<br/>idade → nome → modalidade → experiência"]
  C --> D0{"Já fez aula<br/>experimental?"}
  D0 -- sim --> H1["ATENDENTE · retomada<br/>sem nova aula gratuita"]
  D0 -- não --> D{"Idade e turma<br/>compatíveis?"}
  D -- "menos de 3 anos" --> E3["BOT · aula-presente<br/>coleta data de nascimento"]
  E3 --> E4[("Job de aniversário<br/>até 12 meses")]
  D -- "sem turma na faixa" --> E["BOT · lista de interesse<br/>motivo: faixa inexistente"]
  E --> E2[("Interesse registrado<br/>aviso é manual no v1")]
  D -- "turmas lotadas" --> E5["BOT · lista de interesse<br/>motivo: sem vaga"]
  E5 --> E2
  D -- "com vaga" --> F["BOT · oferta horários com vaga<br/>um ou dois, nunca inventa"]
  F --> G{"Escolheu?"}
  G -- nenhum serve --> H["ATENDENTE · negocia"]
  H --> H2{"Resolveu?"}
  H2 -- sim --> I
  H2 -- não --> X["PERDIDO · horário"]
  G -- sim --> I["AGENDAMENTO<br/>vaga reservada"]
  I --> I2["BOT · localização com pin<br/>logo após a confirmação"]
  I2 --> J["BOT · lembrete D-1 às 18h"]
  J --> K["BOT · lembrete D-0<br/>2h antes da aula, piso às 8h"]
  K --> L{"Compareceu?"}
  L -- faltou --> M["BOT · reoferta em 48h"]
  M -- "1 reoferta" --> J
  M -- "já reofertou" --> Y["PERDIDO · no-show"]
  L -- sim --> N["ATENDENTE · registro da aula"]
  N --> N0{"Idade 3–5 anos?"}
  N0 -- sim --> N1{"Avaliação de adaptação"}
  N1 -- aprovada --> O["ATENDENTE · conduz o fechamento<br/>professora fala na hora"]
  N1 -- "não aprovada" --> N3["ATENDENTE · comunica a família"]
  N3 --> N4[("Lista de interesse<br/>motivo: não apta · retorno em 6 meses")]
  N0 -- não --> N2b["BOT · pós-aula da turma da idade"]
  N2b --> O
  O --> P{"Matriculou?"}
  P -- sim --> Q["MATRICULADO<br/>fim do processo"]
  P -- não --> R2["BOT · pergunta a objeção<br/>valor · horário · distância · timidez"]
  R2 --> R2b["BOT · responde a objeção<br/>no mesmo minuto"]
  R2b --> R["BOT · retomada em 20h<br/>só com janela aberta · grátis"]
  R --> R4["BOT · valor em 4d<br/>diferencial · template pago"]
  R4 --> T["BOT · último convite em 7d<br/>template pago"]
  T --> Z["PERDIDO · motivo registrado"]
```

## Estados do lead

| Estado | Entra quando | Sai quando |
| --- | --- | --- |
| `novo` | primeira mensagem de quem ainda não respondeu nada | respondeu a qualificação, ou abandonou (`perdido`) |
| `qualificado` | respondeu idade, nome, modalidade e experiência | agendou, ou foi para atendente |
| `aula_agendada` | vaga reservada | compareceu, faltou, cancelou |
| `compareceu` | atendente marca presença | registro da aula concluído |
| `em_fechamento` | registro da aula concluído | matrícula ou início do follow-up |
| `matriculado` | atendente marca matrícula | — |
| `aguardando_retorno` | avaliação de adaptação não aprovada | retorno trabalhado: matrícula, nova avaliação ou `perdido` |
| `perdido` | horário, no-show, fim do fluxo sem matrícula ou qualificação não concluída | nova conversa do mesmo contato |

### Transições permitidas

O que não está na tabela é recusado, e toda mudança grava autor e horário.

| De | Para |
| --- | --- |
| `novo` | `qualificado`, `perdido` |
| `qualificado` | `aula_agendada`, `perdido` |
| `aula_agendada` | `compareceu`, `perdido`, e `qualificado` quando a aula é cancelada ou na primeira falta |
| `compareceu` | `em_fechamento`, ou `aguardando_retorno` quando a avaliação não aprova |
| `em_fechamento` | `matriculado`, `perdido` |
| `aguardando_retorno` | `aula_agendada` (nova avaliação), `matriculado`, `perdido` |
| `perdido` | `novo`, quando o contato volta a escrever |
| `matriculado` | nenhuma: é terminal |

`matriculado` só por ação humana ([ADR-010](../adr/010-roteamento-por-papel.md)).

`aluno` não é estado de lead: é papel do contato, resolvido antes do fluxo
([ADR-010](../adr/010-roteamento-por-papel.md)). `lista_interesse` também não: a espera de vaga
é a entidade `interesse` — motivo, faixa etária e `retorno_em`
([ADR-012](../adr/012-lista-de-interesse.md)).

## Tempos

| Evento | Quando | Observação |
| --- | --- | --- |
| Humano assume a conversa | até o SLA em horário comercial ([ADR-023](../adr/023-sla-como-dado-do-playbook.md)) | fora dele, promete o próximo dia útil |
| Aviso fora do horário | anexado à primeira resposta fora do expediente | uma vez por conversa; não substitui a qualificação |
| Relógio do SLA | pausado fora do horário comercial | conversa de madrugada começa a contar na abertura |
| Agradecimento pós-aula | 2h após a aula, só com janela aberta | sem template; fechada, não envia nem abre pendência |
| Lembrete D-1 | véspera às 18h, no fuso da escola | template `utility` |
| Lembrete D-0 | 2h antes da aula, com piso às 8h | template `utility` |
| Reoferta após falta | 48h depois, **uma única vez** | segunda falta vai para `perdido` |
| Retomada de abandono | 22h após a última mensagem, uma vez | dentro da janela, sem template |
| Aniversário | mês do aniversário de criança abaixo de 3 anos | template `marketing`, job de até 12 meses |
| Retorno de não apta | na data de `retorno_em` (6 meses por padrão) | job **interno**: abre pendência, não envia mensagem à família |
| Follow-up 20h | 20h após a **última mensagem do lead** | só com janela aberta; fechada, não envia nem abre pendência |
| Follow-up 4d | `t0 + 4d` | marketing: diferencial da escola |
| Follow-up 7d | maior entre `t0 + 7d` e 3 dias após a última interação | marketing: último convite |
| Fim do fluxo | com cadência, depois do último convite; sem cadência, 7 dias após a aula | `perdido`, sem automação de reativação |

## Mensagens e categoria

| Momento | Conteúdo | Categoria |
| --- | --- | --- |
| Boas-vindas | confirma interesse, explica as perguntas | serviço |
| Qualificação | uma pergunta por mensagem: idade, nome do aluno, modalidade, experiência | serviço |
| Oferta | um ou dois horários com vaga, botões/lista | serviço |
| Sem vaga ou sem turma | lista de interesse com motivo | serviço |
| Confirmação | turma, data, o que levar; **localização com pin logo em seguida** | serviço |
| Confirmação fora da janela | versão template com botão "Ver no mapa" | **utility** |
| Reagendamento fora da janela | versão template do convite de remarcação | **utility** |
| Lembrete D-1 e D-0 | endereço, o que levar, duração | **utility** |
| Pós-aula | só acima da faixa: agradecimento, sem conteúdo comercial | serviço |
| Fechamento | sem mensagem de bot; card enviado pelo atendente quando a família pede | uso humano |
| Follow-up | 20h (retomada), 4d (diferencial) e 7d (último convite) | serviço / **marketing** |
| Aniversário | aula-presente para quem tinha menos de 3 anos | **marketing** |

Os textos completos estão em [roteiros.md](./roteiros.md); as políticas, em
[regras.md](./regras.md).

## Métricas

| Métrica | Fórmula | De onde sai |
| --- | --- | --- |
| Conversas geradas | contatos novos por origem, por período | `Contato.source` e `Lead.campaign_id` |
| Taxa de qualificação | qualificados ÷ conversas de **lead** (exclui aluno) | `Lead.stage` |
| Aulas agendadas | agendamentos criados | `Appointment` |
| Taxa de comparecimento | compareceu ÷ agendados | `Appointment.state` |
| **No-show** | faltou ÷ agendados | `Appointment.state` |
| Matrículas | matrículas no período | `Lead.stage = matriculado` |
| Conversão final | matrículas ÷ conversas de lead | derivada |
| Objeção dominante | perdas por objeção ÷ perdas (mais recente; histórico corta pela primeira) | `Lead.objection` + auditoria |
| **Demanda sem vaga** | interesses com motivo `sem_vaga` ÷ qualificados, por faixa e modalidade | `Interesse.motivo` |
| **Aprovação na avaliação** | aprovadas ÷ avaliações realizadas, por faixa | registro de avaliação |
| **Aguardando retorno** | interesses ativos com motivo `nao_apta`, por faixa | `Interesse.motivo` |
| **Fora do roteiro** | escalonamentos ÷ conversas de lead | motivo do escalonamento (ADR-011) |
| **Tentativas de instrução** | eventos `instrucao_ao_bot` ÷ conversas de lead | registro de tentativas (ADR-015) |
| Tempo de espera | mediana entre fila e posse | timestamps da conversa |
| **Toques humanos por matrícula** | ações humanas ÷ matrículas no período | eventos de ação (assumir, registrar aula, fechar) |
| **Minutos humanos por matrícula** | tempo em ação humana ÷ matrículas | idem, com duração |

Três leituras que essas métricas permitem:

- **`no-show`** mede o lembrete: sem ele separado de matrícula, o passo de comparecimento
  não tem como ser avaliado.
- **Criança não apta não entra no denominador de conversão** enquanto aguarda retorno: ela
  não perdeu a venda, só não pode comprar agora. Contá-la como perda distorce a decisão
  de marketing.
- **Toques e minutos humanos** medem a única coisa escassa: tempo de gente. Toque mede
  fragmentação; minuto mede custo. Um lead pode ter três toques de 30 segundos ou um de
  40 minutos, e as duas coisas doem de formas diferentes.

## Cadência de follow-up

Começa quando o atendente encerra o fechamento **sem matrícula**, depois de o aluno ter
comparecido. `t0` é esse momento.

| Momento | Mensagem | Categoria |
| --- | --- | --- |
| `t0` | pergunta a objeção (botões) | serviço |
| `t0`, no mesmo minuto | resposta à objeção declarada | serviço |
| 20h após a última mensagem do lead | follow-up de retomada | serviço, só com janela aberta |
| `t0 + 4d` | diferencial da escola | marketing |
| `t0 + 7d` | último convite, porta aberta | marketing |
| depois | `perdido` com motivo | — |

**Não existe contato no 3º dia.** A objeção é respondida quando aparece; repetir o
mesmo texto depois é proibido, e sem objeção não há o que dizer.

Regras:

1. **Um script por objeção, uma vez por conversa.** Se ela mudar de objeção, sai o
   script da nova; o anterior não se repete.
2. **Se ela insistir na mesma objeção ou pedir desconto, escala** — o bot não negocia.
3. Escalar cancela a cadência: humano com posse e bot mandando despedida seriam duas
   vozes.
4. O campo `objection` guarda a **mais recente**; o histórico fica em auditoria, para a
   métrica não se perder quando ela muda de ideia.
5. **Resposta do lead cancela só etapa reativa.** A retomada de 20h e o reenvio de objeção
   caem; o **toque de valor (4d)** e o **convite final (7d)** permanecem, com o 7º dia
   reancorado no maior entre `t0 + 7d` e 3 dias após a última interação. Matrícula, opt-out
   ou pedido de humano cancelam a cadência inteira.
6. O envio de 20h conta da **última mensagem do lead**, não do `t0`: é a janela que
   manda. Sem janela aberta, a retomada não sai e o 7º dia cobre.
7. **A categoria é do envio, não do texto**: dentro da janela é serviço; fora dela,
   marketing com template aprovado.

## O que a automação espera do humano

A automação não substitui quatro registros; ela **depende** deles. Se um faltar, a
corrente para em silêncio:

| Human registra | Dispara |
| --- | --- |
| `compareceu` | acima da faixa: pós-aula com a turma da idade; 3–5 anos: abre o fechamento |
| `faltou` | reoferta em 48h, uma única vez |
| avaliação de adaptação aprovada | nada automático: professora fala na hora |
| avaliação não aprovada | job de retorno interno e **nenhuma** mensagem à família |
| encerramento sem matrícula | início da cadência de follow-up |
| matrícula | cancelamento de toda a cadência e do aniversário |

Por isso a interface tem **Agenda do dia** (marcar presença por aula) e **Pendências**
(o que está esperando alguém) — sem isso, a automação fica esperando um dado que
ninguém digitou.

## Desvios e abandono

Nem toda mensagem avança o fluxo ([ADR-011](../adr/011-desvio-do-roteiro.md)):

| Situação | Bot faz |
| --- | --- |
| Pergunta no FAQ (preço, endereço, duração, vestimenta, estacionamento, pagamento) | responde o texto fixo e retoma a pergunta |
| Pergunta fora do FAQ | reconhece e reencaminha **uma vez** |
| Segunda mensagem fora do roteiro | escala para humano, preservando o que já foi qualificado |
| Pedido de humano, assunto sensível, mídia ou menção a pagamento | escala imediato, sem reencaminhar |
| Áudio, foto ou documento | o bot **não interpreta**: o atendente vê e ouve no WhatsApp Business app (coexistência) e responde por lá; a inbox exibe mídia a partir do v0.5 |
| "Vou pensar" | não é fim: dispara a pergunta de objeção na hora |
| Lead para de responder | uma retomada às 22h; sem resposta, `perdido` por `nao_concluiu_qualificacao` |
| Conversa que não avança | 2 objeções ou 3 respostas sem progresso → escala com motivo `conversa_longa` |
| "Ok" / "obrigada" | `fechamento_gentil` uma vez; depois silêncio |
| "Vou pensar" | não é fim: dispara a pergunta de objeção na hora |

Escalonamento registra motivo (`pedido_humano`, `fora_do_faq`, `midia`, `sensivel`,
`desvio_repetido`, `conversa_longa`). A soma disso é a taxa de fora do roteiro, que mede a qualidade do
playbook — não a dificuldade do lead.

## Regras do processo

1. **Oferecer vaga é o que existe, não o que se promete.** O bot oferece **um ou dois**
   horários, conforme a vaga real; nunca inventa a segunda opção. Se todas as turmas
   compatíveis estiverem lotadas, registra interesse com motivo `sem_vaga`.
2. **Quem já é aluno não entra no playbook.** Mensagem de aluno vai direto
   para atendente; o bot só envia o aviso de horário, se for fora do expediente.
3. **Uma aula experimental gratuita por aluno.** Quem já fez não recebe segunda; vai
   para atendente com o histórico, mesmo que escreva de número novo.
4. **Bot nunca negocia preço nem horário fora da oferta.** Só apresenta o que tem vaga
   real; exceção vai para atendente.
5. **Vaga extra é decisão humana, com registro.** O atendente pode encaixar acima da
   capacidade, registrando quem autorizou e por quê; o bot nunca faz isso. Com vaga
   extra, a lotação aparece negativa na tela em vez de esconder o excesso.
6. **O handoff tem dois pontos, não um.** Exceção (desvio, pedido de humano, mídia)
   escala ainda na conversa; a aula experimental é sempre presencial, com atendente.
7. **Uma reoferta após falta, não duas.** Segunda falta encerra como no-show; evita
   loop de remarcação.
8. **Toda perda tem motivo.** `perdido` sem `objection` ou `lost_reason` não é estado
   válido.
9. **Opt-out tem dois níveis**: `SAIR` bloqueia tudo, `SEM OFERTAS` bloqueia só
   marketing. Em ambos os casos, follow-ups de marketing pendentes são cancelados na
   hora, mesmo no meio da cadência.
10. **Lista de interesse não promete aviso automático no v1.** O atendente consulta e
    avisa; automação exige nova decisão.
11. **Mensagem enviada pelo WhatsApp Business app é posse humana**: o bot silencia a
    conversa e a cadência é cancelada, como faria se alguém assumisse na inbox
    ([ADR-016](../adr/016-coexistencia-app-e-api.md)).

## Fora deste processo

O processo termina na matrícula. Depois dela, o produto não acompanha o aluno:
frequência, reposição de aula, cobrança e comunicação com matriculado ficam com a
escola, e a conversa vai direto para humano ([ADR-010](../adr/010-roteamento-por-papel.md)).

Também fora: matrícula com formulário, contrato ou cobrança; reativação automática de
perdidos; check-in na porta; lista de espera com posição; segundo canal de conversa.

**Grupos e chamadas** de voz/vídeo não existem na API do WhatsApp: continuam no app da
escola, junto com foto e áudio no piloto ([ADR-016](../adr/016-coexistencia-app-e-api.md)).
