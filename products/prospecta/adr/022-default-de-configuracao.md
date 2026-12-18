# ADR-022: Default de configuração vive no `.env.example`, não no código

## Status

Proposta

Data: 2026-12-18

## Contexto

O padrão anterior seguia 12-factor pela metade: variável de ambiente primeiro, `.env` em
desenvolvimento e **"padrão no código, só para valores não sensíveis"**. O critério
"não sensível" não protege nada, porque o risco de um default não é vazamento de segredo —
é **subir com a configuração errada e não perceber**.

No código atual:

```go
Environment: get("ENVIRONMENT", "development"),
LogLevel:    get("LOG_LEVEL", "info"),
CORSOrigin:  get("ALLOWED_ORIGIN", "http://localhost:5173"),
WorkerEnabled: getBool("FOLLOWUP_WORKER_ENABLED", true),
```

Um deploy de produção que esqueça de injetar essas variáveis **sobe como
`development`**: log em texto em vez de JSON, CORS liberado para `localhost` e worker de
follow-up ligado sem ninguém decidir. Não existe erro, existe diagnóstico errado três dias
depois.

Ao mesmo tempo, o `.env.example` está pela metade: alguns valores vazios (`WA_TOKEN=`),
outros repetindo default que também vive no código (`PORT=8080`). Duas fontes do mesmo
default divergem em silêncio, e o arquivo que deveria dizer "o que é uma configuração
válida" não passa na própria validação.

## Alternativas consideradas

1. **Default no código (atual)** — desenvolvimento não precisa de nada para subir. Custo:
   ambiente mal configurado não falha, e o default fica duplicado no exemplo.
2. **Default no código, mas obrigatório em produção** — validação condicional por
   `ENVIRONMENT`: em dev aceita default, em produção exige explícito. Resolve o caso
   perigoso e mantém a conveniência. Custo: duas regras para o mesmo campo, e um caminho de
   teste que só existe em produção.
3. **Default no `.env.example`, zero default no código** — toda variável é obrigatória; o
   exemplo é completo, válido e versionado, e é ele que documenta o valor de
   desenvolvimento. Custo: `make setup` deixa de ser conveniência e vira pré-requisito.
4. **Default no orquestrador (ConfigMap/manifesto)** — a fonte do valor seria o manifesto.
   Custo: não existe orquestrador decidido ainda (spike de hospedagem aberto), e o
   desenvolvimento local continuaria sem resposta.

A 2 é sedutora, mas cria dois comportamentos para o mesmo campo — e o caminho de produção é
justamente o que menos se testa. A 4 depende de uma decisão que ainda não existe.

## Decisão

**Toda variável é obrigatória. O default de desenvolvimento vive no `.env.example`, que é
commitado, completo e válido.**

Regras:

1. **Sem fallback no código.** `config.Load` não tem valor padrão para nada: variável
   ausente entra na lista de erros e a subida falha com todos juntos.
2. **`.env.example` é o contrato de configuração de desenvolvimento**: todas as variáveis
   que o produto usa, com valor válido e comentário curto explicando o efeito.
3. **O exemplo tem que passar na validação.** `make config-check` roda a validação com o
   ambiente atual; o CI roda o mesmo alvo contra um `.env` criado a partir do exemplo.
   Assim exemplo e validador não divergem no primeiro campo novo.
4. **`make setup` copia o exemplo para `.env`** (só se `.env` não existir). Sem esse passo,
   `make dev` e `make start` falham com a lista de variáveis faltando — falha legível, não
   default silencioso.
5. **Segredo não ganha valor no exemplo.** `WA_TOKEN=` fica vazio e o provedor fica
   desligado; "exemplo válido" significa que o arquivo copiado sobe, não que ele contém
   credencial.
6. **Presença não basta: o valor é validado no tipo.** Enum, booleano, inteiro, duração,
   fuso IANA e URL, com o valor ofensor na mensagem.
7. **Precedência mantida** (12-factor): ambiente do sistema → `.env` em desenvolvimento.
   A mudança é só onde mora o default.
8. **O contrato de cada variável é dado, não prosa.** `internal/config/spec.go` descreve
   nome, obrigatoriedade, tipo, valores aceitos e ajuda. Validação e `make config-help`
   saem da mesma tabela; dois testes garantem que o `.env.example` cobre o spec e que todo
   valor do exemplo é válido. Sem isso, o exemplo mostra *um* valor e ninguém descobre que
   `LOG_LEVEL=verbose` é inválido sem errar antes.

## Consequências

- **Ambiente incompleto derruba a subida**, com todos os erros de uma vez. Deploy que
  esqueceu `ENVIRONMENT` falha em vez de rodar em modo dev.
- **Exemplo vira documentação executável**: quem lê `.env.example` sabe o que existe, o que
  é obrigatório e qual valor funciona.
- **Custo assumido**: clonar e rodar sem `make setup` deixa de funcionar; testes de
  configuração precisam de ambiente completo (helper de teste resolve).
- **Gate novo**: campo de configuração só entra com linha no `.env.example` e `config-check`
  verde. PR que adiciona variável sem o exemplo quebra a CI.
- **Descoberta de valor deixa de ser tentativa e erro**: `make config-help` imprime, por
  variável, o que ela aceita, o valor de desenvolvimento e o valor em uso — este último já
  validado e com segredo mascarado. É diagnóstico sem subir servidor.
- **Uma tabela a manter em vez de três**: spec, validação e help não podem divergir, porque
  saem do mesmo dado; o risco residual é o spec ficar incompleto, e aí a variável nova
  simplesmente não é conhecida pelo código.
- **Gatilho de revisão**: quando a hospedagem for decidida (spike aberto), se o orquestrador
  passar a ser a fonte dos valores, o `.env.example` volta a ser só ferramenta de
  desenvolvimento — e a regra "sem default no código" continua valendo.
