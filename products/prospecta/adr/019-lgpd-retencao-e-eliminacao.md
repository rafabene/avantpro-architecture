# ADR-019: Dados pessoais, retenção e eliminação (LGPD)

## Status

Proposta

Data: 2026-12-16

## Contexto

O produto trata dados de **crianças**: nome, idade, data de nascimento (no caso de
aula-presente), fotos e áudios recebidos no WhatsApp, além do histórico de conversa com o
responsável. Dano aqui é irreversível — foto de menor vazada não se "desfaz".

Papéis: a escola (via AvantPro) é **controladora**; Pilot Status, Meta e o provedor de LLM
são **operadores ou suboperadores**.

A [ADR-018](./018-autenticacao-e-papeis.md) resolveu acesso. Falta decidir **finalidade,
retenção e eliminação** — sem isso, autorização e auditoria são só metade do problema.

## Alternativas consideradas

1. **Reter tudo indefinidamente** — simples e indefensável: amplia o passivo e o impacto de
   qualquer vazamento.
2. **Não coletar mídia nem data de nascimento** — reduz risco, mas quebra o mecanismo de
   aniversário e a conferência de presença por foto.
3. **Retenção por finalidade, com eliminação automática** — mais trabalho, e é o único
   desenho que sobrevive a uma auditoria.

## Decisão

### Base legal por finalidade

| Finalidade | Dado | Base legal |
| --- | --- | --- |
| Qualificação e aula experimental | nome, idade, telefone | procedimentos preliminares ao contrato (art. 7, V) |
| Lembretes de aula | nome, horário | execução de contrato |
| Matrícula e turma | nome, idade, turma | execução de contrato |
| Registro de presença | presença, data | execução de contrato |
| Follow-up de lead que não fechou | nome, objeção | legítimo interesse, com opt-out fácil |
| **Aula-presente de aniversário** (criança abaixo de 3 anos) | nome, data de nascimento | **consentimento específico do responsável** (art. 14, §1º) |

Regras que decorrem disso:

1. **Consentimento de criança é separado e nomeado.** O opt-in genérico não cobre
   aula-presente: o texto precisa dizer "dado da criança" e "presente de aniversário", e a
   evidência guarda **quem consentiu, quando, e a versão do texto**.
2. **Reuso de mídia exige consentimento novo.** O vídeo que o pai manda para o atendimento
   **não** autoriza uso em rede social, site ou material promocional. Sem consentimento
   específico, a mídia é só para conferência interna.
3. **Sem perfilamento de criança.** Não há perfil comportamental, pontuação ou decisão
   automatizada sobre ela: o classificador extrai campo e sugere objeção; **quem decide
   aptidão é a professora** ([ADR-009](./009-bot-deterministico-com-ia-de-apoio.md)).
4. **Não existe cadastro autônomo de menor.** Nome, idade e data de nascimento são
   atributos ligados ao contato do responsável; não há login nem perfil de aluno.
5. **Minimização**: idade (não data de nascimento) por padrão; data de nascimento só para
   o mecanismo de aniversário; sem CPF, endereço ou documento no v1.

### Retenção

| Dado | Prazo | Depois |
| --- | --- | --- |
| Histórico de conversa | 24 meses após o último contato | conteúdo apagado; metadados de funil mantidos |
| Nome e idade do aluno | 24 meses após o último contato | conteúdo apagado no lugar (`nome` = `''`, `idade` = `NULL`); a linha do aluno fica |
| Mídia recebida | 90 dias após a decisão do lead (matrícula ou não apta); 30 dias se não usada | apagada do nosso storage |
| Interesse (lista de espera) | 12 meses | descartado com motivo ([ADR-012](./012-lista-de-interesse.md)) |
| Data de nascimento (aniversário) | até o envio + 30 dias | apagada; o job é cancelado |
| Auditoria | 5 anos | **ato, alvo e motivo**, nunca conteúdo de conversa |
| Log de aplicação | 90 dias | sem PII: só ids |
| Sessão | conforme [ADR-018](./018-autenticacao-e-papeis.md) | revogada |

Como a eliminação do aluno funciona:

- **O aluno é esvaziado no lugar, não apagado.** O que sai é o conteúdo do aluno — o nome e a
  idade —, e a linha **fica**: o `lead` aponta para ela (`aluno_id` é `NOT NULL`), e apagá-la
  levaria o **funil** junto, que é justamente o metadado que esta ADR manda manter. O nome vazio e
  a idade nula são estados válidos do modelo: o nome vazio é o da qualificação em andamento, e a
  idade nula é a que ainda não veio (a idade é perguntada antes do nome).
- **`quem_escreve` é bandeira, não PII.** A marca de se quem fala é o próprio aluno ou o
  responsável fica com a `etapa` depois que o nome sai: é o que decide, meses depois, se a
  [`retorno_6_meses`](../negocio/roteiros.md) fala **com** quem fez a aula ou **sobre** ele.
- **O retorno de 6 meses cai dentro dos 24.** Quando a mensagem sai, o nome ainda está lá; depois
  da eliminação, o marcador vazio **cancela** o envio ([ADR-024](./024-playbook-de-versao-unica.md),
  regra 8), em vez de sair com a lacuna.

### Eliminação e direitos

- Rotina agendada aplica a retenção e registra contagem por categoria — sem conteúdo no log.
- Direito do titular: canal publicado na tela de **Acessos**, com prazo de resposta e
  registro do atendimento.
- **Eliminação × auditoria**: resolvido no desenho — a auditoria guarda o **ato** ("vaga
  extra autorizada pelo usuário 7"), nunca o texto da conversa. Apagar o dado não apaga a
  prova, e não há conflito com o art. 18.
- Mídia nunca aparece em relatório, métrica ou log; serve só à inbox autenticada.

### Operadores

Contrato com Pilot Status (e o que ele repassa à Meta) precisa cobrir: instrução por
escrito e finalidade, lista de suboperadores, **eliminação da mídia re-hospedada após o
nosso download** com prazo, notificação de incidente em prazo que nos permita cumprir o
nosso, direito de auditoria, vedação de uso para treinar modelo ou para marketing próprio,
e registro de **transferência internacional** (art. 33).

Enquanto a cláusula de eliminação da mídia re-hospedada não existir:

- proibido registrar o `mediaLink` em log;
- proibido renderizar o link do provedor no navegador — a mídia sai pelo nosso storage, em
  rota autenticada (ADR de ingestão de mídia, a criar).

### Encarregado e incidente

- Canal do encarregado publicado (o dono pode acumular a função, mas o contato existe e
  aparece na tela de Acessos).
- Incidente segue `runbooks/incidente-de-dados.md`: contenção (revogar sessões, rotacionar
  HMAC e token do canal), avaliação de risco, comunicação à ANPD e aos titulares, registro
  do que foi comunicado.
- **RIPD de uma página** faz parte desta decisão: risco de foto de criança, URL pública do
  provedor e acesso interno — com mitigação correspondente.

## Consequências

- Passa a existir job de retenção; sem ele, esta ADR é intenção.
- Manter mídia fora do v0.1 **é controle de segurança**, não adiamento: cada dia sem foto de
  criança no nosso storage é um dia sem o pior cenário.
- O consentimento de aniversário exige texto próprio no playbook e evidência versionada.
- Risco aceito: o dono é admin e controlador. Isso está registrado na
  [ADR-018](./018-autenticacao-e-papeis.md) como risco com gatilho, não como controle.
- **Gatilho de revisão**: novo canal, novo uso de mídia (site, redes), troca de operador, ou
  nova orientação da ANPD.
