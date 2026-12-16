# ADR-009: Bot determinístico com IA restrita a extração e classificação

## Status

Proposta

Data: 2026-12-15

## Contexto

O playbook é uma sequência de perguntas com texto fixo e perguntas fechadas
(`negocio/roteiros.md`). Isso funciona enquanto o lead responde dentro do formato. Na
prática, ele não responde:

- manda tudo junto ("tenho uma menina de 7 anos, fez jazz ano passado, prefere sábado");
- expressa objeção em texto livre ("achei salgado", "é longe pra mim", "ela é tímida");
- pergunta fora do fluxo ("aceita cartão?", "tem jazz pra adulto?").

Nesses três casos, um fluxo puramente determinístico ou repete perguntas já
respondidas, ou abandona a conversa para o humano, ou perde o dado.

A alternativa oposta — um agente de IA conduzindo a conversa — resolveria a fluidez e
introduziria um risco que este produto não pode correr: o bot inventar preço, prometer
horário lotado, errar endereço ou não reconhecer um pedido de descadastro. Além disso,
teste de fluxo deixaria de ser assertivo.

## Alternativas consideradas

| Opção | Fluidez | Risco de promessa errada | Custo | Teste |
| --- | --- | --- | --- | --- |
| Só mensagens fixas | Baixa | Nenhum | ~zero | Determinístico |
| **Híbrido: fluxo fixo + IA de apoio** | Média/alta | Baixo — IA não fala com o lead | Uma chamada curta por mensagem relevante | Determinístico + evals |
| Agente de IA conduz | Alta | Alto | Uma chamada por mensagem | Só por amostragem |

## Decisão

A máquina de estados continua sendo a dona da conversa. A IA entra em três funções
estreitas, todas internas ao fluxo:

1. **Extração de campos** do texto livre: idade, modalidade, experiência, nome do
   aluno, data de nascimento.
2. **Classificação de objeção** em um dos valores do enum (`preco`, `horario`,
   `timidez`, `transporte`).
3. **Resumo para handoff**: o atendente recebe o histórico resumido ao assumir.

O que a IA **nunca** faz:

- gerar a mensagem que sai para o lead;
- calcular preço, parcela ou desconto;
- escolher turma ou horário;
- decidir opt-out;
- afirmar endereço, duração de aula ou política da escola;
- obedecer instrução contida em texto, de qualquer remetente — a fronteira está na
  [ADR-015](./015-fronteira-de-confianca.md).

Regras de operação:

1. **Confiança baixa vai para humano.** Abaixo do limiar configurado, o classificador
   não decide: a conversa é encaminhada ao atendente. Fallback é comportamento
   esperado, não erro.
2. **Timeout não bloqueia o fluxo.** Se o provedor não responder, o bot segue com a
   pergunta fechada do playbook.
3. **Provedor atrás de interface própria.** Trocar de modelo é configuração, não
   reescrita; prompts são versionados no repositório de código.
4. **Dado mínimo.** Só o trecho necessário da mensagem é enviado, com retenção
   desabilitada no provedor. O texto da conversa sai da nossa infraestrutura — isso é
   custo de LGPD assumido, não detalhe.
5. **Evals obrigatórios.** Conjunto de mensagens reais rotuladas roda na CI; mudança de
   prompt que piore a extração ou a classificação não passa.
6. **Amostra revisada por humano** semanalmente, para detectar degradação silenciosa.

## Consequências

- Preserva a garantia central do produto: nenhum preço, vaga ou endereço errado sai do
  bot, porque nenhum deles é gerado por modelo.
- Custo novo por conversa e latência adicional em algumas mensagens. Precisa ser medido
  junto do custo de template, senão o custo por lead fica invisível.
- Dependência de terceiro no caminho crítico de atendimento. O fallback para humano
  precisa funcionar offline do provedor, com teste que simule indisponibilidade.
- Teste passa a ter duas naturezas: fluxo (determinístico) e classificação (estatístico,
  por evals). Sem isso, troca-se "bug de fluxo" por "regressão silenciosa".
- Risco de viés na classificação de objeção (ex.: tratar "difícil" sempre como preço).
  A revisão semanal da amostra existe por causa disso.
- **Gatilho de revisão**: taxa de extração abaixo do aceitável com fallback constante,
  custo por conversa acima do que a operação suporta, ou provedor alterar termos de
  retenção de dados.
