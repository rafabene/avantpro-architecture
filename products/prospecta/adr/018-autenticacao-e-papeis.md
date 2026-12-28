# ADR-018: Autenticação, autorização e papéis

## Status

Proposta

Data: 2026-12-16

## Contexto

A inbox tem posse de conversa, a vaga extra exige autor, o playbook muda o que o cliente
lê, e a recepção lida com dados de criança. Sem identidade, nada disso tem responsável:
"quem assumiu", "quem autorizou", "quem publicou a versão" viram texto solto.

O produto é **single-tenant**, com poucos usuários (recepção, administrativo e
professoras). Não há cadastro público e não existe requisito de SSO corporativo.

## Alternativas consideradas

| Opção | Ganho | Custo |
| --- | --- | --- |
| **Sessão no servidor + senha** | revogação imediata, SSE funciona com cookie, simples | tabela de sessões e limpeza |
| JWT | sem estado | revogação difícil; `EventSource` não manda header |
| Magic link | sem senha | depende de e-mail transacional; atrito a cada acesso |
| Login compartilhado ("recepção") | nenhum setup | **sem autor** — mata auditoria e posse |
| SSO (Google/Microsoft) | conveniência | exige workspace e configuração; desproporcional a 3 papéis |

RBAC dinâmico (editor de permissões) foi rejeitado: três papéis fixos cobrem a operação,
e editor de permissão é tela que ninguém mantém.

## Decisão

### Autenticação

- **E-mail + senha**, hash **argon2id**; mínimo de 12 caracteres, sem exigência de
  composição.
- **Sem cadastro público.** `admin` cria o usuário e define senha temporária; a troca é
  obrigatória no primeiro acesso.
- Senha esquecida: `admin` gera nova temporada. **Sem e-mail transacional** no v1.
- **Trocar a senha rotaciona a sessão de quem trocou e derruba as outras.** A pessoa continua
  dentro — ela acabou de provar quem é —, e o token que estava aberto em outra aba morre, que é
  o que protege quem troca por suspeitar de vazamento. Sem a rotação, a troca obrigatória do
  primeiro acesso terminava no login, logo depois de a pessoa entrar.
- **Sessão no servidor**: token opaco, hash no banco, cookie `HttpOnly`, `Secure`,
  `SameSite=Lax`. Expiração: 12h ocioso, 7 dias absoluto.
- CSRF por synchronizer token ligado à sessão, para métodos que mudam estado;
  requisições de leitura não.
- Login com limite de tentativas por e-mail + IP e bloqueio temporário.
- **SSE autentica pelo cookie** — motivo prático para escolher sessão em vez de JWT.

### Papéis e permissões

Três papéis fixos, aplicados **no servidor**; a UI apenas esconde o que já é proibido.

| Ação | admin | atendente | professora |
| --- | --- | --- | --- |
| ver inbox e conversas | ✓ | ✓ | — |
| assumir conversa / enviar mensagem | ✓ | ✓ | — |
| enviar script da biblioteca humana | ✓ | ✓ | — |
| gerenciar follow-up (cancelar, reagendar) | ✓ | ✓ | — |
| ver agenda do dia | ✓ | ✓ | ✓ |
| registrar presença e avaliação de adaptação | ✓ | ✓ | ✓ |
| registrar objeção e matrícula | ✓ | ✓ | — |
| consultar/atualizar lista de interesse | ✓ | ✓ | — |
| gerenciar turmas e capacidade | ✓ | — | — |
| **autorizar vaga extra** | ✓ | ✓ | — |
| editar e publicar playbook | ✓ | — | — |
| editar a política de atendimento (horário e SLA) ([ADR-023](./023-sla-como-dado-do-playbook.md)) | ✓ | — | — |
| ver métricas | ✓ | — | — |
| gerenciar usuários e ver auditoria | ✓ | — | — |

Decisões que valem explicitar:

1. **Atendente pode exceder capacidade**, com registro de autor. A decisão é operacional
   e o registro é a salvaguarda; se aparecer uso indevido, vira aprovação do admin.
2. **Professora não vê inbox nem valores.** Ela registra aula e avaliação; conversa e
   preço são da recepção.
3. **Matrícula não exige aprovação** porque é registro de status, sem efeito financeiro.
4. **O bot e o worker não são usuários**: usam credencial de serviço do ambiente, nunca
   sessão de pessoa ([ADR-015](./015-fronteira-de-confianca.md)).

### Modelo de dados

| Tabela | Campos |
| --- | --- |
| `usuario` | nome, e-mail único, `senha_hash`, papel, ativo, criado em, último login |
| `sessao` | usuário, hash do token, criado em, expira em, revogada em |
| `auditoria` | ator, ação, tipo e id do alvo, dados (jsonb), criado em |

Usuário é **desativado, nunca apagado**: o autor de uma ação precisa continuar
resolvível na auditoria.

Ações de **negócio** auditadas: autorizar vaga extra, publicar playbook, enviar script
humano, cancelar ou reagendar follow-up, registrar avaliação não aprovada, registrar
matrícula, criar ou desativar usuário.

A lista é do que a decisão de negócio exige, **não um teto do que se audita**: evento de
**autenticação e autorização** também entra, nomeado pela sua causa — acesso e falha de
login, `403` (papel, CSRF, origem, senha temporária pendente) e troca de senha, inclusive a
do primeiro acesso, que é a prova de que a senha temporária foi substituída
([segurança](../../../standards/seguranca.md)).

## Consequências

- Os controles de implementação desta ADR estão detalhados em
  [`standards/seguranca.md`](../../../standards/seguranca.md); retenção e eliminação de dados
  ficam na [ADR-019](./019-lgpd-retencao-e-eliminacao.md).
- Posse de conversa, vaga extra e publicação de playbook passam a ter autor — o que as
  ADRs 005, 007 e 008 já assumiam.
- Sem e-mail transacional, o reset é manual: aceitável para 3 a 8 usuários, ruim a partir
  de ~15.
- Papel novo exige mudança de código e deploy. É intencional: papel é decisão de negócio,
  não configuração de tela.
- Tabela de sessões precisa de limpeza periódica; auditoria cresce e precisa de retenção
  definida com a política de dados.
- `admin` é um único papel para dono e administrativo. Se a escola separar "quem configura"
  de "quem opera", este ADR precisa virar dois papéis.
- **Gatilho de revisão**: mais de ~15 usuários, exigência de SSO, separação entre dono e
  administrativo, ou acesso de parceiro externo.
