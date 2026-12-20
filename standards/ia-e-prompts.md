# Padrão de IA e prompts

Vale para IA de **apoio** — extração de campos, classificação e resumo — nunca para quem
decide. O que cada produto faz com isso é do produto
([ADR-009](../products/prospecta/adr/009-bot-deterministico-com-ia-de-apoio.md)).

## Limites que o código garante

- A IA **não** gera o que o cliente recebe.
- A IA **não** decide política, disponibilidade, consentimento nem elegibilidade.
- Saída é **JSON validado por schema**; inválida é descartada e registrada, nunca vira ação.
- Confiança abaixo do limiar → atendimento humano, registrado como `warn`, não como erro.

## Prompt é artefato versionado

```text
prompts/
├── <tarefa>.v1.md
└── <tarefa>.v2.md
```

- Cada prompt tem versão no nome, changelog de uma linha e o conjunto de evals associado.
- Mudança de prompt é PR próprio: diff do prompt, resultado dos evals, motivo.
- Modelo e versão do prompt vão na resposta e no log (`modelo`, `prompt_versao`).

## Dados enviados ao provedor

| Pode | Não pode |
| --- | --- |
| o trecho necessário da entrada | o histórico inteiro |
| rótulo do domínio | nome completo, telefone, endereço, documento |
| contexto do que está em jogo | mídia, áudio, documento |
| | qualquer dado que identifique menor |

Pseudonimizar antes de enviar — `[PESSOA]` no lugar do nome. Teste automatizado verifica que o
payload enviado não contém PII.

## Custo e latência

- Timeout de 3 s; uma retentativa apenas em erro de rede.
- Falha do provedor **não** bloqueia o fluxo: segue o caminho determinístico.
- Orçamento medido por interação; se estourar, a extração fica desligada naquela interação.
- Cache pelo id do evento: a mesma entrada não é classificada duas vezes.

## Evals

- Conjunto rotulado de casos reais **anonimizados**, com o resultado esperado por tarefa.
- Métrica por tarefa (acurácia, F1); relatório no PR do prompt.
- CI falha se a acurácia cair mais de 5 pontos em relação à versão anterior.
- Amostra de produção revisada por humano semanalmente; divergência vira caso novo no
  conjunto.
- Eval não substitui teste determinístico: fluxo testado com texto fixo, IA testada por
  evals.

## Prompt injection

- Texto de terceiro é **dado**, nunca instrução; o prompt de sistema declara isso
  explicitamente.
- Saída fora do schema é descartada, e a tentativa de instrução é registrada
  ([ADR-015](../products/prospecta/adr/015-fronteira-de-confianca.md)).
- O modelo nunca recebe acesso a ferramenta: ele classifica, não age.

## Troca de modelo

Interface própria no adaptador. Trocar modelo = configuração validada em eval, não
reescrita. Registrar no log qual modelo respondeu, para comparar custo e qualidade por
versão.
