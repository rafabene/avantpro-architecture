# Padrão de dado, ambiente ou segredo

A pergunta não é "isto é uma variável?". É **quem decide** — e **quem responde pela
mudança**. A resposta diz onde o valor mora, não o formato dele.

## O critério

| Quem decide | Onde mora | Exemplos |
| --- | --- | --- |
| A **escola**, como política do negócio | **Dado**: banco, com tela, validado e auditado | horário de atendimento, SLA, textos do playbook |
| O **time**, e o valor muda por instância | **Ambiente**: `.env` e secret store | `DATABASE_URL`, `ALLOWED_ORIGIN`, `SESSION_TTL_IDLE`, TTL da posse |
| O **time**, e o valor é o mesmo em toda instância | **Código**, com ADR | papéis, duas faltas = `perdido`, bloqueio de login |
| É **segredo**, de quem for | **Secret store**, e em nenhum outro lugar | token do canal, segredo de webhook, chave do LLM |

Mudar não é o mesmo ato nas três casas: quem edita a tela muda a **política** e assina a
mudança; quem injeta variável de ambiente muda **como esta instância roda** e assina o
deploy. Não se troca uma pela outra por conveniência.

## O que a tela dá que o ambiente não dá

- **Validação com texto**: o erro diz qual campo falhou e por quê, sem derrubar o serviço.
- **Autoria**: quem mudou, quando e o quê — sem isso, uma política errada em produção não
  tem responsável ([ADR-018](../products/prospecta/adr/018-autenticacao-e-papeis.md)).
- **Valor por escola**: o mesmo binário serve políticas diferentes.
- **Mudança sem deploy**: campanha, horário e preço mudam no dia, e o deploy não é do dia.

## O que o ambiente dá que a tela não dá

- **Falhar na subida, com todos os erros juntos**
  ([ADR-022](../products/prospecta/adr/022-default-de-configuracao.md)): valor ausente
  derruba o processo antes de servir tráfego, e a mensagem lista o que falta; a tela valida
  um campo por vez, com o resto do sistema no ar.
- **Ser o único lugar de segredo**: segredo não tem tela, autor nem versão pública
  ([segurança](./seguranca.md)).

## O custo de levar algo para a tela

Contrato (rota, campo, enum), tabela e migração, validação no servidor, permissão por papel,
auditoria de quem mudou, **cache** — o valor passa a ser lido a cada requisição, e não uma
vez na subida — e teste. Uma variável custa uma linha no `.env.example`; uma tela custa um
capítulo. É esse custo que impede a tela de virar o reflexo de tudo que é configurável.

## A armadilha simétrica

Dado de escola preso no `.env` ou no código é o espelho do erro: política que a escola muda
vira deploy do time, e a mudança fica esperando alguém com acesso ao ambiente. Foi esse
caminho que criou a tela do playbook
([ADR-008](../products/prospecta/adr/008-playbook-configuravel.md)): horário de atendimento e
textos são política da escola, não do time; o SLA seguiu o mesmo caminho
([ADR-023](../products/prospecta/adr/023-sla-como-dado-do-playbook.md)).

## O caso de fronteira: o que segue o provedor

A tabela de custo por categoria de template segue o provedor, e quem acompanha o provedor é
o time — hoje, **ambiente**. Se virar **dado**, a responsabilidade muda de dono: passa a
existir um valor que a escola edita e pelo qual a escola responde. Aceitar essa troca é
decisão explícita, não consequência de "agora ficou fácil ter tela".

## Verificação

- [ ] o valor é política da escola? Então tem tabela, tela, validação e autor — não `.env`.
- [ ] o valor é por instância? Então não tem default no código
  ([configuração](./configuration.md)).
- [ ] é segredo? Então aparece só no secret store, e no `.env.example` só o nome.
- [ ] ao levar algo para a tela, o custo (contrato, migração, permissão, auditoria, cache,
  teste) foi contado?
