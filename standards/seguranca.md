# Padrão de segurança

Regras transversais que valem para todo o código do produto. Decisões que mudam estrutura
ficam nas ADRs; aqui ficam os controles de implementação.

## Cabeçalhos HTTP

| Cabeçalho | Valor |
| --- | --- |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `Content-Security-Policy` | `default-src 'self'; frame-ancestors 'none'; base-uri 'none'` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `no-referrer` |
| `Permissions-Policy` | só o necessário; nada de câmera/microfone por padrão |

CORS: allowlist explícita de origem. **Nunca** origem curinga com credenciais.

## Sessão e CSRF

- Cookie de sessão `__Host-session`: `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`.
- Token de 256 bits de CSPRNG, **hash** no banco, comparação em tempo constante.
- Rotação em login, troca de senha e mudança de papel; revogação de todas as sessões nos
  mesmos eventos ([ADR-018](../products/prospecta/adr/018-autenticacao-e-papeis.md)).
- `expira_em` e `usuario.ativo` verificados **a cada requisição**, não no login.
- CSRF por synchronizer token ligado à sessão, em todo método que muda estado. **Mutação
  via GET é proibida** — sem `method-override`.
- O token viaja em `X-CSRF-Token` e chega ao front por um cookie `__Host-csrf` **legível**
  (sem `HttpOnly`): o valor que vale é o do servidor, ligado àquela sessão, e o cookie só
  evita que o front tenha de guardar o token na memória.
- Rota sem sessão (login, webhook) não tem token. Por isso toda mutação também confere
  `Origin`: passa a allowlist do CORS, a **própria origem da API** (o visualizador da spec é
  servido por ela) e a ausência de cabeçalho, que é cliente não-navegador. É o que cobre
  **login CSRF**, que o token não alcança.
- Ociosidade curta em terminal compartilhado; heartbeat de tela **não** estende sessão.

## Senhas

- `argon2id`: `m=64MiB, t=3, p=4`; rehash no login quando o parâmetro mudar.
- Limite de 128 bytes na senha (hash de entrada gigante é DoS).
- Blocklist local (senhas comuns + o nome do próprio negócio); mínimo de 12 caracteres sem
  exigir composição.
- Erro de login **genérico** e hash dummy para e-mail inexistente: sem enumeração por
  mensagem nem por tempo.
- Backoff exponencial por conta **e** limite global por IP; sem lockout duro, com
  auto-desbloqueio e alerta ao admin. Valores: **5** falhas na conta liberam espera de
  **5 s**, que dobra a cada falha até o teto de **15 min**; **20** falhas por IP dentro de
  **15 min** bloqueiam aquele IP até a janela passar. São política de segurança, não
  configuração de ambiente — vivem no código.
- O contador de tentativas é por processo: com mais de uma instância, o limite vale por
  instância, não no conjunto.

## Renderização de conteúdo de terceiro

- Mensagem recebida é **texto puro**. Zero HTML, zero markdown de entrada.
- Linkify apenas `http`/`https`, com `rel="noopener noreferrer"`.
- Nada de unfurl server-side (buscar URL de terceiro é SSRF de presente).
- Resumo de IA e alerta de instrução também são texto puro.
- Mídia é servida apenas por rota autenticada, com `Content-Type` validado,
  `nosniff` e `Content-Disposition`, nunca direto do provedor.

## Saída HTTP (cliente de terceiros)

- Só `https`; **allowlist de host**; proibir redirect.
- Resolver DNS e bloquear loopback, privado, link-local e CGNAT (anti-SSRF).
- Timeout curto, limite de tamanho, sem repassar cookies ou credenciais.

## Upload e mídia

- Validar **magic bytes**, não extensão nem `Content-Type` declarado.
- Allowlist: `jpeg`, `png`, `webp`, `ogg/opus`, `mp4`, `aac`.
- Remover **EXIF** (foto de celular carrega GPS do lugar).
- Nome gerado por nós; nunca o nome original no caminho.
- Sem SVG (script dentro de imagem).

## Logs e erros

- Log estruturado com **ids**: `request_id` e o id do agregado que o fluxo move.
- **Nunca** logar corpo de mensagem, token, link de mídia, senha, e-mail completo ou nome de
  menor.
- Erro para o cliente em Problem Details, sem stack trace e sem detalhe interno.
- Falha de autenticação e `403` são eventos auditados, não só log.

## Segredos

- Token do canal, api key do agregador, app secret e chave HMAC vivem em secret store por
  ambiente — nunca em repositório, log, bundle ou variável commitada.
- Credencial de **serviço** (bot/worker) tem escopo próprio e **não** acessa rotas de sessão.
- Rotação com sobreposição: aceitar a chave HMAC antiga por uma janela antes de descartar.

## Webhooks

- HMAC-SHA256 do **corpo cru**, comparação em tempo constante.
- Dedupe por id estável; janela de tempo contra replay quando o provedor manda timestamp
  ([integração](./integracao-provedor.md)).
- Corpo inválido não vira erro 5xx (evita retry infinito); corpo não autenticado não é
  processado.

## Rate limit e abuso

- Limite por usuário nas ações caras: envio, mídia, conexão de tempo real.
- Teto diário de mensagem proativa, com `429` e `Retry-After`.
- Limite de conexões SSE por usuário/IP.

## Dependências e CI

- Lockfile commitado; build reproduzível.
- `govulncheck` e auditoria de dependências do front na CI.
- Scan de segredo no pré-commit (bloqueia commit com token).
- Teste que falha se uma rota nova não declarar permissão ([ADR-018](../products/prospecta/adr/018-autenticacao-e-papeis.md)).

## Backup

- Backup cifrado, com restore **ensaiado** antes do primeiro cliente.
- Após restore, revogar todas as sessões e reconferir `ativo` antes de liberar o sistema.

## Checklist de revisão de código

1. A rota declara permissão? O ator vem da sessão, nunca do corpo?
2. O objeto é autorizado (não só a ação)? `404` para objeto invisível?
3. Entrada de terceiro é renderizada como texto puro?
4. Erro vaza detalhe interno?
5. Log inclui PII?
6. Chamada externa tem allowlist e limite?
7. Ação privilegiada grava auditoria com motivo?
