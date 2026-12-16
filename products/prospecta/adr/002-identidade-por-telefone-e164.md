# ADR-002: Telefone E.164 como identidade do contato

## Status

Proposta

Data: 2026-12-15

## Contexto

Toda integração de marketing e vendas morre na pergunta "este lead é a mesma pessoa
que comprou?". No Prospecta, o canal entrega um número de telefone em formato
internacional e nada mais confiável. Lead de formulário pode trazer e-mail; QR code
pode não trazer nada.

Sem uma chave definida antes do código, a deduplicação vira comparação aproximada de
nome e a base racha em duplicatas silenciosas.

## Alternativas consideradas

1. **UUID interno como chave** — bom para o banco, inútil para reconhecer o mesmo
   contato em dois payloads.
2. **E-mail como chave** — não existe em conversa iniciada por WhatsApp.
3. **Telefone E.164 como chave natural** — sempre presente em mensagem do WhatsApp,
   estável o suficiente para o v1.
4. **Identidade composta (telefone + e-mail + referral)** — correta a longo prazo,
   mas exige resolução de conflito e merge, que é produto inteiro.

## Decisão

O `Contato` tem **telefone em E.164 como chave única**, normalizado na borda (antes
de qualquer persistência). O `id` interno continua sendo UUID e é o que circula na
API; o telefone é a chave de correlação, não a chave primária.

Regras:

- Normalização obrigatória na ingestão: `+5511987654321`, sem espaços, traços ou
  nono dígito ambíguo.
- `wamid` é a chave de idempotência da mensagem; nunca inserir mensagem sem ele.
- `referral` (quando presente) é gravado no lead como origem e campanha, não como
  identidade.
- Não existe merge automático de contatos no v1. Contato com número novo é contato
  novo; unificação é operação manual registrada em auditoria.

## Consequências

- Telefone é dado pessoal e chave de busca ao mesmo tempo: precisa de índice e de
  tratamento de LGPD no mesmo lugar. Ver
  [ADR-019](./019-lgpd-retencao-e-eliminacao.md).
- Cliente que troca de número gera histórico dividido. É dívida assumida: a
  unificação é operação manual registrada em auditoria, e resolver com identidade
  composta é o próximo passo natural.
- Como o telefone é a chave, um erro de normalização (`+55` ausente) cria contato
  fantasma. Por isso a normalização é uma função única, testada, e não `strings.Trim`
  espalhado.
- **Coexistência pode omitir o telefone**: nos webhooks de coexistência a Meta usa
  `user_id` (BSUID) e o número pode vir ausente. O `Contato` guarda o BSUID como chave
  alternativa, com telefone quando disponível — nunca descartar por falta de número.
- **Gatilho de revisão**: aparecer canal sem telefone (e-mail, Instagram) ou volume de
  duplicata que torne o merge manual inviável.
