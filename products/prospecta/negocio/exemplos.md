# Exemplos de conversa

Cenários que servem como **critério de aceite**: cada um descreve o que a pessoa vê e o que
o sistema faz, e vira teste de integração do worker e do classificador.

`t0` é o momento em que o atendente encerra o fechamento sem matrícula. Datas fictícias.

## 1. Declara a objeção e some

| Quando | O que ela vê | O que o sistema faz |
| --- | --- | --- |
| terça 16h01 | "O que pesou mais? 1) valor 2) horário 3) distância 4) timidez" | envia pergunta, grava envio |
| terça 16h03 | toca em **valor** | grava `objecao = preco` |
| terça 16h03 | "Sobre o valor: o que a gente viu na aula continua valendo…" | responde na hora, serviço |
| quarta 12h03 | "Ficou alguma dúvida? A vaga continua aberta" | retomada 20h após a última mensagem, só com janela aberta |
| sábado 16h01 | "[NOME], queria te contar uma coisa que nem todo mundo sabe: …" | `t0 + 4d`, marketing |
| terça seguinte 16h01 | "Não quero te deixar sem retorno…" | `t0 + 7d`, marketing |

**Resultado:** `perdido` com motivo `preco`. **Custo:** 2 templates pagos.
**Testa:** resposta imediata à objeção, âncora do 20h na mensagem do lead, toque de valor, custo máximo.

## 2. Responde no segundo dia

| Quando | O que ela vê | O que o sistema faz |
| --- | --- | --- |
| terça 16h01 | pergunta da objeção | ela não toca em nada |
| quarta 12h01 | "Ficou alguma dúvida?" | retomada, serviço |
| quinta 09h20 | ela escreve: "achei caro pra gente agora" | classificador grava `preco` |
| quinta 09h20 | "Se o investimento for o ponto agora, me conta o que caberia…" | responde na hora, serviço |
| sábado 16h01 | toque de valor | `t0 + 4d`, marketing — **não** é cancelado pela resposta |
| terça seguinte | convite final | `t0 + 7d`, marketing |

**Resultado:** 2 templates pagos. **Testa:** dedupe por objeção, cancelamento de etapa
reativa (retomada de 20h) e permanência das etapas proativas (4d e 7d).

## 3. Volta no quarto dia e insiste no desconto

| Quando | O que ela vê | O que o sistema faz |
| --- | --- | --- |
| terça 16h01 | pergunta da objeção | toca em **valor**; `preco` gravado |
| terça 16h03 | resposta sobre valor | script da objeção enviado no mesmo minuto |
| sábado 10h44 | ela: "é caro mesmo, tem desconto?" | script de preço já enviado |
| sábado 10h44 | "Deixei sua conversa com a nossa equipe — te respondemos por aqui" | escala para humano, cancela o 7º dia |

**Resultado:** humano assume; cadência cancelada. **Testa:** um script por objeção, recusa em
repetir texto, escalonamento e cancelamento por posse humana.

## 4. Decide no quinto dia

| Quando | O que ela vê | O que o sistema faz |
| --- | --- | --- |
| domingo 11h02 | ela: "decidimos, quero matricular" | cancela tudo o que estava agendado |
| domingo 11h05 | card com 3 planos, 1 destacado | atendente envia da biblioteca de uso humano |
| domingo 11h09 | — | atendente registra matrícula |

**Resultado:** nenhuma mensagem depois da matrícula. **Testa:** cancelamento total por
matrícula e envio do card por humano, com autor registrado.

## 5. Ignora tudo desde o começo

| Quando | O que ela vê | O que o sistema faz |
| --- | --- | --- |
| terça 16h01 | pergunta da objeção | ignorada |
| quarta 12h01 | retomada | ignorada |
| sábado 16h01 | toque de valor | `t0 + 4d`, marketing |
| terça seguinte | convite final | `t0 + 7d`, marketing |

**Resultado:** `perdido` com motivo `nenhuma`. **Custo:** 2 templates.
**Testa:** ausência de cobrança sem motivo declarado — não existe mensagem inventando objeção.

## 6. É aluno, não lead

| Quando | O que ela vê | O que o sistema faz |
| --- | --- | --- |
| segunda 22h10 | "Recebemos sua mensagem. O atendimento humano funciona…" | roteamento por papel: aluno → humano; só o aviso de horário |

**Resultado:** bot silencia; nenhuma cadência. **Testa:** roteamento por papel e limite do
aviso de horário (ADR-010).

## Como usar

- Cada cenário vira fixture de webhook + sequência de tempo com **clock falso**.
- O que é verificável hoje é a orquestração (quem envia o quê, quando, com que categoria);
  o texto exato sai de `roteiros.md` e não deve ser duplicado no teste.
- Divergência entre este arquivo e teste é bug em um dos dois — nunca "ajuste o teste".
- **Reativa x proativa**: resposta do lead cancela etapa reativa (retomada de 20h, reenvio de
  objeção) e **preserva** as proativas (toque de valor em 4d, convite em 7d). Sem isso, quem
  responde recebe menos cadência que quem silencia.
