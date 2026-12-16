# Padrão de configuração

## Fonte e precedência

Seguindo [12-factor](https://12factor.net/config):

1. variável de ambiente do sistema (produção e homologação);
2. `.env` **apenas em desenvolvimento**, carregado por biblioteca;
3. padrão no código, só para valores não sensíveis.

`.env` nunca é commitado; `.env.example` **é** commitado, com todas as variáveis e valores
inócuos (ADR-019, [segurança](./seguranca.md)).

## Validação na startup

Configuração inválida **derruba o processo antes de servir tráfego**, com todos os erros
agrupados:

```text
configuração inválida:
- DATABASE_URL: obrigatória
- WA_HMAC_SECRET: obrigatória
- SCHOOL_TIMEZONE: "America/Sao_Paulo" esperado no formato IANA, recebido "BRT"
- FOLLOWUP_WORKER_ENABLED: "sim" não é booleano
```

Regras:

- Nada de `os.Getenv` espalhado: um pacote `config` carrega, valida e expõe struct tipada.
- Campo obrigatório **quando** outro estiver definido (ex.: provider exige token).
- Enum validado na fronteira (`log_level`, `environment`).
- Duração e inteiro convertidos e checados, com o valor ofensor na mensagem.

## Variáveis previstas

| Grupo | Variáveis |
| --- | --- |
| Base | `ENVIRONMENT`, `PORT`, `LOG_LEVEL`, `SCHOOL_TIMEZONE` |
| Banco | `DATABASE_URL` |
| Canal | `WA_PROVIDER`, `WA_TOKEN`, `WA_PHONE_NUMBER_ID`, `WA_WABA_ID`, `WA_HMAC_SECRET` |
| Templates | `WA_TEMPLATE_*` (nomes por chave do playbook) |
| Bot/worker | `FOLLOWUP_WORKER_ENABLED`, `FOLLOWUP_BATCH_SIZE` |
| IA | `LLM_API_KEY`, `LLM_MODEL`, `LLM_TIMEOUT_MS` |
| Mídia | `MEDIA_BUCKET`, `MEDIA_MAX_BYTES` |
| Acesso | `SESSION_TTL_IDLE`, `SESSION_TTL_ABSOLUTE`, `ALLOWED_ORIGIN` |

## Segredos

- Mascarados em qualquer log, sempre: `***` para valor curto, `***` + últimos 4 para longo.
- Proibidos em repositório, bundle, log, mensagem de erro e resposta de health.
- Rotação com sobreposição: aceitar o segredo antigo por uma janela antes de descartar.

## Ambientes

| Ambiente | Regras |
| --- | --- |
| dev | `.env`, worker ligado, LLM pode ser desligado, números de teste |
| homologação | variáveis do orquestrador, número dedicado de homologação |
| produção | variáveis do orquestrador, sem debug, alertas ligados |

**Número de teste** é configuração, não código (ADR-015): responde sem persistir e sem
enviar template.

## Fuso

`SCHOOL_TIMEZONE` é obrigatório e IANA (`America/Sao_Paulo`). Todo cálculo de horário
(lembrete de véspera, abertura de expediente, SLA) usa esse fuso — nunca o do servidor.

## O que não é configuração

- Texto de mensagem, perguntas e planos: vivem no playbook, no banco (ADR-008).
- Capacidade e faixa etária: são dados de turma.
- Regra de negócio (quantas reoferta, prazo de cadência): código, com ADR.
