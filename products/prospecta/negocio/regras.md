# Prospecta — Regras de negócio

Políticas que o produto faz cumprir. Toda regra aqui é executada pelo sistema, não
apenas combinada no atendimento: se a recepção prometer algo diferente, o sistema
recusa ou registra a exceção.

## Atendimento

| Regra | Valor |
| --- | --- |
| SLA para humano assumir | **20 minutos** em horário comercial |
| SLA estourado | conversa **permanece na fila** com alerta ao administrativo; nunca volta ao bot ([ADR-005](../adr/005-handoff-bot-humano.md)) |
| Fora do horário comercial | bot atende 24/7; se precisar de humano, avisa o prazo do próximo dia útil |
| Fila da inbox | ordenada por tempo de espera, não por chegada da mensagem |
| Posse da conversa | um atendente por vez, com TTL e heartbeat ([ADR-005](../adr/005-handoff-bot-humano.md)) |

## Elegibilidade

- **Idade mínima: 3 anos completos.** Abaixo disso, a criança entra no mecanismo de
  aula-presente de aniversário (ver seção própria abaixo), não em lista comum.
- **Modalidades: Ballet e Jazz.** Toda turma tem modalidade; a oferta nunca mistura
  modalidade nem faixa etária.
- **Uma aula experimental gratuita por aluno**, não por família. Novo agendamento do
  mesmo aluno exige justificativa (remarcação ou nova tentativa após falta).
- **Faixa etária sem turma**: idade elegível mas sem turma compatível → lista de
  interesse, com aviso manual no v1.

## Oferta e agendamento

1. O bot oferece **um ou dois horários**, apenas de turma com vaga real, e sempre como
   pergunta fechada (botão ou lista). Se só houver um, oferece um — nunca inventa
   segunda opção para "parecer escolha".
2. **Turmas compatíveis lotadas** → registra interesse com motivo `sem_vaga`; o bot não
   escala nem improvisa vaga.
3. **Vaga extra**: o atendente pode autorizar acima da capacidade, com registro de quem
   autorizou, quando e por quê. O bot nunca faz isso; enquanto houver vaga extra, a
   turma continua fora da oferta automática ([ADR-007](../adr/007-reserva-atomica-de-vaga.md)).
4. Um aluno tem **no máximo um agendamento ativo**. Novo agendamento exige cancelar o
   anterior.
5. A reserva é atômica: última vaga disputada por duas conversas resulta em uma
   reserva e um `409`, nunca duas. O `409` devolve as vagas que ainda existem; se não
   sobrar nenhuma, cai no item 2.
6. Cancelamento libera a vaga imediatamente.
7. **Visita e aula experimental são o mesmo compromisso.** Não existe agendamento de
   visita: quem quer conhecer faz a aula e conhece o espaço na mesma ida.

## Falta e remarcação

| Situação | O que acontece |
| --- | --- |
| Primeira falta | bot reoferta **uma vez**, em 48h |
| Segunda falta | `perdido` por no-show, com motivo |
| Remarcação pedida pelo lead antes da aula | reagenda mantendo a prioridade de vaga |
| Falta sem aviso e sem resposta à reoferta | `perdido` por no-show |

Não existe remarcação ilimitada. É dívida conhecida: escola acolhedora perde vaga para
no-show quando não fecha a regra.

### Por quê

Duas faltas seguidas indicam que o horário não serve, não que o lead precisa de mais
um convite. Continuar remarcando ocupa vaga que outro interessado usaria e treina o
lead a faltar.

## Preço

1. **Nunca enviar tabela de preços na qualificação.** O bot responde com **faixa**
   ("a partir de X") e convida para a aula experimental.
2. Valores exatos e condições só no **fechamento**, presencial ou na conversa, com
   **até 3 planos e exatamente 1 destacado**.
3. Desconto não é oferecido por iniciativa do bot nem do atendente; se concedido,
   fica registrado no fechamento com motivo.
4. O bot nunca negocia valor, parcelamento ou condição — encaminha ao atendente.

## Fechamento e matrícula

- O fechamento é conduzido por humano; o bot envia o card de planos **sob demanda**,
  apenas dentro da janela de 24h (fora dela, recusa com motivo visível).
- A matrícula no v1 é **registro de status**. Não gera contrato, cobrança nem
  integração financeira.
- Sem matrícula em 7 dias após a aula, o lead vai para `perdido` com motivo; não há
  reativação automática.
- **A cadência nunca oferece segunda aula experimental gratuita** e **nunca promete
  vaga reservada** — a vaga só é garantida pela matrícula.

## Horário de atendimento

O horário é **dado do playbook** (dias, faixas e fuso), não texto solto nos roteiros
([ADR-008](../adr/008-playbook-configuravel.md)). Uma única função `esta_aberto(agora)`
alimenta três coisas:

| Uso | Comportamento |
| --- | --- |
| Aviso `fora_do_horario` | anexado à **primeira** resposta do bot fora do expediente, **uma vez por conversa**; não substitui a qualificação |
| Relógio do SLA de 20 min | corre **apenas** em horário comercial; conversa que chega às 22h começa a contar na abertura seguinte |
| Alerta ao administrativo | dispara no primeiro horário útil, não de madrugada |

Regras:

1. O aviso **acompanha** a resposta: o bot continua qualificando 24/7.
2. **Uma vez por conversa**, com flag gravada. Repetir a cada mensagem faz o bot parecer
   quebrado.
3. **Aluno também recebe o aviso** — é a única mensagem automática que um matriculado
   recebe ([ADR-010](../adr/010-roteamento-por-papel.md)).
4. O aviso nunca promete prazo além do próximo horário de atendimento.

## Aluno matriculado

O produto termina na matrícula ([ADR-010](../adr/010-roteamento-por-papel.md)).

| Regra | Valor |
| --- | --- |
| Mensagem de aluno ou responsável | sempre para humano; bot só envia o aviso de horário, se for fora do expediente |
| Estágio `matriculado` | terminal: cancela cadência, follow-ups e job de aniversário |
| Marketing para matriculado | nunca |
| Frequência, reposição e cobrança do aluno | fora do escopo do produto |

Enquanto não há integração com o sistema de gestão ([ADR-013](../adr/013-fronteira-com-sisdanca.md)),
existe um controle manual obrigatório: **reconciliação semanal** da base de
matriculados contra os leads ativos, para que aluno matriculado não continue recebendo
cadência. Sem esse controle, a derivação de papel por `Lead.stage` erra em silêncio.

## Dados pessoais e consentimento

- Cada contato tem **evidência de opt-in** (mensagem, data e origem). Sem evidência,
  não sai template de marketing.
- **Opt-out tem dois níveis**, e a palavra decide o nível:
  `PARAR` / `SAIR` / `CANCELAR` bloqueia tudo, inclusive lembrete;
  `SEM OFERTAS` bloqueia apenas marketing. O nível fica registrado com evidência.
- Qualquer mensagem que contenha a palavra de descadastro é processada
  automaticamente, independentemente do papel do contato — inclusive aluno, cuja
  conversa vai para humano.
- Dados de criança (nome, idade, data de nascimento) são fornecidos pelo responsável e
  ficam vinculados ao contato dele, nunca a um cadastro autônomo do menor.
- Data de nascimento só é coletada quando necessária ao mecanismo de aniversário
  (criança abaixo da idade mínima); não é campo obrigatório do cadastro.

## Aula-presente de aniversário

Criança abaixo de 3 anos não entra em turma, mas também não é descartada:

1. O bot coleta a **data de nascimento** e registra o interesse com gatilho de
   aniversário; o job fica agendado por até 12 meses.
2. No mês do aniversário sai um template de **marketing** com a aula gratuita de
   presente.
3. A data fica vinculada ao **responsável**; não existe cadastro autônomo de menor.
4. `SAIR`/`PARAR` cancela o job de aniversário junto com os demais follow-ups.
5. Um envio por aniversário, com `idempotency_key` de (contato, ano).

### Por quê

Recusar a criança de 2 anos é perder a família para outra escola por um ano ou mais —
tempo em que ela não volta. A promessa tem três custos assumidos: dado pessoal de
criança sob LGPD, template pago meses depois do opt-in, e um job que precisa
sobreviver 12 meses sem ser apagado. Se em dois ciclos de aniversário a conversão em
aula realizada for baixa, a promessa deve virar lista de interesse com aviso quando
abrir turma.

## Desvio do roteiro

Política da [ADR-011](../adr/011-desvio-do-roteiro.md). Três destinos, nenhum
improviso:

| Destino | Quando |
| --- | --- |
| Resposta canônica | pergunta está no FAQ aprovado: preço (faixa), endereço, duração, vestimenta, estacionamento, formas de pagamento |
| Reencaminhar | não há resposta canônica — **uma vez só** |
| Escalar | segunda ocorrência, ou escalonamento imediato |

Escalonamento imediato: pedido de humano, assunto sensível, menção a pagamento ou
cartão, e mídia em ponto de decisão.

1. Escalar **preserva** o que já foi respondido da qualificação.
2. Injeção de instrução no texto do lead não move o fluxo: classificador devolve JSON
   validado e intenção desconhecida nunca vira ação.
3. Lead que para no meio da qualificação recebe **uma retomada às 22h**; sem resposta,
   `perdido` com motivo `nao_concluiu_qualificacao`.
4. O motivo do escalonamento é registrado, porque mede a qualidade do playbook.

## Uso de IA

A IA é apoio, não atendente ([ADR-009](../adr/009-bot-deterministico-com-ia-de-apoio.md)):

| Pode | Não pode |
| --- | --- |
| Extrair idade, modalidade, experiência e nome do texto livre | Gerar a mensagem enviada ao lead |
| Classificar objeção no enum | Calcular preço, parcela ou desconto |
| Resumir a conversa para o handoff | Escolher turma ou horário |
| | Decidir opt-out |
| | Afirmar endereço, duração ou política |

1. Confiança abaixo do limiar → conversa vai para humano, sem tentativa de adivinhar.
2. Indisponibilidade do provedor → o bot segue com a pergunta fechada do playbook.
3. A objeção é sempre coletada por pergunta fechada quando o lead diz que não vai
   fechar; o classificador só interpreta objeção que aparece solta no meio da conversa.
4. Amostra de classificações é revisada por humano semanalmente.

## Objeção e follow-up

1. **Objeção declarada é respondida no mesmo minuto**, com o script correspondente.
2. **Um script por objeção, uma vez por conversa.** Se ela insistir, ou pedir desconto,
   o bot **escala** — repetir não convence.
3. Não existe contato automático no 3º dia: a cadência é retomada em 20h e despedida no
   7º dia.
4. O campo `objection` guarda a **mais recente**; cada declaração anterior fica em
   histórico de auditoria, para medir qual objeção realmente mata a matrícula.
5. Depois da aula, o bot pode citar o plano recomendado e o valor do fechamento. Na
   qualificação, nunca.
6. Se o lead insistir em desconto, o bot **não negocia**: escala. Condição especial é
   decisão da escola.
7. **Resposta cancelar só a etapa seguinte**, não a cadência: o 7º dia sobrevive e é
   reancorado em 3 dias após a última interação. Matrícula, opt-out e pedido de humano
   cancelam tudo.
8. **A categoria depende do envio**: dentro da janela de 24h é serviço; fora dela,
   marketing com template aprovado.

## Registro obrigatório

- Toda mudança de estágio grava autor e horário.
- Toda perda exige `objection` ou `lost_reason`. `perdido` sem motivo é estado
  inválido e o sistema recusa.
- Objeção é enum (`preco`, `horario`, `timidez`, `transporte`, `nenhuma`), não texto
  livre — é o que permite medir qual objeção mata mais matrícula.

## O que o sistema recusa

| Tentativa | Resultado |
| --- | --- |
| Oferecer turma lotada | oferta não inclui a turma |
| Quarto plano no card | `422`, máximo 3 |
| Enviar preço exato na qualificação | bloqueado pelo playbook |
| Contatar sem opt-in | bloqueado |
| Enviar playbook ou marketing para matriculado | bloqueado pelo roteamento por papel |
| Marcar `perdido` sem motivo | `422` |
| Dois agendamentos ativos para o mesmo aluno | `409` |
| Atendente enviar em conversa de outro atendente | `409` |
