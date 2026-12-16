# Prospecta — Processo de atendimento

Desenho do fluxo que o produto executa, do primeiro contato até a matrícula. É a
fonte da verdade do **comportamento**; as decisões de arquitetura ficam nas ADRs.

## Atores

| Ator | Responsabilidade |
| --- | --- |
| **Bot** | captação, qualificação, oferta de horário, confirmação, lembretes, follow-up |
| **Atendente** | exceções, negociação de horário, aula experimental, avaliação, fechamento |
| **Escola** | abre e fecha vaga por turma |
| **Responsável** | quem conversa e paga. O aluno é outra pessoa: criança ou adolescente |

## Entrada: quem está falando

Antes de qualquer resposta, o sistema resolve o papel do contato
([ADR-010](../adr/010-roteamento-por-papel.md)). Isso vem antes do playbook:

| Papel | Reconhecido por | Destino |
| --- | --- | --- |
| **aluno** | contato com lead em estágio `matriculado` | atendente, direto; bot só envia o aviso de horário, se for fora do expediente |
| **ex-aluno** | matrícula encerrada no histórico | atendente, fila de retorno |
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
  R -- "aluno ou ex-aluno" --> H0["ATENDENTE · atendimento de aluno<br/>bot não responde"]
  R -- "lead ou desconhecido" --> A["Captação · palavra BALLET<br/>ou anúncio click-to-WhatsApp"]
  A --> B["BOT · boas-vindas"]
  B --> C["BOT · 3 perguntas<br/>idade · modalidade · experiência"]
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
  I --> J["BOT · lembrete D-1 às 18h"]
  J --> K["BOT · lembrete D-0 às 8h"]
  K --> L{"Compareceu?"}
  L -- faltou --> M["ATENDENTE · reoferta em 48h"]
  M -- "1 reoferta" --> J
  M -- "já reofertou" --> Y["PERDIDO · no-show"]
  L -- sim --> N["ATENDENTE · avaliação<br/>nível + turma ideal"]
  N --> O["ATENDENTE · conduz o fechamento"]
  O -.->|bot envia card: 3 planos, 1 destaque| O
  O --> P{"Matriculou?"}
  P -- sim --> Q["MATRICULADO<br/>fim do processo"]
  P -- não --> R2["BOT · pergunta a objeção<br/>valor · horário · distância · timidez"]
  R2 --> R2b["BOT · responde a objeção<br/>no mesmo minuto"]
  R2b --> R["BOT · follow-up 20h"]
  R --> T["BOT · follow-up 7d"]
  T --> Z["PERDIDO · motivo registrado"]
```

## Estados do lead

| Estado | Entra quando | Sai quando |
| --- | --- | --- |
| `lista_interesse` | não há turma para a idade | abre vaga para a faixa (aviso manual) |
| `qualificado` | respondeu as 3 perguntas | agendou, ou foi para atendente |
| `aula_agendada` | vaga reservada | compareceu, faltou, cancelou |
| `compareceu` | atendente marca presença | avaliação registrada |
| `em_fechamento` | avaliação registrada | matrícula ou início do follow-up |
| `matriculado` | atendente marca matrícula | — |
| `perdido` | horário, no-show, 7 dias sem fechar ou qualificação não concluída | nova conversa do mesmo contato |

`aluno` não é estado de lead: é papel do contato, resolvido antes do fluxo
([ADR-010](../adr/010-roteamento-por-papel.md)).

## Tempos

| Evento | Quando | Observação |
| --- | --- | --- |
| Humano assume a conversa | até 20 min em horário comercial | fora dele, promete o próximo dia útil |
| Aviso fora do horário | anexado à primeira resposta fora do expediente | uma vez por conversa; não substitui a qualificação |
| Relógio do SLA | pausado fora do horário comercial | conversa de madrugada começa a contar na abertura |
| Lembrete D-1 | véspera às 18h, no fuso da escola | template `utility` |
| Lembrete D-0 | dia da aula às 8h | template `utility` |
| Reoferta após falta | 48h depois, **uma única vez** | segunda falta vai para `perdido` |
| Retomada de abandono | 22h após a última mensagem, uma vez | dentro da janela, sem template |
| Aniversário | mês do aniversário de criança abaixo de 3 anos | template `marketing`, job de até 12 meses |
| Follow-up 20h | 20h após o `t0` | serviço, dentro da janela; 24h exatas exigiriam template |
| Follow-up 7d | maior entre `t0 + 7d` e 3 dias após a última interação | marketing |
| Fim do fluxo | 7 dias sem fechar | `perdido`, sem automação de reativação |

## Mensagens e categoria

| Momento | Conteúdo | Categoria |
| --- | --- | --- |
| Boas-vindas | confirma interesse, explica as perguntas | serviço |
| Qualificação | idade, modalidade, experiência | serviço |
| Oferta | dois horários com vaga, como botões/lista | serviço |
| Confirmação | turma, data, endereço | serviço |
| Lembrete D-1 e D-0 | endereço, o que levar, duração | **utility** |
| Pós-aula | turma recomendada e próximo passo | serviço |
| Fechamento | card com até 3 planos, 1 destacado | serviço (sob demanda do atendente) |
| Follow-up 20h e 7d | retomada grátis e despedida paga | serviço / **marketing** |
| Aniversário | aula-presente para quem tinha menos de 3 anos | **marketing** |

Os textos completos estão em [roteiros.md](./roteiros.md); as políticas, em
[regras.md](./regras.md).

## Métricas

| Métrica | Fórmula | De onde sai |
| --- | --- | --- |
| Conversas geradas | contatos novos por origem, por período | `Contato.source` e `Lead.campaign_id` |
| Taxa de qualificação | qualificados ÷ conversas de **lead** (exclui aluno) | `Lead.stage` |
| **Demanda sem vaga** | interesses com motivo `sem_vaga` ÷ qualificados, por faixa e modalidade | `Interesse.motivo` |
| Aulas agendadas | agendamentos criados | `Appointment` |
| Taxa de comparecimento | compareceu ÷ agendados | `Appointment.state` |
| **No-show** | faltou ÷ agendados | `Appointment.state` |
| Matrículas | matrículas no período | `Lead.stage = matriculado` |
| Conversão final | matrículas ÷ conversas de lead | derivada |
| Objeção dominante | perdas por objeção ÷ perdas (objeção mais recente; histórico permite cortar pela primeira) | `Lead.objection` + auditoria |
| **Fora do roteiro** | escalonamentos ÷ conversas de lead | motivo do escalonamento (ADR-011) |
| Tempo de espera | mediana entre fila e posse | timestamps da conversa |

Sem `no-show` separado de `matrícula`, o lembrete não tem como ser avaliado: é a
métrica que mede o passo 3 do processo. A taxa de fora do roteiro mede o playbook, não
o lead: se sobe, falta resposta no FAQ.

## Cadência de follow-up

Começa quando o atendente encerra o fechamento **sem matrícula**, depois de o aluno ter
comparecido. `t0` é esse momento.

| Momento | Mensagem | Categoria |
| --- | --- | --- |
| `t0` | pergunta a objeção (botões) | serviço |
| `t0`, no mesmo minuto | resposta à objeção declarada | serviço |
| `t0 + 20h` | follow-up de retomada | serviço, dentro da janela |
| `t0 + 7d` | despedida com motivo | marketing |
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
5. **Resposta do lead cancela só a etapa seguinte.** O 7º dia permanece e é reancorado:
   sai no maior entre `t0 + 7d` e 3 dias após a última interação. Matrícula, opt-out ou
   pedido de humano cancelam a cadência inteira.
6. O envio de 20h existe para caber na janela de 24h e não exigir template pago.
7. **A categoria é do envio, não do texto**: dentro da janela é serviço; fora dela,
   marketing com template aprovado.

## Desvios e abandono

Nem toda mensagem avança o fluxo ([ADR-011](../adr/011-desvio-do-roteiro.md)):

| Situação | Bot faz |
| --- | --- |
| Pergunta no FAQ (preço, endereço, duração, vestimenta, estacionamento, pagamento) | responde o texto fixo e retoma a pergunta |
| Pergunta fora do FAQ | reconhece e reencaminha **uma vez** |
| Segunda mensagem fora do roteiro | escala para humano, preservando o que já foi qualificado |
| Pedido de humano, assunto sensível, mídia ou menção a pagamento | escala imediato, sem reencaminhar |
| Lead para de responder | uma retomada às 22h; sem resposta, `perdido` por `nao_concluiu_qualificacao` |

Escalonamento registra motivo (`pedido_humano`, `fora_do_faq`, `midia`, `sensivel`,
`desvio_repetido`). A soma disso é a taxa de fora do roteiro, que mede a qualidade do
playbook — não a dificuldade do lead.

## Regras do processo

1. **Oferecer vaga é o que existe, não o que se promete.** O bot oferece **um ou dois**
   horários, conforme a vaga real; nunca inventa a segunda opção. Se todas as turmas
   compatíveis estiverem lotadas, registra interesse com motivo `sem_vaga`.
2. **Quem já é aluno não entra no playbook.** Mensagem de aluno ou ex-aluno vai direto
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
7. **No máximo 3 planos, exatamente 1 destacado.** Mais que isso trava a decisão.
8. **Uma reoferta após falta, não duas.** Segunda falta encerra como no-show; evita
   loop de remarcação.
9. **Toda perda tem motivo.** `perdido` sem `objection` ou `lost_reason` não é estado
   válido.
10. **Opt-out tem dois níveis**: `SAIR` bloqueia tudo, `SEM OFERTAS` bloqueia só
    marketing. Em ambos os casos, follow-ups de marketing pendentes são cancelados na
    hora, mesmo no meio da cadência.
11. **Lista de interesse não promete aviso automático no v1.** O atendente consulta e
    avisa; automação exige nova decisão.

## Fora deste processo

O processo termina na matrícula. Depois dela, o produto não acompanha o aluno:
frequência, reposição de aula, cobrança e comunicação com matriculado ficam com a
escola, e a conversa vai direto para humano ([ADR-010](../adr/010-roteamento-por-papel.md)).

Também fora: matrícula com formulário, contrato ou cobrança; reativação automática de
perdidos; check-in na porta; lista de espera com posição; segundo canal de conversa.
