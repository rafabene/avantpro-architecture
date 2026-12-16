# ADR-013: Fronteira com o SisDança e integração fora do v1

## Status

Proposta

Data: 2026-12-16

## Contexto

A escola já usa o **SisDança** para gestão e cobrança: ficha do aluno com responsável
financeiro, matrícula contada por vínculo aluno-turma, cobrança recorrente (Asaas),
Pix, boleto, nota fiscal, área do aluno, apps, agenda de aulas experimentais, CRM de
interessados e um assistente que envia cobranças e comunicados pelo WhatsApp.

Isso se sobrepõe parcialmente ao Prospecta. Sem fronteira explícita, os dois viram
sistemas concorrentes de cadastro, com dados divergentes e mensagens duplicadas para a
mesma família.

Sobre integração técnica, o que se sabe publicamente:

- não há API nem documentação para desenvolvedor publicada;
- o fornecedor declara que "o Sisdança é uma plataforma não customizável";
- as integrações anunciadas (Asaas, Clicksign) são de cobrança e assinatura, não de
  entrada de dados de terceiros.

## Alternativas consideradas

1. **Integrar já no v1.** Melhor experiência e dados únicos, mas depende de API que
   não está documentada publicamente e de um parceiro que se declara não customizável.
   Risco alto de retrabalho.
2. **Não definir fronteira e digitar nos dois.** É o cenário mais provável se nada for
   decidido: divergência silenciosa e marketing para quem já é aluno.
3. **Fronteira explícita, integração depois.** Cada sistema com um dono claro, com
   caminho de integração priorizado e controles manuais no intervalo.

## Decisão

**Fronteira na matrícula**, e nenhuma integração automática no v1.

| Dono | O quê |
| --- | --- |
| **Prospecta** | contato, lead, qualificação, agendamento experimental, comparecimento, follow-up, objeção |
| **SisDança** | matrícula, ficha do aluno, turma oficial, financeiro, nota fiscal, contrato |

Ao matricular: o Prospecta encerra o processo ([ADR-010](./010-roteamento-por-papel.md))
e a partir daí quem fala com a família é a escola, pelo SisDança.

Pontos de integração futura, em ordem de valor:

1. **Consulta "é aluno?"** — hoje o papel é derivado de `Lead.stage`, o que erra se
   alguém marcar errado. Consultar a base real de matrícula elimina o pior risco da
   ADR-010.
2. **Envio da matrícula** — evita digitação dupla de aluno, responsável e telefone.
3. **Turmas e vagas** — se o SisDança for dono da turma oficial, a oferta passa a
   consultar ele em vez de manter um cadastro paralelo.
4. **Opt-out compartilhado** — obrigatório antes de os dois sistemas enviarem mensagem
   pelo mesmo número.

Restrição técnica que vale registrar: **um número de WhatsApp pertence a uma única
conta e um único webhook**. Se o assistente do SisDança usa o mesmo número previsto
para o Prospecta, os dois não podem receber as mesmas mensagens — e a janela de 24h e
o opt-out passam a ser disputados por dois remetentes.

## Consequências

- No v1, turmas são cadastradas no Prospecta a partir de exportação manual, e a
  matrícula é digitada nos dois sistemas. É feio, e é honesto.
- A divergência é o risco real: aluno matriculado no SisDança com lead ativo aqui
  recebe marketing. Enquanto não há integração, a mitigação é **reconciliação semanal**
  da base de matriculados contra os leads ativos (ver `negocio/regras.md`).
- Nenhuma linha de código de integração é escrita antes de existir resposta do
  fornecedor sobre API, webhook e uso compartilhado do número.
- **Gatilho de revisão**: fornecedor confirmar API ou webhook; uso do mesmo número
  pelos dois sistemas; ou volume de digitação dupla que passe a gerar erro visível.
