# Padrão de configuração

## Fonte e precedência

Seguindo [12-factor](https://12factor.net/config):

1. variável de ambiente do sistema (produção e homologação);
2. `.env` **apenas em desenvolvimento**, carregado por biblioteca;
3. **o default de desenvolvimento vive no `.env.example`**, não no código
   ([ADR-022](../products/prospecta/adr/022-default-de-configuracao.md)).

`.env` nunca é commitado; `.env.example` **é** commitado, completo e válido (ADR-019,
[segurança](./seguranca.md)).

## Sem default no código

Não existe fallback: variável ausente é erro de subida. O motivo não é purismo — é que
default silencioso não gera erro, gera diagnóstico errado. Um processo que sobe como
`development` em produção loga texto em vez de JSON, libera CORS de `localhost` e liga o
worker de follow-up sem ninguém ter decidido nada.

```go
// proibido
cfg.Port = get("PORT", "8080")

// correto
cfg.Port, err = required("PORT")
```

## `.env.example` como contrato

Arquivo commitado, que responde "o que o produto precisa para subir":

- **todas** as variáveis, inclusive as que ainda não têm uso no v1;
- **valor válido** em cada uma: o que está ali é o default de desenvolvimento;
- comentário curto por grupo, dizendo o efeito, não o formato;
- segredo **sem valor** (`WA_TOKEN=`), com o recurso que o exige desligado;
- nenhuma linha comentada sem motivo: `#` significa "desligado de propósito", não "exemplo".

```dotenv
# Base
ENVIRONMENT=development
PORT=8080
LOG_LEVEL=debug
SCHOOL_TIMEZONE=America/Sao_Paulo

# Canal: desligado por padrão; ao definir WA_PROVIDER, WA_TOKEN e
# WA_HMAC_SECRET passam a ser obrigatórios.
WA_PROVIDER=
WA_TOKEN=
WA_HMAC_SECRET=
```

`make setup` copia o exemplo para `.env` (só se `.env` não existir). `make config-check`
valida o ambiente atual — é assim que o exemplo prova que é válido, no desenvolvimento e
na CI.

## Descobrir os valores aceitos

O exemplo mostra **um** valor válido; o domínio de cada variável vem do spec em
`internal/config/spec.go`, que descreve nome, obrigatoriedade, tipo, valores aceitos e
ajuda. Validação e `make config-help` leem a mesma tabela — não existe help que diga
`debug|info` enquanto o validador aceita `verbose`.

```text
$ make config-help

Variável                  Obrigatória  Aceita                            Exemplo (dev)      Atual
ENVIRONMENT               sempre       development|staging|production    development        development
PORT                      sempre       inteiro 1-65535                   8080               8080
LOG_LEVEL                 sempre       debug|info|warn|error             debug              debug
SCHOOL_TIMEZONE           sempre       IANA, ex. America/Sao_Paulo       America/Sao_Paulo  ok
DATABASE_URL              sempre       postgres://…                      postgres://…       ok
WA_PROVIDER               com canal    pilot|meta                        (vazio)            (vazio)
WA_TOKEN                  com canal    segredo                           (vazio)            ***
FOLLOWUP_WORKER_ENABLED   sempre       true|false                        true               true
SESSION_TTL_IDLE          sempre       duração (30m, 2h)                 30m                30m
```

A coluna `Atual` é diagnóstico: mostra o valor do ambiente em uso, **validado** e com
segredo mascarado. Dá para ver o que falta ou está inválido sem subir o servidor.

Dois testes fecham o ciclo e rodam na CI:

1. toda variável do spec aparece no `.env.example`;
2. todo valor do `.env.example` é válido segundo o spec, e nenhuma variável do arquivo está
   fora do spec.

Sem esses dois, o exemplo apodrece na primeira variável nova e o help passa a mentir.

## Validação na startup

Configuração inválida **derruba o processo antes de servir tráfego**, com todos os erros
agrupados:

```text
configuração inválida:
- DATABASE_URL: obrigatória
- SCHOOL_TIMEZONE: "BRT" não é identificador IANA, ex. America/Sao_Paulo
- FOLLOWUP_WORKER_ENABLED: "sim" não é booleano
- LOG_LEVEL: "verbose" não é debug, info, warn ou error
```

Regras:

- Nada de `os.Getenv` espalhado: um pacote `config` carrega, valida e expõe struct tipada.
- Toda variável é obrigatória; campo dependente é obrigatório **quando** o que o exige
  estiver definido (ex.: `WA_PROVIDER` exige token e segredo).
- Presença não basta: enum, booleano, inteiro, duração, fuso IANA e URL são validados no
  tipo, com o valor ofensor na mensagem.
- A mensagem cita o **nome** da variável e o valor recebido; nunca o valor de segredo.

## Variáveis previstas

| Grupo | Variáveis | Obrigatória sempre? |
| --- | --- | --- |
| Base | `ENVIRONMENT`, `PORT`, `LOG_LEVEL`, `SCHOOL_TIMEZONE` | sim |
| Banco | `DATABASE_URL` | sim |
| Canal | `WA_PROVIDER`, `WA_TOKEN`, `WA_PHONE_NUMBER_ID`, `WA_WABA_ID`, `WA_HMAC_SECRET` | só com `WA_PROVIDER` definido |
| Templates | `WA_TEMPLATE_*` (nomes por chave do playbook) | só com canal ativo |
| Bot/worker | `FOLLOWUP_WORKER_ENABLED`, `FOLLOWUP_BATCH_SIZE` | sim |
| IA | `LLM_API_KEY`, `LLM_MODEL`, `LLM_TIMEOUT_MS` | chave e modelo só com IA ligada |
| Mídia | `MEDIA_BUCKET`, `MEDIA_MAX_BYTES` | só com mídia ativa |
| Acesso | `SESSION_TTL_IDLE`, `SESSION_TTL_ABSOLUTE`, `ALLOWED_ORIGIN` | sim |

Variável nova entra no `.env.example` e na tabela no mesmo PR; `make config-check` prova que
o exemplo continua válido.

## Segredos

- Mascarados em qualquer log, sempre: `***` para valor curto, `***` + últimos 4 para longo.
- Proibidos em repositório, bundle, log, mensagem de erro e resposta de health.
- No `.env.example`, o nome aparece e o valor não.
- Rotação com sobreposição: aceitar o segredo antigo por uma janela antes de descartar.

### Gerar segredo local

Segredo de desenvolvimento é aleatório e descartável; nunca reaproveite o de outro ambiente:

```bash
openssl rand -hex 32      # 32 bytes em hex: bom para WA_HMAC_SECRET e WA_TOKEN de teste
```

- Cole o valor no `.env`, que é local e ignorado pelo Git — nunca no `.env.example`.
- `WA_HMAC_SECRET` assina o webhook; usar um valor curto ou previsível faz a assinatura ser
  adivinhável, que é o mesmo que não ter validação.
- Segredo de verdade (homologação e produção) vem do secret store, não de comando na
  máquina ([segurança](./seguranca.md)).

## Ambientes

| Ambiente | Regras |
| --- | --- |
| dev | `.env` criado por `make setup`, worker ligado, IA pode estar desligada, números de teste |
| homologação | variáveis do orquestrador, número dedicado de homologação |
| produção | variáveis do orquestrador, sem debug, alertas ligados, **nenhum default aplicado** |

**Número de teste** é configuração, não código (ADR-015): responde sem persistir e sem
enviar template.

## Fuso

`SCHOOL_TIMEZONE` é obrigatório e IANA (`America/Sao_Paulo`). Todo cálculo de horário
(lembrete de véspera, abertura de expediente, SLA) usa esse fuso — nunca o do servidor.

## O que não é configuração

- Texto de mensagem, perguntas e planos: vivem no playbook, no banco (ADR-008).
- Capacidade e faixa etária: são dados de turma.
- Regra de negócio (quantas reoferta, prazo de cadência): código, com ADR.
