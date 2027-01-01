# ADR-008: Playbook como configuração em banco

## Status

Substituída por [ADR-024](./024-playbook-de-versao-unica.md)

Data: 2026-12-15

Nota (2027-01-01): os **planos do fechamento** saíram do produto — a escola não guarda
catálogo de planos, e o card de planos saiu do roteiro. As menções a planos abaixo ficam
como registro do que esta ADR propôs à época.

## Contexto

O roteiro de atendimento — palavra-chave, perguntas de qualificação, textos,
turmas e planos — é específico de **uma escola**. Valores de plano e horários mudam
com frequência; textos mudam quando a campanha muda.

O produto é single-tenant (ver `README.md`), então seria legítimo escrever esse
roteiro em código. A pergunta é o custo de mudar depois.

## Alternativas consideradas

| Opção | Custo no v0.1 | Custo de mudar um texto | Segundo cliente |
| --- | --- | --- | --- |
| Hardcoded no código | Menor | Deploy a cada ajuste | Fork ou refatoração |
| Config em arquivo versionado | Médio | Commit e deploy | Cópia do arquivo, sem isolamento |
| **Config em banco, editada no app** | Maior (tela de admin mínima) | Nenhum deploy | Mesmo código, novo playbook |

## Decisão

O playbook é **dado**: tabelas de configuração (`playbook`, `question`,
`message_template`, mais `class` e `plan`). O conteúdo é palavra-chave de entrada,
perguntas de qualificação em ordem, textos com categoria de template, turmas com
capacidade, planos do fechamento, **horário de atendimento** (dias, faixas e fuso),
**faixa etária da avaliação de adaptação**, **prazo de retorno** para criança não apta e
**números de teste** (respondem sem persistir), **coordenadas e link do mapa** (pin de
localização e botão "Ver no mapa" dos templates) e **nome da professora** que recebe a
aula experimental.

Cada mensagem declara apenas o que é estável: os **textos agendados não afirmam fato
volátil** (vaga, preço, lotação) — perguntam. Mensagem transacional cita data, endereço
e turma porque vêm do próprio agendamento.

Regra do motor, não configuração: **marcador vazio não envia.** Se `[TURMA]` não
resolve, a mensagem é cancelada e abre pendência, em vez de sair com lacuna.

Regras:

1. **Fluxo linear no v1.** A sequência é fixa; o banco guarda ordem, textos, opções e
   valores — não o grafo. Fluxo com ramificação condicional é v2.
2. **Publicação versionada.** Editar cria rascunho; publicar incrementa `version`. A
   conversa guarda a versão com que começou e termina nela.
3. **Invariantes no servidor, não no formulário**: até 3 planos, exatamente 1
   destacado, oferta apenas de turma com vaga, palavras-chave sem ambiguidade.
   Violação é `422`, nunca salvar estado inconsistente.
4. **Categoria de template explícita** em cada mensagem (`service`, `utility`,
   `marketing`), porque define custo e risco na Meta ([ADR-001](./001-whatsapp-cloud-api.md)).
5. **Tela mínima no v0.1**: turmas e vagas. Perguntas, textos e planos podem começar
   por seed de banco, sem CRUD, desde que o formato seja o do contrato.

## Consequências

- Sem deploy para trocar preço, horário ou texto — que é o uso real: campanha muda,
  playbook muda.
- Custa uma tela de admin e o conceito de versão publicado. É o preço de não ter fork
  no segundo cliente.
- Texto de mensagem passa a ser dado editável, então log de auditoria de quem mudou o
  quê é obrigatório: sem isso, uma mensagem errada em produção não tem responsável.
- Sem editor visual. A edição é formulário, e a ordem é um campo — não um canvas de
  fluxo. Canvas é v2 e provavelmente outro produto.
- **Gatilho de revisão**: necessidade de ramificação condicional no fluxo, ou segundo
  cliente com playbook divergente e isolamento de dados (aí volta o multi-tenant).
