# Padrão de configuração

## Fonte e precedência

Seguindo [12-factor](https://12factor.net/config):

1. variável de ambiente do sistema (produção e homologação);
2. `.env` **apenas em desenvolvimento**, carregado por biblioteca;
3. **o default de desenvolvimento vive no `.env.example`**, não no código
   ([ADR-022](../products/prospecta/adr/022-default-de-configuracao.md)).

`.env` nunca é commitado; `.env.example` **é** commitado, completo e válido
([segurança](./seguranca.md)).

## Sem default no código

Não existe fallback: variável ausente é erro de subida. O motivo não é purismo — é que
default silencioso não gera erro, gera diagnóstico errado. Um processo que sobe como
`development` em produção loga texto em vez de JSON, libera CORS de `localhost` e liga um
worker sem ninguém ter decidido nada.

```go
// proibido
cfg.Port = get("PORT", "8080")

// correto
cfg.Port, err = required("PORT")
```

## `.env.example` como contrato

O arquivo concreto vive no repositório de código: é ele que responde "o que o produto precisa
para subir". A forma:

- **todas** as variáveis, inclusive as que ainda não têm uso;
- **valor válido** em cada uma: o que está ali é o default de desenvolvimento;
- comentário curto por grupo, dizendo o efeito, não o formato;
- segredo **sem valor** (`SEGREDO_DO_CANAL=`), com o recurso que o exige desligado;
- nenhuma linha comentada sem motivo: `#` significa "desligado de propósito", não "exemplo".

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

Variável        Obrigatória  Aceita                           Exemplo (dev)  Atual
ENVIRONMENT     sempre       development|staging|production   development    development
PORT            sempre       inteiro 1-65535                  8080           8080
LOG_LEVEL       sempre       debug|info|warn|error            debug          debug
DATABASE_URL    sempre       postgres://…                     postgres://…   ok
…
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
- <VARIAVEL_DE_FUSO>: "BRT" não é identificador IANA, ex. America/Sao_Paulo
- <VARIAVEL_BOOLEANA>: "sim" não é booleano
- LOG_LEVEL: "verbose" não é debug, info, warn ou error
```

Regras:

- Nada de `os.Getenv` espalhado: um pacote `config` carrega, valida e expõe struct tipada.
- Toda variável é obrigatória; campo dependente é obrigatório **quando** o que o exige
  estiver definido (ex.: provedor de canal definido exige token e segredo).
- Presença não basta: enum, booleano, inteiro, duração, fuso IANA e URL são validados no
  tipo, com o valor ofensor na mensagem.
- A mensagem cita o **nome** da variável e o valor recebido; nunca o valor de segredo.

O **inventário** de variáveis não vive aqui: a lista de hoje é o `.env.example`, e o que está
previsto por grupo é decisão do produto, no `arquitetura.md` dele. Variável nova entra nos dois
no mesmo PR, e `make config-check` prova que o exemplo continua válido.

## Segredos

- Mascarados em qualquer log, sempre: `***` para valor curto, `***` + últimos 4 para longo.
- Proibidos em repositório, bundle, log, mensagem de erro e resposta de health.
- No `.env.example`, o nome aparece e o valor não.
- Rotação com sobreposição: aceitar o segredo antigo por uma janela antes de descartar.

### Gerar segredo local

Segredo de desenvolvimento é aleatório e descartável; nunca reaproveite o de outro ambiente:

```bash
openssl rand -hex 32      # 32 bytes em hex: bom para segredo de webhook e token de teste
```

- Cole o valor no `.env`, que é local e ignorado pelo Git — nunca no `.env.example`.
- Segredo de webhook curto ou previsível faz a assinatura ser adivinhável, que é o mesmo que
  não ter validação.
- Segredo de verdade (homologação e produção) vem do secret store, não de comando na
  máquina ([segurança](./seguranca.md)).

## Ambientes

| Ambiente | Regras |
| --- | --- |
| dev | `.env` criado por `make setup`, workers ligados, integrações externas podem estar desligadas |
| homologação | variáveis do orquestrador, recurso dedicado (endereço ou número só de homologação) |
| produção | variáveis do orquestrador, sem debug, alertas ligados, **nenhum default aplicado** |

Recurso de teste (endereço, número, sandbox do provedor) é **configuração**, não código:
responde sem persistir e sem efeito real.

## Fuso

O fuso do negócio é variável obrigatória, identificador IANA. Como ele é usado no cálculo —
e por que nunca se usa o fuso do servidor — está em [tempo e fuso](./tempo-e-fuso.md).

## O que não é configuração

Configuração é só o que o **time** injeta por instância. O que é política da escola, o
que é igual em toda instância e o que é segredo têm casa própria, e o critério está em
[dado, ambiente ou segredo](./dado-ambiente-ou-segredo.md).
