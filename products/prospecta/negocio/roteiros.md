# Prospecta — Roteiros de mensagem

Copy do playbook, com **marcadores** no lugar de dados do cliente. Nome da escola,
endereço, valores e horários reais vivem no banco, editados pela escola; aqui fica o
que se diz e por quê.

Marcadores: `[ESCOLA]` · `[NOME]` · `[IDADE]` · `[MODALIDADE]` · `[DIAS E HORÁRIOS]` ·
`[ENDEREÇO]` · `[DATA E HORA]` · `[FAIXA DE PREÇO]` · `[LINK]` · `[PLANO]`.

Regra de categoria: `serviço` só vale dentro da janela de 24h; `utility` e `marketing`
exigem template aprovado na Meta ([ADR-001](../adr/001-whatsapp-cloud-api.md)).

## Entrada

### `boas_vindas` — serviço

Gatilho: primeira mensagem, palavra-chave ou anúncio.

```text
Olá! 😊 Obrigado por falar com a [ESCOLA].

Oferecemos Ballet e Jazz para várias idades.

Para eu te ajudar a encontrar a turma certa, preciso de 3 informações: idade de quem vai dançar, qual modalidade interessa (Ballet ou Jazz) e se a pessoa já fez aula antes. Pode me contar?
```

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
Que bom te ver por aqui de novo, [NOME]! Já vi que vocês fizeram aula com a gente antes 😊

Já chamei alguém da equipe para continuar de onde paramos.
```

## Qualificação

### `q_horario` — serviço

Gatilho: depois da idade, modalidade e experiência.

```text
Perfeito, [NOME]! Para a idade de [IDADE] temos estas opções de [MODALIDADE]:

1) [DIA E HORÁRIO 1]
2) [DIA E HORÁRIO 2]

Qual funciona melhor? A aula experimental é gratuita e você conhece a professora e o espaço no mesmo dia.
```

Pergunta fechada, com botão ou lista. Nunca "quais horários servem para você?".

## Agendamento

### `confirmacao` — serviço

Gatilho: escolha do horário, com vaga reservada.

```text
Perfeito, [NOME]! Sua aula experimental está marcada para [DATA E HORA], na [ESCOLA].

Endereço: [ENDEREÇO]

Pode chegar com 10 minutos de antecedência, com roupa confortável. Se precisar remarcar, é só me avisar por aqui. Até lá! 😊
```

### `lembrete_d_menos_1` — **utility** (template)

Gatilho: véspera da aula, 18h no fuso da escola.

```text
Oi, [NOME]! Amanhã é a aula experimental de [NOME DO ALUNO], às [HORÁRIO], na [ESCOLA].

Endereço: [ENDEREÇO]

Roupa confortável e chegar 10 minutos antes já ajudam bastante. Qualquer imprevisto, me avisa por aqui 😊
```

### `lembrete_d_0` — **utility** (template)

Gatilho: dia da aula, 8h.

```text
Bom dia, [NOME]! Hoje é o dia da aula experimental, às [HORÁRIO].

A [ESCOLA] fica em [ENDEREÇO]. Leve água e venha com roupa confortável — a aula dura cerca de [DURAÇÃO].

Te esperamos! 😊
```

### `reagendamento_apos_falta` — serviço

Gatilho: atendente marca `faltou`. Enviada 48h depois, **uma única vez**.

```text
Oi, [NOME]! Sentimos a falta de [NOME DO ALUNO] na aula de [DIA].

Aconteceu algo que a gente possa ajudar? Se quiser, consigo uma nova data — [DIA E HORÁRIO 1] ou [DIA E HORÁRIO 2], com vaga na turma de [MODALIDADE].

É só me dizer qual prefere 😊
```

Se não houver resposta à reoferta, o lead vai para `perdido` por no-show, sem nova
tentativa.

## Pós-aula

### `pos_aula` — serviço

Gatilho: atendente registra avaliação.

```text
Foi ótimo receber [NOME DO ALUNO] hoje! 😊

Pelo que a professora avaliou, a turma ideal é [TURMA], de [MODALIDADE], [DIA E HORÁRIO], no nível [NÍVEL].

Vou te mostrar as opções de plano para essa turma. Posso?
```

## Fechamento

### `card_planos` — serviço, sob demanda do atendente

Gatilho: atendente pede o card na inbox. Dentro da janela de 24h.

```text
[NOME], estas são as opções para a turma [TURMA]:

• [PLANO 1] — [VALOR E CONDIÇÃO]
• [PLANO 2] — [VALOR E CONDIÇÃO]  ← recomendado para o objetivo dela
• [PLANO 3] — [VALOR E CONDIÇÃO]

A matrícula na turma [TURMA] garante a vaga. Quer que eu já reserve?
```

Máximo 3 planos, exatamente 1 em destaque. Quarto plano não é enviado.

## Exceções

### `reencaminhar` — serviço

Gatilho: mensagem fora do roteiro, sem resposta no FAQ. Usada **uma vez** antes de
escalar.

```text
Boa pergunta! Isso a professora te explica direto na aula. Para eu já reservar: qual desses dois horários funciona melhor, [HORÁRIO 1] ou [HORÁRIO 2]?
```

### `escalonamento` — serviço

Gatilho: segunda mensagem fora do roteiro, pedido de humano, assunto sensível, mídia
ou menção a pagamento.

```text
Já chamei alguém da nossa equipe para te responder por aqui 😊 O atendimento humano funciona [HORÁRIO DE ATENDIMENTO].
```

A conversa passa para a fila com o motivo registrado e o resumo do que já foi
qualificado.

### `retomada` — serviço

Gatilho: lead parou de responder no meio da qualificação, às 22h do último contato —
dentro da janela de 24h, para não exigir template.

```text
Oi, [NOME]! Fiquei com uma dúvida: você quer que eu reserve a aula experimental para [NOME DO ALUNO]?

Se preferir, me diz só a idade que eu vejo as turmas com vaga 😊
```

### FAQ

Respostas fixas, aprovadas pela escola. Nunca geradas por IA.

#### `faq_duracao` — serviço

```text
Cada aula dura cerca de [DURAÇÃO]. A aula experimental tem a mesma duração de uma aula normal 😊
```

#### `faq_vestimenta` — serviço

```text
Para a primeira aula, roupa confortável já basta — não precisa sapatilha nem collant para experimentar. Se quiser, traga uma garrafinha de água.
```

#### `faq_estacionamento` — serviço

```text
[INFORMAÇÃO DE ESTACIONAMENTO E ACESSO].
```

#### `faq_pagamento` — serviço

```text
Aceitamos [FORMAS DE PAGAMENTO]. Os valores e as condições a gente apresenta na aula experimental, junto com o plano que combina com a turma dela 😊
```

Nunca citar valor exato, desconto ou condição especial nesta resposta.

### `preco` — serviço

Gatilho: pergunta de preço durante a qualificação.

```text
Boa pergunta, [NOME]! Os valores variam conforme o plano e a frequência, e começam em [FAIXA DE PREÇO].

O jeito mais justo de te mostrar isso é na aula experimental gratuita, quando a professora já indica a turma certa para a idade de [IDADE]. Depois disso eu te apresento as opções com valores fechados.

Vamos marcar?
```

Nunca enviar tabela de preços na qualificação. Nunca prometer desconto.

### `localizacao` — serviço

Gatilho: pergunta de endereço.

```text
A [ESCOLA] fica em [ENDEREÇO].

Vou te mandar a localização aqui para facilitar 😊 Se quiser, já reservo uma aula experimental gratuita para você conhecer o espaço e a professora.
```

Enviar o pin de localização logo em seguida.

### `sem_vaga` — serviço

Gatilho: nenhuma turma compatível com vaga. Registra interesse com motivo `sem_vaga`.

```text
[NOME], no momento as turmas de [MODALIDADE] para [IDADE] anos estão completas 😔

Posso registrar o interesse de [NOME DO ALUNO] e avisar assim que abrir uma vaga? É só eu ter seu ok.
```

Não prometer prazo nem posição na fila. Após o ok, confirmar o registro e dizer que a
escola entra em contato.

### `abaixo_da_idade_minima` — serviço

Gatilho: idade informada menor que 3 anos.

```text
O ideal para começar com a nossa metodologia é ter 3 anos completos.

Me conta a data de aniversário dela? A gente faz questão de começar essa vida de bailarina com um presente nosso no dia do aniversário 🎁
```

Registrar data de nascimento e criar o job de aniversário (ver
[regras de negócio](./regras.md#aula-presente-de-aniversário)).

### `aniversario` — **marketing** (template)

Gatilho: data de nascimento do interessado abaixo da idade mínima.

```text
Parabéns, [NOME]! 🎉

A [ESCOLA] quer celebrar com você: neste mês, a aula experimental de Ballet ou Jazz é o nosso presente.

É só responder esta mensagem que a gente combina o dia e o horário. Feliz aniversário!
```

## Follow-up

Cadência para o lead que **compareceu** e não matriculou. `t0` é o momento em que o
atendente encerra o fechamento sem matrícula.

| Momento | Mensagem | Categoria |
| --- | --- | --- |
| `t0` | `pergunta_objecao` — botões com valor, horário, distância, timidez | serviço |
| `t0`, no mesmo minuto | `objecao_*` — resposta à objeção declarada | serviço |
| `t0 + 20h` | `followup_24h` — retomada | serviço (dentro da janela) |
| `t0 + 7d` | `followup_7d` — despedida | marketing |
| depois | `perdido` com motivo | — |

**Não existe contato no 3º dia.** A objeção é respondida quando aparece; repetir o mesmo
texto dias depois é proibido, e sem objeção não há o que dizer. O passo de 3 dias
sobreviveria sem função.

**A categoria é do envio, não do texto.** O mesmo script é `serviço` se sair dentro da
janela de 24h (sem custo, sem template) e `marketing` se sair depois dela (template
aprovado, pago). A resposta de objeção sai na hora, então é grátis.

Regras:

1. O `24h` sai em **20h** de propósito: a janela fecha 24h depois da última mensagem do
   lead, e enviar no limite transformaria um serviço gratuito em template pago.
2. **Um script por objeção, uma vez por conversa.** Se ela mudar de objeção, o script da
   nova objeção é enviado — o da anterior não se repete.
3. **Se ela insistir na mesma objeção**, ou pedir desconto, o bot **escala**: repetir não
   convence, e quem tem margem para negociar é a escola.
4. **Resposta do lead cancela apenas a etapa seguinte**, não a cadência. O 7º dia
   permanece e é reancorado: sai no maior entre `t0 + 7d` e **3 dias após a última
   interação**. Matrícula, opt-out ou pedido de humano cancelam a cadência inteira.
5. Nenhuma mensagem desta cadência oferece segunda aula experimental gratuita nem
   promete vaga reservada — o sistema não cumpre nenhuma das duas.
6. Depois da aula, o bot pode citar o plano recomendado e o valor apresentado no
   fechamento; na qualificação, nunca.

### `pergunta_objecao` — serviço

Gatilho: lead disse que não vai fechar. Pergunta fechada, para a objeção existir como
dado — não como texto livre que só a IA interpreta.

```text
Entendi, [NOME]! Para eu não ficar insistindo no que não faz sentido: o que pesou mais?

1) O valor
2) O horário
3) A distância até a escola
4) Ela ainda está tímida com a ideia
```

Se a objeção aparecer solta antes disso ("achei caro"), o classificador interpreta
([ADR-009](../adr/009-bot-deterministico-com-ia-de-apoio.md)) e a pergunta é pulada.

### `followup_24h` — serviço (marketing se fora da janela)

```text
Oi, [NOME]! Passando para saber se ficou alguma dúvida depois da aula de [NOME DO ALUNO] 😊

A vaga na turma [TURMA] continua aberta. Quer que eu separe para vocês?
```

### `objecao_preco` — serviço

```text
[NOME], sobre o valor: o plano [PLANO] sai [VALOR E CONDIÇÃO], e é o que a maioria das famílias da turma [TURMA] escolhe.

Se o investimento for o ponto agora, me conta o que caberia no orçamento de vocês. Condição especial quem decide é a escola, então eu levo sua situação para ela e te respondo com o que existir.
```

### `objecao_horario` — serviço

```text
[NOME], você comentou que o horário era difícil. Abriu vaga na turma [DIA E HORÁRIO], mesma modalidade e mesmo nível da aula que [NOME DO ALUNO] fez.

Quer que eu veja a matrícula nela? A aula experimental continua sendo a mesma que já aconteceu — o que muda é o horário da turma.
```

### `objecao_timidez` — serviço

```text
[NOME], é muito comum a primeira aula dar um frio na barriga 😊

A turma [TURMA] é de [IDADE] anos e a professora acompanha de perto nas primeiras
semanas. Se quiser, eu aviso a professora para receber [NOME DO ALUNO] com atenção
especial no primeiro dia de aula.

Quer que eu veja a matrícula?
```

### `objecao_transporte` — serviço

```text
[NOME], sobre chegar até a escola: [ESCOLA] fica em [ENDEREÇO], e [INFORMAÇÃO DE ACESSO/ESTACIONAMENTO].

Se o deslocamento for o problema, me conta de onde vocês vêm que eu vejo o melhor caminho e os horários que facilitam.
```

### `followup_7d` — marketing

```text
[NOME], última mensagem minha por aqui para não incomodar 🙏

A vaga de [NOME DO ALUNO] na turma [TURMA] continua aberta enquanto houver lugar. Se fizer sentido, é só responder. Se não for o momento, também está tudo bem — e você pode voltar quando quiser.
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

## O que falta neste arquivo

- Texto de boas-vindas para quem chega por anúncio específico (campanha de Reels).
