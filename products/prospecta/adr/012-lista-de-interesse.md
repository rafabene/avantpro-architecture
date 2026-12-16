# ADR-012: Lista de interesse como entidade própria

## Status

Proposta

Data: 2026-12-15

## Contexto

Quando a idade é elegível mas não existe turma compatível, o processo manda registrar
o interesse e avisar quando abrir vaga (`negocio/processo.md`). Hoje isso é apenas um
estado do funil (`lista_interesse`), sem dizer **o que** fica guardado nem como o
atendente consulta.

Sem registro estruturado, "avisar quando abrir turma" não acontece: ninguém sabe quais
crianças esperam vaga de 5 anos em Ballet, e a informação morre na conversa.

## Alternativas consideradas

1. **Reusar `Lead` com estágio `lista_interesse`.** Menos entidades, mas mistura dois
   objetos com regras opostas: lead tem cadência e follow-up; interesse não deve
   receber marketing automático, porque o opt-in é para "avisar sobre vaga".
2. **Entidade `Interesse` separada**, com filtro por faixa etária e modalidade.
3. **Nada estruturado**, só anotação livre do atendente. É o que existe hoje na
   prática, e é o que causa a perda de informação.

## Decisão

Existe a entidade `Interesse`, separada de `Lead`:

| Campo | Papel |
| --- | --- |
| `contato_id` | responsável |
| `aluno_id` | criança (nome e idade) |
| `modalidade` | Ballet ou Jazz |
| `faixa_etaria` | derivada da idade, para filtrar quando abrir turma |
| `motivo` | `faixa_inexistente`, `sem_vaga` ou `nao_apta` (avaliação de adaptação reprovada) |
| `retorno_em` | data sugerida de retorno; obrigatória quando `motivo = nao_apta` (6 meses por padrão) |
| `origem` | palavra-chave, anúncio ou orgânico |
| `criado_em`, `estado` | `ativo`, `atendido`, `descartado` |

O campo `motivo` distingue dois problemas que parecem um: **estrutural** (a escola não
atende aquela idade) e **temporário** (a turma encheu). A consulta do atendente
responde as duas perguntas separadamente, e a soma é a demanda reprimida por faixa.

Regras:

1. **Não entra no funil de conversão** e não conta nas métricas de captação.
2. **Não recebe cadência automática.** O aviso de vaga aberta é manual no v1; envio
   automático exigiria template de marketing e nova decisão.
3. **Consulta por faixa etária e modalidade** é o requisito mínimo da tela: quando a
   escola abre turma, ela filtra quem espera aquela faixa.
4. **Expira em 12 meses** sem vaga, com `estado = descartado` e motivo, para a lista não
   virar cemitério de interesse de dois anos atrás.
5. **`retorno_em` gera job interno.** Na data marcada, o sistema abre uma pendência
   para o atendente decidir se chama a família. Nenhuma mensagem sai automaticamente:
   contato com família que ouviu "ainda não" é assunto de gente.
6. **No retorno, a idade é reconferida.** Se a criança já saiu da faixa de avaliação,
   a pendência vira "matrícula direta", sem nova avaliação de adaptação.
7. **O motivo da reprovação é dado sensível**: guarda-se decisão, motivo curto e
   interno, e data de retorno. Nunca laudo, diagnóstico, rótulo de comportamento ou
   texto que apareça em relatório, mensagem ou métrica.
8. A criança abaixo de 3 anos **não** entra aqui: segue o mecanismo de aula-presente,
   com data de nascimento (ver `negocio/regras.md`).

## Consequências

- Passam a existir duas listas para a escola olhar: leads em atendimento e interesses
  esperando vaga. Sem a tela de consulta, a entidade não serve para nada — ela é o
  pré-requisito, não o extra.
- Como o aviso é manual, o valor depende de disciplina: abrir turma e esquecer de
  olhar a lista não gera erro no sistema, só oportunidade perdida. Se isso acontecer
  com frequência, o gatilho é automatizar o aviso (com o custo de template).
- Expiração em 12 meses é política arbitrária e precisa de revisão quando houver dado
  real de tempo de espera por faixa.
- **Gatilho de revisão**: necessidade de aviso automático, ou lista passando de algumas
  dezenas de interesses ativos por faixa — aí a consulta manual deixa de escalar.
