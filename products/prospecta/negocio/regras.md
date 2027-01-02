# Prospecta — Regras de negócio

Políticas que o produto faz cumprir. Toda regra aqui é executada pelo sistema, não
apenas combinada no atendimento: se a recepção prometer algo diferente, o sistema
recusa ou registra a exceção.

## Atendimento

| Regra | Valor |
| --- | --- |
| SLA para humano assumir | **20 minutos** em horário comercial — valor inicial de política da escola, editável na tela ([ADR-023](../adr/023-sla-como-dado-do-playbook.md)); nunca prometido no texto |
| Escalação | notifica a fila na hora; o alerta do SLA ([ADR-023](../adr/023-sla-como-dado-do-playbook.md)) é a segunda rede, não a primeira |
| SLA estourado | conversa **permanece na fila** com alerta ao administrativo; nunca volta ao bot ([ADR-005](../adr/005-handoff-bot-humano.md)) |
| Fora do horário comercial | bot atende 24/7; se precisar de humano, avisa o prazo do próximo dia útil |
| Fila da inbox | ordenada por tempo de espera, não por chegada da mensagem |
| Posse da conversa | um atendente por vez, com TTL e heartbeat ([ADR-005](../adr/005-handoff-bot-humano.md)) |

## Elegibilidade

- **Idade mínima: 3 anos completos.** Abaixo disso, a criança entra no mecanismo de
  aula-presente de aniversário (ver seção própria abaixo), não em lista comum.
- **Avaliação de adaptação entre 3 e 5 anos** (faixa configurável no playbook): a
  professora avalia se a criança segue comandos e **aprova ou não** a matrícula.
  Acima da faixa não há avaliação; a matrícula segue direto após a aula.
- **Não aprovada não é lead perdido**: vai para lista de interesse com motivo
  `nao_apta` e retorno programado (6 meses por padrão, configurável), sem cadência de
  venda. Quem comunica é **humano**, nunca o bot.
- **Não apta nunca entra em cadência**, mesmo que o fechamento seja encerrado sem
  matrícula — a cadência é de venda, e aqui a resposta é "ainda não".
- **O desfecho é `aguardando_retorno`**, não `perdido` nem `matriculado`: a criança não
  perdeu a venda, ainda não pode comprar. Sai desse estado quando o retorno é
  trabalhado.
- **Motivo da reprovação é dado sensível**: decisão, motivo curto interno e data de
  retorno. Nunca laudo, diagnóstico ou rótulo de comportamento — e nunca em relatório,
  mensagem ou métrica.
- **Pós-aula exige vaga no momento do envio.** Se a turma encheu entre a aula e o
  registro, o bot não manda texto que promete vaga: vai para humano, que negocia
  horário ou registra lista de interesse com motivo `sem_vaga`.
- **O retorno é job interno**: na data de `retorno_em`, o sistema abre uma pendência
  para o atendente — nunca envia mensagem à família sozinho.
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
3. **Vaga extra**: atendente e admin podem autorizar acima da capacidade, com registro
   de quem autorizou, quando e por quê ([ADR-018](../adr/018-autenticacao-e-papeis.md)).
   O bot nunca faz isso; enquanto houver vaga extra, a turma continua fora da oferta
   automática ([ADR-007](../adr/007-reserva-atomica-de-vaga.md)).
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
2. Valores exatos e condições só no **fechamento**, presencial ou na conversa.
3. Desconto não é oferecido por iniciativa do bot nem do atendente; se concedido,
   fica registrado no fechamento com motivo.
4. O bot nunca negocia valor, parcelamento ou condição — encaminha ao atendente.

## Fechamento e matrícula

- Card com valores fixos em template envelhece a cada reajuste: revisar o template
  sempre que os valores mudarem, senão o preço errado fica aprovado na Meta.
- O fechamento é conduzido por humano. **O bot nunca envia valor**: quem apresenta valor
  é o atendente, e o envio é registrado com autor. Fora da janela de 24h, só com template
  de valores fixos.
- A matrícula no v1 é **registro de status**. Não gera contrato, cobrança nem
  integração financeira.
- Sem matrícula, o lead vai para `perdido` com motivo: **depois do último convite**, se a
  cadência começou; **7 dias após a aula**, se não começou. O prazo de 7 dias não vale com a
  cadência ativa, porque o último convite sai em `t0 + 7d` ou depois. Não há
  reativação automática.
- **A cadência nunca oferece segunda aula experimental gratuita** e **nunca promete
  vaga reservada** — a vaga só é garantida pela matrícula.

## Horário de atendimento

O horário é **dado do playbook** (dias, faixas e fuso), não texto solto nos roteiros
([ADR-024](../adr/024-playbook-de-versao-unica.md)). Uma única função `esta_aberto(agora)`
alimenta três coisas:

| Uso | Comportamento |
| --- | --- |
| Aviso `fora_do_horario` | anexado à **primeira** resposta do bot fora do expediente, **uma vez por conversa**; não substitui a qualificação |
| Relógio do SLA ([ADR-023](../adr/023-sla-como-dado-do-playbook.md)) | corre **apenas** em horário comercial; conversa que chega às 22h começa a contar na abertura seguinte |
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

Duas mensagens automáticas dependem de um registro humano, e só dele:

| Humano faz | Bot envia |
| --- | --- |
| marca `faltou` | reoferta em 48h, uma vez |
| registra avaliação **aprovada** (3 a 5 anos) | nada: a professora comunica na hora, presencialmente |
| registra presença sem avaliação (acima da faixa) | pós-aula com a turma da idade |
| registra avaliação **não aprovada** | nada: humano comunica e lead vai para lista com retorno |
| encerra o fechamento sem matrícula | cadência de follow-up (objeção, 20h, 4d, 7d) |
| registra matrícula | nada: cancela cadência e aniversário |

Enquanto não há integração com o sistema de gestão ([ADR-013](../adr/013-fronteira-com-sisdanca.md)),
existe um controle manual obrigatório: **reconciliação semanal** da base de
matriculados contra os leads ativos, para que aluno matriculado não continue recebendo
cadência. Sem esse controle, a derivação de papel por `Lead.stage` erra em silêncio.

## Dados pessoais e consentimento

Retenção, base legal por finalidade e eliminação estão na
[ADR-019](../adr/019-lgpd-retencao-e-eliminacao.md).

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

## Mensagens e variáveis

1. **Mensagem agendada não afirma fato volátil** — vaga, preço e lotação mudam em
   minutos. A cadência pergunta ("quer que eu veja a vaga?") em vez de garantir.
2. Mensagem **transacional** (confirmação, lembretes) cita data, endereço e turma,
   porque esses dados vêm do próprio agendamento e são verdadeiros por construção.
3. **Marcador vazio não envia**: se o texto sobrou com `[TURMA]` sem valor, a mensagem
   é cancelada e abre pendência. Regra do motor, não configuração por mensagem.
4. Criança não aprovada nunca entra em cadência, independentemente de qualquer texto.
5. Toda mensagem tem **dono**: `bot` ou `humano`. Mensagem de uso humano
   (`nao_aprovada`, `retorno_6_meses`) é enviada pelo atendente pela biblioteca —
   nunca pelo bot.
6. **Template é texto exato; texto livre é editável** e só existe dentro da janela de
   24h. Não existe "quase template".
7. Todo envio humano registra autor e script, para auditoria e para a métrica de toques.
8. **Mensagem enviada pelo WhatsApp Business app conta como posse humana**: o bot
   silencia a conversa, como faria se um atendente assumisse na inbox (ADR-016).
9. **Grupos e chamadas não passam pela API** — continuam no app, e o produto não os
   promete.
10. **Cortesia e retomada não viram template**: agradecimento pós-aula e follow-up de 20h
    só saem com a janela aberta; fechada, não enviam e não abrem pendência. Sem janela, a
    despedida do 7º dia cobre.
11. **Mensagem transacional existe em duas formas**: texto livre (dentro da janela, com
   pin e edição) e template (fora dela, exato, com botão de URL no lugar do pin). Sem
   template aprovado, a mensagem fora da janela **não sai** — e abre pendência, porque
   agendamento sem confirmação é pior que agendamento sem mapa.

## Voz e variantes

1. **Uma pergunta por mensagem.** O bot nunca entrega lista de perguntas.
2. **Nome do aluno é obrigatório** antes de qualquer mensagem que o cite. O nome do
   perfil é de **quem escreve** — o responsável, ou o próprio aluno quando ele fala por
   si —, e não serve como nome do aluno quando são **pessoas diferentes**.
3. **Modalidade não se pergunta quando veio da entrada**: quem chegou pela palavra
   BALLET não ouve "Ballet ou Jazz?". A **entrada** é a primeira mensagem da conversa
   nova — a palavra-chave, ou a palavra da campanha e o `referral` do anúncio —, e a
   palavra-chave casa **por igualdade**: a mensagem inteira, na forma canônica (caixa e
   acento à parte), e não a palavra solta no meio de outra frase. `AULA` não casa
   "quanto custa a aula?", e "quero fazer ballet" não casa `BALLET`: nos dois, a
   pergunta de modalidade **sai**. Fora da entrada, a palavra não move nada — o texto
   segue o desvio do roteiro ([ADR-011](../adr/011-desvio-do-roteiro.md)).
4. **Variante por faixa**: de 12 anos ou mais, `confirmacao_teen`, `objecao_timidez_teen` e
   `objecao_preco_teen`. A escolha é pela idade do aluno, não pelo tom.
5. **O bot não negocia preço: a faixa é ideia, e desconto, plano e condição são do humano.**
   Ele pode dar uma **ideia de faixa de valores** — é o que a `preco` faz —, mas **desconto,
   plano e condição** quem trata é a pessoa, e para **todos**, não só para o menor: o bot
   acolhe e **encaminha**. **Menor de 18: plano e condição sempre com o responsável**, por
   dois motivos — a regra do bot **e** a decisão de quem paga, porque o menor não contrata;
   o bot pergunta quem cuida disso e fala com essa pessoa.
6. Emoji com moderação: 😊 e 💛 cabem na conversa com responsável; a variante teen usa
   menos, porque excesso de carinha faz a escola parecer de criança.
7. **O nome da escola leva o artigo que combina com ele** ("o Ballet Exemplo"),
   e o texto prefere "nossa escola" e "aqui" a repetir o nome — artigo errado soa pior
   que nome omitido.

## Fronteira de confiança

Texto nunca é comando, venha de quem vier
([ADR-015](../adr/015-fronteira-de-confianca.md)):

1. A única entrada do bot é mensagem **recebida** de um contato. O que o atendente
   digita é saída — não existe caminho para virar instrução.
2. **Identidade não dá privilégio**: atendente escrevendo do próprio número é lead ou
   desconhecido, sem modo staff no chat.
3. **Capacidade vem da interface**: reagendar, cancelar, vaga extra e
   matrícula são ações autenticadas com autor registrado.
4. Instrução dirigida ao bot (`instrucao_ao_bot`) é registrada e nunca executada; entra
   no fluxo de desvio: reencaminha uma vez, depois escala.
5. **Modo teste**: número marcado no playbook responde normalmente, mas não persiste
   lead, não cria agendamento, não envia template e não conta métrica.
6. Tentativa de instrução é registrada com autor e texto; repetição alerta o
   administrativo.

## Orçamento de turnos

Conversa que não avança não pode virar bate-papo. Limites por conversa, resetando só
quando há avanço real (agendou, avaliou, matriculou):

| Guarda | Valor | Efeito ao estourar |
| --- | --- | --- |
| Objeções distintas respondidas | **2** | escala para humano |
| Respostas que não avançam estado (FAQ e reencaminhar contam) | **3** | escala para humano |
| Mesmo assunto repetido | 2ª vez | escala para humano |

Motivo registrado: `conversa_longa`.

Duas regras de encerramento:

1. **Reconhecimento social** ("ok", "obrigada", "👍") recebe `fechamento_gentil` **uma
   vez**; novas confirmações ficam em silêncio. Silêncio depois de um fim anunciado não
   parece descaso.
2. **"Vou pensar" não é fim**: é deixa para a pergunta de objeção, ali mesmo, sem
   esperar o atendente encerrar o fechamento.
3. **Fechamento gentil não cancela nada**: agendamento, lembretes e cadência continuam.
   É encerramento de conversa, não de relação.

## Objeção e follow-up

1. **A cadência inclui um toque de valor**, que fala da escola (diferencial, estrutura,
   formação) e não só do problema do lead. Cadência só de cobrança desgasta o canal.
2. **Objeção declarada é respondida no mesmo minuto**, com o script correspondente.
3. **Um script por objeção, uma vez por conversa.** Se ela insistir, ou pedir desconto,
   o bot **escala** — repetir não convence.
4. Não existe contato automático no 3º dia: a cadência é retomada em 20h, toque de
   valor no 4º dia e despedida no 7º dia.
5. O campo `objection` guarda a **mais recente**; cada declaração anterior fica em
   histórico de auditoria, para medir qual objeção realmente mata a matrícula.
6. **O bot nunca cita valor**, nem depois da aula. Faixa de preço na qualificação;
   valor fechado e condições só pelo card do atendente.
7. Se o lead insistir em desconto, o bot **não negocia**: escala. Condição especial é
   decisão da escola.
8. **Resposta cancela só etapa reativa** (retomada de 20h, reenvio de objeção). O toque
   de valor (4d) e o convite final (7d) sobrevivem, com o 7º dia reancorado em 3 dias após
   a última interação. Matrícula, opt-out e pedido de humano cancelam tudo.
9. **A categoria depende do envio**: dentro da janela de 24h é serviço; fora dela,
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
| Enviar preço exato na qualificação | bloqueado pelo playbook |
| Contatar sem opt-in | bloqueado |
| Enviar playbook ou marketing para matriculado | bloqueado pelo roteamento por papel |
| Marcar `perdido` sem motivo | `422` |
| Dois agendamentos ativos para o mesmo aluno | `409` |
| Atendente enviar em conversa de outro atendente | `409` |
| Instrução em texto pedindo desconto, vaga ou liberação | ignorada como ação; reencaminha ou escala, e a tentativa é registrada |
| Mensagem de número de teste | respondida sem persistir lead, sem agendamento e sem template |
