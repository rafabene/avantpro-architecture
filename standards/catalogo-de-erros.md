# Catálogo de erros

Código estável, público e legível por máquina. O front faz `switch` no `code`; **nunca na
mensagem**. Uma vez publicado, um código não é renomeado — nasce outro.

## Formato

`DOMINIO_MOTIVO`, em maiúsculas e ASCII. O idioma segue a regra do
[glossário](./glossario.md) ([ADR-021](../products/prospecta/adr/021-idioma-de-identificador.md)):

| Tipo de erro | Idioma | Exemplos |
| --- | --- | --- |
| regra de negócio | português | `TURMA_SEM_VAGA`, `JANELA_FECHADA`, `POSSE_DE_OUTRO` |
| mecanismo | inglês | `UNAUTHENTICATED`, `NOT_FOUND`, `INVALID_SIGNATURE`, `VERSION_CONFLICT` |

O código diz **o que o cliente deve fazer**, não onde o erro nasceu: `TURMA_SEM_VAGA` é
negócio, `VERSION_CONFLICT` é protocolo.

## Catálogo

### Acesso

| Código | HTTP | Retry | Quando |
| --- | --- | --- | --- |
| `UNAUTHENTICATED` | 401 | não | sem sessão ou expirada |
| `FORBIDDEN` | 403 | não | papel sem a ação |
| `TEMPORARY_PASSWORD_EXPIRED` | 403 | não | primeiro acesso vencido |
| `INVALID_CSRF` | 403 | não | token de formulário inválido |
| `INVALID_ORIGIN` | 403 | não | mutação vinda de origem fora da allowlist |
| `TOO_MANY_ATTEMPTS` | 429 | sim, após espera | limite de login |
| `EMAIL_EM_USO` | 409 | não | criar usuário com e-mail já cadastrado |

### Conversa e atendimento

| Código | HTTP | Retry | Quando |
| --- | --- | --- | --- |
| `POSSE_DE_OUTRO` | 409 | não | outro atendente assumiu |
| `CONVERSA_ENCERRADA` | 409 | não | envio em conversa encerrada |
| `JANELA_FECHADA` | 409 | não | fora de 24h: usar template |
| `TEMPLATE_NAO_APROVADO` | 422 | não | template sem aprovação |
| `OPT_OUT_ATIVO` | 409 | não | contato pediu para não receber |
| `CLIENTE_SEM_OPT_IN` | 422 | não | marketing sem evidência |

### Agenda

| Código | HTTP | Retry | Quando |
| --- | --- | --- | --- |
| `TURMA_SEM_VAGA` | 409 | não | capacidade esgotada |
| `ALUNO_JA_AGENDADO` | 409 | não | já existe agendamento ativo |
| `TRANSICAO_INVALIDA` | 422 | não | `compareceu` a partir de estado que não permite |
| `DATA_NO_PASSADO` | 422 | não | agendamento retroativo |
| `AVALIACAO_OBRIGATORIA` | 422 | não | 3–5 anos sem avaliação de adaptação |

### Cadência

| Código | HTTP | Retry | Quando |
| --- | --- | --- | --- |
| `IDEMPOTENCY_CONFLICT` | 409 | não | mesma chave, corpo diferente |
| `JOB_ALREADY_RUN` | 409 | não | follow-up já enviado |
| `TETO_DE_TEMPLATE` | 429 | sim, próximo dia | limite diário de template |

### Integração

| Código | HTTP | Retry | Quando |
| --- | --- | --- | --- |
| `CHANNEL_UNAVAILABLE` | 503 | sim | número desconectado ou bloqueado |
| `PROVIDER_UNAVAILABLE` | 503 | sim | timeout/5xx do provedor |
| `INVALID_SIGNATURE` | 401 | não | HMAC do webhook não confere |
| `MEDIA_UNREACHABLE` | 422 | não | download falhou ou tipo não permitido |

### Dados e validação

| Código | HTTP | Retry | Quando |
| --- | --- | --- | --- |
| `VALIDATION_FAILED` | 400 | não | JSON inválido, tipo errado |
| `REQUIRED_FIELD` | 422 | não | falta campo exigido pelo domínio |
| `NOT_FOUND` | 404 | não | inexistente **ou** invisível ao papel |
| `VERSION_CONFLICT` | 409 | não | registro mudou desde a leitura |
| `QUARTO_PLANO` | 422 | não | máximo de 3 planos |

### Falha interna

| Código | HTTP | Retry | Quando |
| --- | --- | --- | --- |
| `INTERNAL` | 500 | não | bug do servidor; a resposta não carrega detalhe interno |

## Regras

1. `code` é contrato público: renomear quebra o front. Criar código novo e manter o antigo
   como alias por um ciclo.
2. Um `code` ↔ um `type` da RFC 9457 ↔ uma entrada neste catálogo.
3. `HTTP` e `Retry` são decididos aqui, não no handler.
4. A mensagem para o usuário é do dicionário de interface, não do `detail`.
5. Código novo entra no mesmo PR que o cria, com teste do caminho que o produz.

## Como adicionar

1. Escolher domínio e motivo (`AGENDA_*`, `CONVERSA_*`…) e o idioma pela regra do
   glossário: regra de negócio em português, mecanismo em inglês.
2. Definir HTTP e se é retryável.
3. Adicionar a linha aqui.
4. Criar a constante no código, com o mesmo nome.
5. Testar a resposta: status, `code` e `type`.
