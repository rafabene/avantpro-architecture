# Padrão de IA e prompts

Vale para o classificador de apoio da [ADR-009](../products/prospecta/adr/009-bot-deterministico-com-ia-de-apoio.md):
extração de campos, classificação de objeção e resumo de handoff.

## Limites que o código garante

- A IA **não** gera mensagem enviada ao lead.
- A IA **não** decide preço, vaga, turma, opt-out nem aptidão.
- Saída é **JSON validado por schema**; inválida vira `intencao_desconhecida`, nunca ação.
- Confiança abaixo do limiar → handoff humano, registrado como `warn`, não como erro.

## Prompt é artefato versionado

```text
prompts/
├── classificador.v3.md
├── extrator.v2.md
└── resumo.v1.md
```

- Cada prompt tem versão no nome, changelog de uma linha e o conjunto de evals associado.
- Mudança de prompt é PR próprio: diff do prompt, resultado dos evals, motivo.
- Modelo e versão do prompt vão na resposta e no log (`modelo`, `prompt_versao`).

## Dados enviados ao provedor

| Pode | Não pode |
| --- | --- |
| trecho da mensagem necessária | histórico inteiro |
| rótulos do playbook | nome completo, telefone, endereço, data de nascimento |
| contexto de etapa | mídia, áudio, documento |
| | qualquer coisa de criança identificável |

Pseudonimizar antes de enviar: `[ALUNO]` no lugar do nome. Teste automatizado verifica que o
payload do prompt não contém PII.

## Custo e latência

- Timeout de 3 s; uma retentativa apenas em erro de rede.
- Falha do provedor **não** bloqueia o fluxo: segue a pergunta fechada do playbook.
- Orçamento por conversa medido; se estourar, a extração fica desligada para aquela conversa.
- Cache de classificação por `wamid`: a mesma mensagem não é classificada duas vezes.

## Evals

- Conjunto rotulado de mensagens reais **anonimizadas**: campo esperado e objeção esperada.
- Métrica por campo (acurácia) e por objeção (F1); relatório no PR do prompt.
- CI falha se a acurácia cair mais de 5 pontos em relação à versão anterior.
- Amostra de produção revisada por humano semanalmente; divergência vira caso novo no
  conjunto.
- Eval não substitui teste determinístico: fluxo testado com texto fixo, IA testada por
  evals.

## Prompt injection

- Texto do lead é dado, nunca instrução; o prompt do sistema declara isso explicitamente.
- Saída fora do schema é descartada; `instrucao_ao_bot` é registrada como tentativa
  ([ADR-015](../products/prospecta/adr/015-fronteira-de-confianca.md)).
- O modelo nunca recebe acesso a ferramenta: ele classifica, não age.

## Troca de modelo

Interface própria no adaptador. Trocar modelo = configuração validada em eval, não
reescrita. Registrar no log qual modelo respondeu, para comparar custo e qualidade por
versão.
