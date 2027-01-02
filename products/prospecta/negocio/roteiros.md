# Prospecta — Roteiros de mensagem

Copy do playbook, com **marcadores** no lugar de dados do cliente. Nome da escola,
endereço, valores e horários reais vivem no banco, editados pela escola; aqui fica o
que se diz e por quê.

Marcadores: `[ESCOLA]` · `[NOME]` · `[NOME DO ALUNO]` · `[IDADE]` · `[MODALIDADE]` ·
`[DIA]` · `[DIA E HORÁRIO]` · `[DIAS E HORÁRIOS]` · `[HORÁRIO]` · `[HORÁRIO DE ATENDIMENTO]` ·
`[ENDEREÇO]` · `[COMO CHEGAR / PORTARIA]` · `[DATA E HORA]` · `[DURAÇÃO]` ·
`[FAIXA DE PREÇO]` · `[FORMAS DE PAGAMENTO]` ·
`[PROFESSORA]` · `[TURMA]` · `[DIFERENCIAL]` ·
`[MÊS]` · `[ATENDENTE]` ·
`[ORIENTAÇÃO DE VESTIMENTA PARA A PRIMEIRA AULA]` · `[INFORMAÇÃO DE ESTACIONAMENTO]`.

Esta é a **lista completa** — é ela que a validação do servidor usa: um marcador fora dela
não resolve para dado nenhum, e a mensagem é recusada (`MARCADOR_DESCONHECIDO`), porque
sairia com a lacuna que a [ADR-024](../adr/024-playbook-de-versao-unica.md) proíbe. O
**número no fim é a ocorrência**, não parte do nome: `[DIA E HORÁRIO 2]` é `[DIA E HORÁRIO]`.
`[botão: Ver no mapa]` **não** é marcador — é anotação de quem lê o roteiro.

Nomes parecidos que **não** são o mesmo dado: `[HORÁRIO]` (a aula) convive com
`[HORÁRIO DE ATENDIMENTO]` (o expediente).

`[NOME]` é de **quem escreve** (o perfil do WhatsApp — o responsável, ou o próprio aluno
quando ele fala por si) e `[NOME DO ALUNO]` é quem dança — nunca o mesmo campo quando são
**pessoas diferentes**. Quando são a **mesma pessoa** — o aluno que fala por si —, a
mensagem não usa `[NOME DO ALUNO]`: é a variante `_aluno` (ver *Variantes para quando o
aluno fala por si*).

`[ESCOLA]` é o nome **com o artigo definido** que combina com ele — "o Ballet Exemplo", "a Escola X". Por isso o texto prefere "nossa escola" e "aqui" a repetir o
nome: artigo errado soa pior que nome omitido.

Regra de categoria: `serviço` só vale dentro da janela de 24h; `utility` e `marketing`
exigem template aprovado na Meta ([ADR-001](../adr/001-whatsapp-cloud-api.md)).

## Entrada

A **entrada** é a primeira mensagem de uma conversa nova: a palavra-chave que a escola
cadastrou, ou a palavra `[PALAVRA DA CAMPANHA]` e o `referral` do anúncio. A palavra-chave
casa a entrada **por igualdade** — a mensagem inteira, na forma canônica (caixa e acento à
parte) —, e é só nessa janela: a mesma palavra numa pergunta posterior não muda a
modalidade nem escolhe a saudação. Por isso `AULA` cadastrada como palavra-chave **não**
casa "quanto custa a aula?", e a modalidade continua sendo perguntada; "quero fazer
ballet" também não casa `BALLET`, pela mesma razão — casar demais calaria uma pergunta
que a entrada não respondeu.

### `boas_vindas` — serviço

Gatilho: primeira mensagem, palavra-chave ou anúncio.

```text
Olá! Que bom que você pensou na gente 💛

Somos [ESCOLA], com Ballet e Jazz para várias idades.

Me conta só uma coisa: qual a idade de quem vai dançar? Se for para você, é só dizer.
```

Uma pergunta por mensagem. O bot nunca entrega lista de perguntas: quem recebe três de uma vez responde uma e esquece as outras.

**Quem está do outro lado ainda não se sabe.** A entrada e a qualificação saem **antes** de a idade existir — e é a idade que escolhe as variantes do resto do roteiro. Por isso nenhuma delas pode presumir quem dança (*"quem vai dançar"*, nunca *"seu filho"*) nem quem responde: a cláusula **"se for para você, é só dizer"** é o que dá saída a quem fala por si, e vale para **toda** porta de entrada.

### `boas_vindas_reels` — serviço

Gatilho: primeira mensagem vinda de campanha de Reels (link com `referral` ou palavra
`[PALAVRA DA CAMPANHA]`).

```text
Oi! Que bom te ver por aqui 🩰 Você veio pelo nosso Reels, né? Seja bem-vindo(a)!

Somos [ESCOLA], com Ballet e Jazz para várias idades.

Me conta só uma coisa: qual a idade de quem vai dançar? Se for para você, é só dizer.
```

Não repete a oferta de aula experimental: essa mensagem existe para qualificar rápido e
já vem de um anúncio que prometeu algo específico. Mas **não** pode perder a cláusula do
"se for para você": quem chega pelo Reels pode ser o próprio adulto, e a mensagem não
pode tratar a pergunta como se fosse sobre outra pessoa.

### `fora_do_horario` — serviço

Não é mensagem própria: é **linha anexada à primeira resposta** do bot fora do
expediente, uma vez por conversa. A qualificação continua.

```text
(anexo à resposta) Ah, e o nosso atendimento humano funciona [HORÁRIO DE ATENDIMENTO]. Fora desse horário eu sigo por aqui e a equipe responde na abertura.
```

### `aviso_horario_aluno` — serviço

Gatilho: aluno ou ex-aluno escreve fora do expediente. É a única mensagem automática
que um matriculado recebe; o resto vai para humano.

```text
Recebemos sua mensagem 😊 O atendimento humano funciona [HORÁRIO DE ATENDIMENTO] — a equipe responde na abertura.
```

### `retomada_experimental` — serviço

Gatilho: contato já fez aula experimental antes. Não ganha segunda gratuita; vai para
atendente com o histórico.

```text
Que bom te ver por aqui de novo, [NOME]! Já vi que você já fez aula com a gente antes 😊

Deixei sua conversa com a nossa equipe para continuar de onde paramos.
```

## Qualificação

### `q_nome` — serviço

Gatilho: depois da idade. **Sem o nome do aluno, nenhuma mensagem que o cite pode sair.**

```text
E o nome de quem vai dançar?
```

### `q_modalidade` — serviço

Gatilho: depois do nome. **Não perguntar quando a modalidade veio da entrada** — quem
chegou pela palavra BALLET não deve ouvir "Ballet ou Jazz?".

```text
Perfeito! E o interesse é mais Ballet ou Jazz?
```

### `q_experiencia` — serviço

Gatilho: depois da modalidade.

```text
E já fez aula de dança antes?
```

### `q_horario` — serviço

Gatilho: depois da idade, modalidade e experiência.

```text
Perfeito, [NOME]! Para a idade de [IDADE] temos estas opções de [MODALIDADE]:

1) [DIA E HORÁRIO 1]
2) [DIA E HORÁRIO 2]
3) nenhum desses — me mostra outras opções

Qual funciona melhor? A aula experimental é gratuita e você conhece a equipe e o espaço no mesmo dia.
```

Pergunta fechada, com botão ou lista. Nunca "quais horários servem para você?".

## Agendamento

### `confirmacao` — serviço

Gatilho: escolha do horário, com vaga reservada.

```text
Perfeito, [NOME]! Sua aula experimental está marcada para [DATA E HORA], aqui na escola.

Endereço: [ENDEREÇO].

Quem vai receber vocês é [PROFESSORA]. Os responsáveis podem ficar por aqui durante a aula. Se tiver dúvida sobre roupa, me pergunta que eu te digo o que a escola pede para a primeira aula.

Pode chegar com 10 minutos de antecedência. Se precisar remarcar, é só me avisar por aqui. Até lá! 😊
```

### `localizacao_agendamento` — serviço

Gatilho: **logo após a confirmação**, no mesmo minuto. Duas mensagens em sequência, porque
o pai precisa tocar no mapa, não copiar endereço.

```text
Endereço: [ENDEREÇO]. [COMO CHEGAR / PORTARIA].

Vou mandar a localização aqui para você abrir direto no mapa.

[botão: Ver no mapa]
```

Em seguida, enviar a **mensagem de localização nativa** (latitude/longitude do playbook).

Dentro da janela de 24h é o caso **normal** — a confirmação nasce de uma mensagem do
lead segundos antes. Fora dela, use `confirmacao_template`.

### `lembrete_d_menos_1` — **utility** (template)

> Template não carrega pin de localização. O D-1 e o D-0 levam um **botão de URL**
> "Ver no mapa", com o link fixo da escola, além do endereço no texto.

Gatilho: véspera da aula, 18h no fuso da escola.

```text
Oi, [NOME]! Amanhã é a aula experimental de [NOME DO ALUNO], às [HORÁRIO], aqui na escola.

Endereço: [ENDEREÇO]

Roupa confortável e chegar 10 minutos antes já ajudam bastante. Qualquer imprevisto, me avisa por aqui 😊

[botão: Ver no mapa]
```

### `lembrete_d_0` — **utility** (template)

Gatilho: 2h antes do início da aula, com piso às 8h (turma de 8h30 recebe às 8h).

```text
Bom dia, [NOME]! Hoje é o dia da aula experimental, às [HORÁRIO].

Ficamos em [ENDEREÇO]. Leve água e venha com roupa confortável — a aula dura [DURAÇÃO].

[botão: Ver no mapa]

Te esperamos! 😊
```

### `reagendamento_apos_falta` — serviço

Gatilho: bot, 48h depois de o atendente marcar `faltou`. Enviada **uma única vez**.

```text
Oi, [NOME]! Sentimos sua falta ontem — [NOME DO ALUNO] não conseguiu vir na aula de [DIA].

Aconteceu algo que a gente possa ajudar? Se quiser remarcar, me diz o dia e o horário que funcionam melhor que eu vejo a vaga na turma de [MODALIDADE].

É só me responder por aqui 😊
```

Se não houver resposta à reoferta, o lead vai para `perdido` por no-show, sem nova
tentativa.

## Pós-aula

### `pos_aula` — serviço

Gatilho: bot, **2h depois da aula** (na prática raramente sai: a última mensagem do lead
costuma ser de dias antes, e sem janela aberta a cortesia não é enviada), quando quem fez a aula está acima da faixa de avaliação.
Só envia se a janela de 24h estiver aberta; fechada, não envia e **não abre pendência** —
cortesia não vale template pago.

```text
Foi ótimo receber [NOME DO ALUNO] hoje 😊

Que bom que você veio conhecer a nossa escola.

Qualquer dúvida sobre turma, horário ou valores, é só me chamar por aqui — quem cuida disso é a nossa equipe, e eu te ajudo a falar com a pessoa certa.
```

Sem turma, sem plano e sem pergunta: quem fecha é o humano, presencialmente. Mensagem
comercial aqui atropelaria a conversa que está acontecendo no balcão.

> **Aprovada também não tem mensagem do bot.** A professora fala na hora, presencialmente.
> **Não aprovada**, quem comunica é humano, com cuidado e com retorno sugerido.

## Fechamento

Fechamento comercial não tem mensagem de bot: quem apresenta plano é o atendente,
presencialmente ou pelo card da biblioteca de uso humano.

### `fechamento_gentil` — serviço

Gatilho: a pessoa sinaliza fim — "ok", "obrigada", "👍". Enviado **uma única vez** por
conversa; novas confirmações ficam em silêncio.

```text
Imagina 😊 Fico por aqui então.

Se surgir qualquer dúvida sobre horário, turma ou valores, é só me chamar que eu te ajudo a falar com a pessoa certa. E se um dia quiser voltar, a porta fica aberta.
```

O fechamento explícito é o que elimina a sensação de conversa morta: não é silêncio, é
fim anunciado.

## Exceções

### `reencaminhar` — serviço

Gatilho: mensagem fora do roteiro, sem resposta no FAQ. Usada **uma vez** antes de
escalar.

```text
Entendi 😊 Isso quem dá a aula te explica direto. Se quiser, eu já te mostro os horários com vaga — é só me dizer.
```

### `escalonamento` — serviço

Gatilho: segunda mensagem fora do roteiro, pedido de humano, assunto sensível, mídia
ou menção a pagamento.

```text
Deixei sua conversa com a nossa equipe — te respondemos por aqui 😊 O atendimento humano funciona [HORÁRIO DE ATENDIMENTO].
```

A conversa passa para a fila com o motivo registrado e o resumo do que já foi
qualificado, e **a fila é notificada na hora** — o humano não descobre por acaso.

> Nenhuma mensagem promete prazo. "20 minutos" é valor inicial de política editável da
> escola ([ADR-023](../adr/023-sla-como-dado-do-playbook.md)) e alerta de gestão, não
> compromisso dito ao lead: promessa de tempo que não se cumpre custa mais que a espera.

### `retomada` — serviço

Gatilho: lead parou de responder no meio da qualificação, às 22h do último contato —
dentro da janela de 24h, para não exigir template.

```text
Oi! Ficou alguma dúvida? Se eu puder ajudar com algo mais, é só me dizer 😊
```

Não repete a pergunta da abertura. O gatilho cobre **qualquer** ponto em que a conversa parou —
inclusive depois da idade —, e um texto fixo que pergunta o que a `boas_vindas` já perguntou faz o
lead achar que o sistema não estava prestando atenção. Oferecer ajuda serve a todos os casos sem
saber onde a conversa parou; quando a qualificação tiver progresso, a retomada pode voltar a
perguntar — a **próxima** pendente, nunca a primeira.

### FAQ

Respostas fixas, aprovadas pela escola. Nunca geradas por IA.

#### `faq_duracao` — serviço

```text
Cada aula dura [DURAÇÃO]. A aula experimental tem a mesma duração de uma aula normal 😊
```

#### `faq_vestimenta` — serviço

```text
[ORIENTAÇÃO DE VESTIMENTA PARA A PRIMEIRA AULA]. Se quiser, traga uma garrafinha de água.
```

#### `faq_estacionamento` — serviço

```text
[INFORMAÇÃO DE ESTACIONAMENTO].
```

#### `faq_pagamento` — serviço

```text
Aceitamos [FORMAS DE PAGAMENTO]. Os valores e as condições a gente apresenta na aula experimental, junto com o plano que combina com a turma 😊
```

Nunca citar valor exato, desconto ou condição especial nesta resposta.

### `preco` — serviço

Gatilho: pergunta de preço durante a qualificação.

```text
Boa pergunta, [NOME]! As turmas de [MODALIDADE] ficam entre [FAIXA DE PREÇO], dependendo da frequência e do plano.

Na aula experimental eu te mostro o que cabe no horário, com o valor fechado.

Quer que eu reserve um horário?
```

Nunca enviar tabela de preços na qualificação. Nunca prometer desconto.

### `localizacao` — serviço

Gatilho: pergunta de endereço.

```text
Ficamos em [ENDEREÇO]. [COMO CHEGAR / PORTARIA].

Vou te mandar a localização aqui para facilitar 😊 Se quiser, já reservo uma aula experimental gratuita para você conhecer o espaço e a equipe.

[botão: Ver no mapa]
```

Enviar o pin de localização logo em seguida.

### `faixa_inexistente` — serviço

Gatilho: não existe turma para a idade/modalidade — diferente de turma lotada.

```text
[NOME], no momento não temos turma de [MODALIDADE] para [IDADE] anos.

Posso anotar o interesse de [NOME DO ALUNO] e te avisar assim que abrirmos uma turma para essa idade?
```

Sem prazo, sem posição na fila.

### `sem_vaga` — serviço

Gatilho: nenhuma turma compatível com vaga. Registra interesse com motivo `sem_vaga`.

```text
[NOME], no momento as turmas de [MODALIDADE] para [IDADE] anos estão completas 😔

Posso anotar o interesse de [NOME DO ALUNO] e te avisar assim que abrir uma vaga?
```

Não prometer prazo nem posição na fila. Após o ok, confirmar o registro e dizer que a
escola entra em contato.

### `abaixo_da_idade_minima` — serviço

Gatilho: idade informada menor que 3 anos.

```text
O ideal para começar com a nossa metodologia é ter 3 anos completos.

Me conta a data de nascimento? A gente faz questão de começar essa vida na dança com um presente nosso no dia do aniversário 🎁
```

Registrar data de nascimento e criar o job de aniversário (ver
[regras de negócio](./regras.md#aula-presente-de-aniversário)).

### `aniversario` — **marketing** (template)

Gatilho: data de nascimento do interessado abaixo da idade mínima.

```text
Parabéns, [NOME]! 🎉

Queremos celebrar com você: neste mês, a aula experimental de Ballet ou Jazz é o nosso presente.

É só responder esta mensagem que a gente combina o dia e o horário. Feliz aniversário!
```

## Follow-up

Cadência para o lead que **compareceu** e não matriculou. `t0` é o momento em que o
atendente encerra o fechamento sem matrícula.

| Momento | Mensagem | Categoria |
| --- | --- | --- |
| `t0` | `pergunta_objecao` — botões com valor, horário, distância, timidez | serviço |
| `t0`, no mesmo minuto | `objecao_*` — resposta à objeção declarada | serviço |
| **20h após a última mensagem do lead** | `followup_24h` — retomada | serviço, e só com janela aberta |
| `t0 + 4d` | `followup_valor` — diferencial da escola | marketing |
| `t0 + 7d` | `followup_7d` — último convite, porta aberta | marketing |
| depois | `perdido` com motivo | — |

**Não existe contato no 3º dia.** A objeção é respondida quando aparece; repetir o mesmo
texto dias depois é proibido, e sem objeção não há o que dizer. O passo de 3 dias
sobreviveria sem função.

**A categoria é do envio, não do texto.** O mesmo script é `serviço` se sair dentro da
janela de 24h (sem custo, sem template) e `marketing` se sair depois dela (template
aprovado, pago). A resposta de objeção sai na hora, então é grátis.

Regras:

1. **A cadência tem um toque de valor.** Toda sequência inclui uma mensagem que fala
da escola, não só do problema do lead — sem ela, a cadência vira cobrança.
2. **Mensagem agendada não afirma fato volátil.** Vaga, preço e lotação mudam em
   minutos; a cadência pergunta ("quer que eu veja a vaga?") em vez de garantir.
   Mensagem transacional (confirmação, lembretes) pode citar data, endereço e turma,
   porque vêm do próprio agendamento.
3. O `24h` sai **20h depois da última mensagem do lead**, não do `t0`. A janela conta
   do que o lead escreveu; se ela já estiver fechada, a retomada **não sai** e não abre
   pendência — o 7º dia cobre. Sem janela, cutucada vira template pago sem retorno.
4. **Um script por objeção, uma vez por conversa.** Se ela mudar de objeção, o script da
   nova objeção é enviado — o da anterior não se repete.
5. **Se ela insistir na mesma objeção**, ou pedir desconto, o bot **escala**: repetir não
   convence, e quem tem margem para negociar é a escola.
6. **Resposta do lead cancela só etapa reativa**: retomada de 20h e reenvio de objeção.
   O toque de valor (4d) e o convite final (7d) permanecem, com o 7º dia reancorado no
   maior entre `t0 + 7d` e **3 dias após a última interação**. Matrícula, opt-out ou pedido
   de humano cancelam a cadência inteira.
7. Nenhuma mensagem desta cadência oferece segunda aula experimental gratuita nem
   promete vaga reservada — o sistema não cumpre nenhuma das duas.
8. **O bot nunca cita valor**, nem depois da aula. Faixa de preço na qualificação;
   valor fechado e condições só pelo card do atendente, na biblioteca de uso humano.

### `pergunta_objecao` — serviço

Gatilho: lead disse que não vai fechar — inclusive "vou pensar" — antes ou depois do
`t0`. Pergunta fechada, para a objeção existir como dado, não como texto livre que só a
IA interpreta.

```text
Quero te ajudar do jeito certo, [NOME]: o que pesou mais?

1) O valor
2) O horário
3) A distância até a escola
4) A timidez com a ideia
```

Se a objeção aparecer solta antes disso ("achei caro"), o classificador interpreta
([ADR-009](../adr/009-bot-deterministico-com-ia-de-apoio.md)) e a pergunta é pulada.

### `followup_24h` — serviço

Gatilho: 20h após a **última mensagem do lead**, e apenas com a janela de 24h aberta.
Fechada, não envia nem abre pendência.

```text
Oi, [NOME]! Passando para saber se ficou alguma dúvida depois da aula de [NOME DO ALUNO] 😊

Se quiser, eu vejo a vaga e os horários disponíveis.
```

### `objecao_preco` — serviço

```text
[NOME], sobre o valor: o que a gente viu na aula continua valendo.

Se o investimento for o ponto agora, eu levo seu caso para a direção — ela te responde com o que existir.
```

Vale a **regra 5** ([`regras.md`](./regras.md#voz-e-variantes)): o bot dá a **faixa** e **encaminha**; o
resto do preço é do humano. Esta mensagem não pede orçamento — acolhe e leva o caso à direção.

### `objecao_horario` — serviço

```text
[NOME], você comentou que o horário era difícil. Consigo procurar outra turma da mesma modalidade e do mesmo nível, em outro dia ou horário.

Quer que eu veja quais estão com vaga?
```

### `objecao_timidez` — serviço

```text
[NOME], é muito comum a primeira aula dar um frio na barriga 😊

A turma da idade de [NOME DO ALUNO] tem acompanhamento de perto nas primeiras semanas. Se quiser, eu aviso a professora para receber [NOME DO ALUNO] com atenção especial no primeiro dia de aula.

Quer que eu veja a matrícula?
```

### `objecao_transporte` — serviço

```text
[NOME], sobre chegar até a escola: ficamos em [ENDEREÇO], e [COMO CHEGAR / PORTARIA]. [INFORMAÇÃO DE ESTACIONAMENTO].

Se o deslocamento for o problema, me conta de onde você vem que eu vejo o melhor caminho e os horários que facilitam.
```

### `followup_valor` — marketing

Gatilho: 4 dias após o `t0`. É o único toque da cadência que fala **da escola**, não do
problema do lead.

```text
[NOME], queria te contar uma coisa que nem todo mundo sabe: [DIFERENCIAL].

Se fizer sentido para [NOME DO ALUNO], eu vejo a vaga e os horários para vocês.
```

`[DIFERENCIAL]` é conteúdo da escola — turma pequena, professora com formação X, espaço
no clube, apresentação anual. Nunca inventar prova social nem escassez.

### `followup_7d` — marketing

```text
[NOME], não quero te deixar sem retorno: se ainda quiser ver a vaga e as condições, é só responder que eu vejo.

Se não for o momento, encerro por aqui — e a porta fica aberta para quando quiser voltar.
```

## Opt-out

Opt-out tem dois níveis. Palavra de descadastro é processada automaticamente para
qualquer papel, inclusive aluno matriculado.

### `opt_out_total` — serviço

Gatilho: `SAIR`, `PARAR` ou `CANCELAR`.

```text
Pronto, [NOME]: não vou mais enviar mensagens por aqui. Se um dia quiser voltar, é só me chamar 😊
```

Encerra a conversa, marca opt-out total com evidência e cancela todos os follow-ups
pendentes, inclusive lembretes e o de aniversário.

### `opt_out_marketing` — serviço

Gatilho: `SEM OFERTAS` ou `NÃO QUERO OFERTAS`.

```text
Entendido, [NOME]! Não envio mais ofertas por aqui.

Continuo mandando apenas o lembrete da aula quando houver uma marcada. Se preferir não receber nada, é só responder SAIR.
```

## Versões template (fora da janela de 24h)

Quando o agendamento acontece sem o lead ter escrito agora — **atendente agenda
manualmente**, **reoferta após falta** ou **retry de uma confirmação que falhou** — não
existe mensagem livre. Sem template, o agendamento fica sem comunicação.

| Mensagem | Forma livre | Forma template |
| --- | --- | --- |
| Confirmação | `confirmacao` + pin | `confirmacao_template` (utility) |
| Reagendamento | `reagendamento_apos_falta` | `reagendamento_template` (utility) |

Template não aceita pin e não é editável. Leva as variáveis na ordem aprovada e o botão
de URL "Ver no mapa" quando fizer sentido.

### `confirmacao_template` — **utility** (template)

```text
Olá, [NOME]! Sua aula experimental está confirmada para [DATA E HORA], aqui na escola.

Se precisar remarcar, é só responder esta mensagem.

[botão: Ver no mapa]
```

### `reagendamento_template` — **utility** (template)

```text
Olá, [NOME]! Sentimos sua falta na aula de [DIA].

Quer remarcar? Responda com o dia e o horário que funcionam melhor que a gente vê a vaga.
```

Sem prometer data ou vaga na aprovação do template: o valor sai no envio e o texto
apenas pergunta.

## Variantes para 12 anos ou mais (adolescente e adulto)

Escolhidas pela idade do aluno, não pelo texto. O tom de criança constrange quem tem 14.
E elas servem a **12 anos ou mais**, o que inclui o adulto: quem tem 30 não tem responsável
para "ficar por aqui" nem para cuidar do valor. A cópia fala com **quem vai fazer a aula**;
o responsável só entra quando existe. (O `_teen` no nome é herança: as três servem de 12 a 99.)

### `confirmacao_teen` — serviço

```text
Perfeito, [NOME]! Sua aula está marcada para [DATA E HORA], aqui na escola.

Endereço: [ENDEREÇO]. [COMO CHEGAR / PORTARIA].

Se quiser, venha com quem te acompanha — ou venha só você, também dá. Chega com 10 minutos de antecedência e traz água.
```

### `objecao_timidez_teen` — serviço

```text
[NOME], é normal sentir insegurança na primeira aula — quase todo mundo sente.

A turma [TURMA] é de [IDADE] anos e a professora acompanha de perto. Quer que eu avise antes que é sua primeira aula?
```

### `objecao_preco_teen` — serviço

```text
[NOME], sobre o valor: o que a gente viu na aula continua valendo.

Se quem cuida disso não for você, me diga que eu falo com essa pessoa — assim você não precisa resolver isso sozinha(o).
```

A mesma **regra 5** ([`regras.md`](./regras.md#voz-e-variantes)): a faixa vale para o adolescente, e a
`_teen` só encaminha quem decide o valor — quem paga decide, e o menor não contrata.

## Variantes para quando o aluno fala por si

Escolhidas pela **relação**, não pelo texto e não pela idade: quem escreve é quem dança — o
adolescente e o adulto que falam por si —, ou é outra pessoa falando pela criança. É a coluna
`quem_escreve` do lead (`aluno`, `responsavel`, ou nula), e quem **escolhe** entre as duas
mensagens é o motor, que ainda não existe; nesta fatia a cópia o lê, e **nada** escolhe por
ele. Enquanto for nula — a entrada ainda não respondeu *"se for para você, é só dizer"* —, a
cópia **não colapsa** os nomes, e a mensagem que sai é a de hoje.

**A chave de hoje fica com o responsável, e a variante é a chave nova (`_aluno`).** Três
motivos:

1. **O responsável é a maioria.** O roteiro é feito para ele: a `boas_vindas` pergunta a idade
   de quem dança, a avaliação de adaptação é de 3 a 5 anos, o aniversário é abaixo de 3. A
   chave estável acompanha o caso comum, e a variante aparece só no caso que a escola vê menos.
2. **A chave é o nome do template** ([ADR-025](../adr/025-o-produto-submete-os-templates.md)).
   Renomear a mensagem de hoje obrigaria a submeter **de novo**, à Meta, o que já está aprovado;
   a variante nasce como template novo, e o que existe não se mexe.
3. **É o desenho que o `_teen` já seguiu**: a mensagem de hoje é a base, e a variante é chave
   nova ao lado dela, com o nome do momento no sufixo.

`_aluno` vale só onde **não** há variante `_teen`. As três que a têm
(`confirmacao_teen`, `objecao_timidez_teen`, `objecao_preco_teen`) saem por **idade** — de 12
anos ou mais —, e já falam com quem vai fazer a aula; e é justamente essa a idade de quem fala
por si. Duplicar em `_aluno` o que o `_teen` já diz seria a mesma fala com dois nomes.

Como a chave é o nome do template, a variante de `utility` e de `marketing` é **template novo**
a submeter: as de `lembrete_d_menos_1`, `followup_valor` e `retorno_6_meses` precisam de
aprovação, como as de hoje.

### `lembrete_d_menos_1_aluno` — **utility** (template)

Gatilho: a véspera da aula, às 18h, quando quem escreve é o aluno.

```text
Oi, [NOME]! Amanhã é a sua aula experimental, às [HORÁRIO], aqui na escola.

Endereço: [ENDEREÇO]

Roupa confortável e chegar 10 minutos antes já ajudam bastante. Qualquer imprevisto, me avisa por aqui 😊

[botão: Ver no mapa]
```

### `reagendamento_apos_falta_aluno` — serviço

Gatilho: bot, 48h depois de o atendente marcar `faltou`, quando quem escreve é o aluno. Enviada
**uma única vez**.

```text
Oi, [NOME]! Sentimos sua falta ontem na aula de [DIA].

Aconteceu algo que a gente possa ajudar? Se quiser remarcar, me diz o dia e o horário que funcionam melhor que eu vejo a vaga na turma de [MODALIDADE].

É só me responder por aqui 😊
```

### `pos_aula_aluno` — serviço

Gatilho: bot, **2h depois da aula**, quando quem escreve é o aluno — as mesmas condições da
`pos_aula`: só com a janela de 24h aberta, e sem pendência se ela estiver fechada.

```text
Foi ótimo ter você aqui hoje 😊

Que bom que você veio conhecer a nossa escola.

Qualquer dúvida sobre turma, horário ou valores, é só me chamar por aqui — quem cuida disso é a nossa equipe, e eu te ajudo a falar com a pessoa certa.
```

### `faixa_inexistente_aluno` — serviço

Gatilho: não existe turma para a idade/modalidade, e quem escreve é o aluno.

```text
[NOME], no momento não temos turma de [MODALIDADE] para [IDADE] anos.

Posso anotar o seu interesse e te avisar assim que abrirmos uma turma para essa idade?
```

### `sem_vaga_aluno` — serviço

Gatilho: nenhuma turma compatível com vaga, e quem escreve é o aluno. Registra interesse com
motivo `sem_vaga`.

```text
[NOME], no momento as turmas de [MODALIDADE] para [IDADE] anos estão completas 😔

Posso anotar o seu interesse e te avisar assim que abrir uma vaga?
```

### `followup_24h_aluno` — serviço

Gatilho: 20h após a **última mensagem do lead**, com a janela de 24h aberta e quem escreve sendo
o aluno.

```text
Oi, [NOME]! Passando para saber se ficou alguma dúvida depois da sua aula 😊

Se quiser, eu vejo a vaga e os horários disponíveis.
```

### `followup_valor_aluno` — marketing

Gatilho: 4 dias após o `t0`, quando quem escreve é o aluno.

```text
[NOME], queria te contar uma coisa que nem todo mundo sabe: [DIFERENCIAL].

Se fizer sentido para você, eu vejo a vaga e os horários.
```

### `retorno_6_meses_aluno` — **utility** (template)

Gatilho: a mesma pendência de retorno vencida (`retorno_em`), quando quem escreve é o aluno.
**Sempre fora da janela de 24h**, e é da **equipe**, como a `retorno_6_meses`: o bot não a envia.

```text
Oi, [NOME]! Aqui é [ATENDENTE], da nossa escola 😊

Quando você fez aula com a gente, combinamos de conversar de novo em [MÊS] — chegou a hora!

Você está com [IDADE] anos agora. Quer marcar uma nova aula ou já falar de matrícula?
```

## Uso humano (enviadas pelo atendente, não pelo bot)

Estes textos existem para o atendente enviar da inbox, pela biblioteca de mensagens
aprovadas. O bot **nunca** os envia.

### `nao_aprovada` — uso humano

Gatilho: avaliação de adaptação não aprovada. Enviada pelo atendente, de preferência
no mesmo dia.

```text
[NOME], agradecemos por trazer [NOME DO ALUNO] hoje 💛

Nesta idade a gente observa muito a adaptação: se a criança já consegue acompanhar os comandos e a rotina da turma. Hoje ainda está nesse processo, e isso é comum — não é um problema.

Nossa sugestão é tentar de novo em [MÊS]. Quer que eu te avise quando chegar a data?
```

Sem diagnóstico, sem rótulo de comportamento, sem prazo prometido além do combinado.

### `retorno_6_meses` — uso humano

Gatilho: pendência de retorno vencida (`retorno_em`). **Sempre fora da janela de 24h**,
então sai como template exato, não como texto livre.

```text
Oi, [NOME]! Aqui é [ATENDENTE], da nossa escola 😊

Quando [NOME DO ALUNO] fez aula com a gente, combinamos de conversar de novo em [MÊS] — chegou a hora!

[NOME DO ALUNO] está com [IDADE] anos agora. Quer marcar uma nova aula ou já falar de matrícula?
```

Se a idade já saiu da faixa de avaliação, o caminho é matrícula direta: trocar "nova
aula" por "matrícula".

## O que falta neste arquivo

- Nada pendente de texto. Novas mensagens exigem decisão registrada antes de entrar
  aqui.
