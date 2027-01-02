# Spike: hospedagem do binário (VPS, PaaS ou container gerenciado)

- **Issue**: <https://github.com/rafabene/avantpro-architecture/issues/19>
- **Épico pai**: [F0.6 Ambiente de homologação e entrega](https://github.com/rafabene/avantpro-architecture/issues/11)
- **Data da evidência**: 2026-12-28 (medição inicial); ampliada em **2026-12-28** com o candidato
  **VPS + Traefik (Hostinger)** e com os preços **cotados também em BRL** (câmbio PTAX e IOF de
  **2026-12-28** — ver "Como os preços foram convertidos para BRL").
- **Revisão**: **2027-01-02** — medição do processo, custo dos dois ambientes, região dos
  fornecedores, a resposta sobre residência de dados, o Lightsail como VPS e o momento de contratar.
  A recomendação mudou.
- **Estado**: evidência levantada e recomendação proposta. A **decisão** vive na ADR de hospedagem
  ([#134](https://github.com/rafabene/avantpro-architecture/issues/134)), que este spike alimenta;
  este documento registra o que foi medido e por quê.

## Objetivo

Responder **onde o binário roda** — VPS, PaaS ou container gerenciado — considerando HTTPS
público, Postgres gerenciado, deploy repetível, custo e backup, **e registrar o motivo de cada
alternativa descartada**, não só a escolhida. É insumo para a ADR de hospedagem que o épico
exige **antes do primeiro deploy**.

Fora de escopo: a entrega do front já está decidida na
[ADR-020](../adr/020-front-embutido-no-binario.md) (um binário, uma
origem, sem CDN); este spike não a reabre. Produção com o número da escola, autoscaling e
multi-região também estão fora.

## O que o produto é (evidência medida)

Medições feitas no repositório de código `avantpro-prospecta`, commit `17c92c3`, em 2026-12-28.

### Build e tamanho do artefato

`make build` (o alvo que embute o front) rodou de ponta a ponta em **~12,5 s**:

```text
dist/index.html                   0.40 kB │ gzip:   0.27 kB
dist/assets/index-DEG42eX-.css   13.38 kB │ gzip:   3.57 kB
dist/assets/index-DMiNI5FT.js   418.01 kB │ gzip: 128.23 kB
binário em apps/api/bin/prospecta
```

| Medida | Valor |
| --- | --- |
| Binário `darwin/arm64` (build local, `-s -w -trimpath`) | 15.644.946 bytes (**15,6 MB**) |
| Binário `linux/amd64` (o alvo de servidor) | 16.162.976 bytes (**16,2 MB**) |
| Binário `linux/amd64` comprimido (gzip) | 5.727.330 bytes (**5,7 MB**) |
| Tipo | ELF 64-bit, **estaticamente ligado**, stripped |

O tamanho e o link estático têm uma consequência prática: **o artefato cabe num container
mínimo** (`scratch` ou `distroless`), sem libc. Como o processo fala HTTPS com o provedor do
canal e com o LLM, a imagem **precisa carregar CA roots** — é um detalhe de imagem, não de
hospedagem, mas é o erro clássico de uma imagem `scratch`.

### O que o processo exige para subir

Lido de `apps/api/cmd/api/main.go` e da configuração validada:

- **Dependência externa única: PostgreSQL.** Não há Redis, broker, fila ou object store na
  v0.1 — o scheduler durável e a varredura de posse são tabelas no próprio banco
  ([ADR-003](../adr/003-scheduler-duravel-de-follow-up.md)). `MEDIA_BUCKET=local`
  existe na configuração, mas o storage de mídia só entra na v0.5.
- **Configuração obrigatória e sem default** ([ADR-022](../adr/022-default-de-configuracao.md)):
  variável ausente derruba o processo na subida, com todos os erros juntos. O ambiente precisa
  injetar, no mínimo, `ENVIRONMENT`, `PORT`, `LOG_LEVEL`, `SCHOOL_TIMEZONE` e `DATABASE_URL`.
- **Porta vem de `PORT`**, e o processo escuta em `:PORT`.
- **Banco fora do ar não derruba a subida**: o pool abre, o `ping` tem timeout de 2 s e
  `/health/ready` responde `503` até o banco voltar. Só DSN inválido derruba.
- **Sondas de orquestrador já existem**: `GET /health/live` (sem dependência) e
  `GET /health/ready` (checa o banco). Servem liveness e readiness de qualquer plataforma.
- **Encerramento em `SIGTERM`**, com 10 s de prazo. Com um SSE aberto, o prazo **estoura** e o
  processo sai com erro: o stream não é fechado no encerramento (ver "Medição do processo").
- **A migração NÃO roda no `start`.** Ela é um comando separado (`apps/api/cmd/migrate`,
  `make migrate-up`), com as migrações **embutidas** no binário
  ([standard de dados](../../../standards/dados-e-migracoes.md)). Deploy repetível exige o passo
  de migração **antes** do restart — é o critério da filha #21.
- **TLS não é terminado pela aplicação**: o servidor é `ListenAndServe` puro. TLS e HSTS têm de
  vir da plataforma ou de um proxy. A aplicação hoje **não** emite `Strict-Transport-Security`
  (só `X-Content-Type-Options`, `Referrer-Policy` e `X-Frame-Options`) — o critério "HSTS ativo"
  da filha #20 é um passo a mais, na plataforma ou no código.

- **O IP do cliente é o do proxy**: a aplicação não lê `X-Forwarded-For`. Atrás de qualquer proxy, o
  teto de tentativas de login por IP passa a ser um só para todo mundo.

### Medição do processo

Binário `linux/arm64` em container com limite de **512 MB** sem swap, Postgres 17 em outro
container, em **2027-01-02**:

| Situação | Resultado |
| --- | --- |
| Parado | 82 MB |
| Depois de 1 login, com 10 conexões SSE | 147 MB |
| 4 logins simultâneos | 276 MB |
| 8 logins simultâneos | **processo morto** |
| `SIGTERM` sem SSE aberto | 0,1 s, saída 0 |
| `SIGTERM` com SSE aberto | **10,1 s, saída 1** |
| 20 logins errados pelo mesmo proxy, com `X-Forwarded-For` distintos | login correto de outra pessoa recebe **429** |

O uso normal cabe em 512 MB. O que não cabe é o pico de login: cada verificação de senha usa 64 MB
(Argon2id), e não há limite de verificações simultâneas. Os três defeitos — memória no login, IP do
cliente e encerramento com SSE — são **do código, e não da hospedagem**: valem para qualquer
candidato com proxy. Os dois primeiros precisam ser corrigidos antes de o ambiente ficar público.

### Superfície HTTP que a hospedagem precisa respeitar

- Rotas de API em `/api/v1/*`, sonda em `/health/*`, webhook em `POST /webhooks/whatsapp`.
- **SSE** em `GET /api/v1/eventos` ([ADR-006](../adr/006-frontend-react-spa.md)):
  conexão longa — a plataforma não pode matá-la por ociosidade sem aviso.
- Fallback da SPA em `/*`, **exceto** `/api`, `/health` e `/webhooks` — nenhuma plataforma pode
  ser escolhida esperando que ela sirva estático à parte; ela recebe **uma** origem
  ([ADR-020](../adr/020-front-embutido-no-binario.md)).

### O webhook: por que a instância não pode cair

Confirmado em código (`apps/api/internal/httpapi/webhook.go` e
`apps/api/internal/whatsapp/pilot/webhook.go`) e na
[ADR-017, regra 7](../adr/017-provedor-pilot-status.md):

- O provedor **repete a entrega 8 vezes em cerca de 67 minutos** quando recebemos `5xx`.
- Se o nosso endpoint falha de forma persistente, o provedor **pausa a entrega**
  (`circuitOpen`) e guarda os eventos por **no máximo 48 h**.
- A ingestão responde `200` só quando **gravou**.

Consequência dura: **a plataforma não pode dormir, escalar a zero ou derrubar a instância no
meio** de uma janela de webhook. Um ambiente que hiberna por ociosidade perde eventos e pode
acionar o `circuitOpen` do provedor.

## Critérios de decisão (o que a hospedagem tem de satisfazer)

| # | Critério | Origem |
| --- | --- | --- |
| C1 | HTTPS público com domínio e TLS válido | filhas [#20](https://github.com/rafabene/avantpro-architecture/issues/20), [#24](https://github.com/rafabene/avantpro-architecture/issues/24) |
| C2 | Instância **always-on** (webhook e SSE), sem scale-to-zero | [ADR-017, r.7](../adr/017-provedor-pilot-status.md); [#24](https://github.com/rafabene/avantpro-architecture/issues/24) |
| C3 | Postgres (gerenciado ou container) sem acesso público, com TLS | filha [#112](https://github.com/rafabene/avantpro-architecture/issues/112) |
| C4 | Deploy **por tag/imagem**, sem passo manual | filhas [#21](https://github.com/rafabene/avantpro-architecture/issues/21), [#115](https://github.com/rafabene/avantpro-architecture/issues/115) |
| C5 | **Migração antes do restart**, de forma automática | [standard de dados](../../../standards/dados-e-migracoes.md); [#21](https://github.com/rafabene/avantpro-architecture/issues/21) |
| C6 | Rollback para a versão anterior sem drama | [#21](https://github.com/rafabene/avantpro-architecture/issues/21), [#115](https://github.com/rafabene/avantpro-architecture/issues/115) |
| C7 | Segredos por ambiente fora do repositório, com rotação | filhas [#22](https://github.com/rafabene/avantpro-architecture/issues/22), [#116](https://github.com/rafabene/avantpro-architecture/issues/116) |
| C8 | Backup cifrado com **restore ensaiado** | filhas [#23](https://github.com/rafabene/avantpro-architecture/issues/23), [#117](https://github.com/rafabene/avantpro-architecture/issues/117) |
| C9 | Reconstruir o ambiente pela mesma receita (homologação → produção) | filha [#114](https://github.com/rafabene/avantpro-architecture/issues/114) |
| C10 | Custo proporcional a **uma escola** | escopo do épico — qualquer opção superdimensionada é custo e complexidade sem contrapartida |

## Alternativas comparadas

### Por categoria

| Critério | VPS + Traefik (self-managed) | PaaS (imagem/tag + Postgres gerenciado) | Container gerenciado | Orquestrador gerenciado (K8s) |
| --- | --- | --- | --- | --- |
| C1 TLS + domínio | **Traefik + ACME** (certificado automático; o volume do ACME é nosso) | automático | automático (LB/ingress) | automático (ingress) |
| C2 always-on | sim (VPS sempre ligado) | sim (instância paga) | sim | sim |
| C3 Postgres | **nosso** container + volume | gerenciado | gerenciado | gerenciado |
| C4 deploy por tag | **nosso** (systemd/docker + script) | nativo | nativo | nativo (CD) |
| C5 migração antes do restart | **nosso** script | **hook de pré-deploy** | script no entrypoint | Job/initContainer |
| C6 rollback | trocar binário à mão | 1 clique / 1 chamada de API | revisão anterior | re-deploy da tag |
| C7 segredos + rotação | **nosso** (arquivo/.env) | secret store do plano | secret store | Secret/SealedSecret |
| C8 backup + restore | **nosso** (pg_dump cifrado + ensaio) | gerenciado (PITR/backup) | gerenciado | gerenciado |
| C9 receita reproduzível | Ansible/Terraform nossos | blueprint/IaC do plano | IaC do provedor | Helm/manifests nossos |
| C10 custo 1 escola | o menor | baixo | baixo a médio | **alto** |

### Como os preços foram convertidos para BRL

O preço de tabela do fornecedor é a fonte; o BRL é uma leitura dele. Três insumos entram na conta,
todos com fonte e data:

| Insumo | Valor | Fonte | Data |
| --- | --- | --- | --- |
| Câmbio **USD → BRL** (PTAX venda) | **R$ 5,6691** | Banco Central do Brasil, série PTAX (Olinda) | **2026-12-28** |
| Câmbio **EUR → BRL** (PTAX venda) | **R$ 6,0529** | Banco Central do Brasil, série PTAX (Olinda) | **2026-12-28** |
| **IOF-câmbio** — compra no exterior com cartão | **3,5%** | Decreto 6.306/2007, art. 15-B, VII, redação do Decreto 12.499/2025 (texto compilado do Planalto) | consultado em **2026-12-28** |

- **A linha em BRL é uma foto do dia.** A cotação é a de **2026-12-28**; daqui a três meses ela está
  velha. Quem decidir de novo consulta a PTAX do dia e refaz: `preço em moeda × PTAX × 1,035`.
- **O IOF (3,5%) só incide no que é cobrado em moeda estrangeira.** Os preços em **BRL da Magalu Cloud
  não pagam IOF** — a leitura "com IOF" não se aplica a eles.
- **O spread do emissor do cartão NÃO está incluído.** A PTAX é a referência pública; o cartão aplica
  a taxa dele (PTAX + spread, que varia por banco e por dia). Logo, a coluna "com IOF" é o **piso** do
  custo em reais, não a fatura.
- **Impostos: a comparação mente se não disser isto.** O preço da **Magalu Cloud já inclui os impostos
  brasileiros** ("preços em reais (R$), com impostos incluídos"); o do provedor de fora, convertido,
  **não inclui** imposto brasileiro nenhum além do IOF. Ou seja, o de fora parece mais barato do que é.
- **Períodos diferentes exigem normalização.** Tudo está em **R$/mês**, mas a Hostinger cobra **24
  meses adiantados** — por isso a linha dela traz também a **saída de caixa de uma vez**: R$ 38 por
  mês e R$ 914 de uma vez não são a mesma decisão.

### Candidatos concretos, com preço público

Todos os preços abaixo são **de tabela dos fornecedores**, lidos em **2026-12-28**; a fonte está no
link de cada linha. Não são cotação nem promessa de fatura. O BRL usa a PTAX e o IOF acima (sem IOF ·
**com IOF**).

| Categoria | Candidato | Configuração de referência | Preço de tabela (original) | **R$/mês** (sem IOF · **com IOF**) | Fonte |
| --- | --- | --- | --- | --- | --- |
| PaaS | **Render** | web service `0.5c-512mb` + Postgres `0.1c-256mb` + 5 GB de banco | ≈ US$ 14,50/mês | **82,20 · 85,08** | <https://render.com/pricing> |
| PaaS | **Railway** | plano Hobby (US$ 5 de uso incluídos) | US$ 5/mês | **28,35 · 29,34** | <https://railway.com/pricing> |
| PaaS | **Fly.io** | 1 Machine `shared-cpu-1x` 512 MB + Managed Postgres Developer | ≈ US$ 9,39/mês | **53,23 · 55,10** | <https://fly.io/docs/about/pricing/> |
| Container gerenciado | **DigitalOcean App Platform** | container 1 vCPU/1 GB + Development Database 512 MiB | US$ 12 + US$ 7 ≈ US$ 19/mês | **107,71 · 111,48** | <https://www.digitalocean.com/pricing/app-platform> |
| Container gerenciado | **AWS Lightsail** | container Nano + Load Balancer + Managed DB 1 GB | US$ 7 + US$ 18 + US$ 15 = US$ 40/mês | **226,76 · 234,70** | <https://aws.amazon.com/lightsail/pricing/> |
| VPS (BR) | **AWS Lightsail** (lido em 2027-01-02) | 2 vCPU com rajada/1 GB/40 GB + disco adicional de 8 GB para o banco | US$ 7 + US$ 0,80 = US$ 7,80/mês | **44,22 · 45,77** | <https://aws.amazon.com/lightsail/pricing/> |
| VPS (BR) | **AWS Lightsail** (lido em 2027-01-02) | 2 vCPU com rajada/2 GB/60 GB + disco adicional de 8 GB | US$ 12 + US$ 0,80 = US$ 12,80/mês | **72,56 · 75,10** | <https://aws.amazon.com/lightsail/pricing/> |
| VPS | **Hetzner Cloud** | 2 vCPU/4 GB/40 GB (EUR) | € 5,49–5,99/mês (excl. IVA) | **33,23–36,26 · 34,39–37,53** | <https://www.hetzner.com/cloud/> |
| VPS | **DigitalOcean Droplet** | 1 GiB/1 vCPU/25 GiB | US$ 6/mês | **34,01 · 35,20** | <https://www.digitalocean.com/pricing/droplets> |
| VPS (BR) | **Hostinger KVM 1** | 1 vCPU/4 GB/50 GB/4 TB | 1º ciclo US$ 6,49/mês (24 meses adiantados) → renova US$ 11,99 | **36,79 · 38,08** → renova **67,97 · 70,35** | <https://www.hostinger.com/vps/servers/brazil> |
| VPS (BR) | **Hostinger KVM 2** | 2 vCPU/8 GB/100 GB/8 TB | 1º ciclo US$ 8,99/mês → renova US$ 14,99 | **50,97 · 52,75** → renova **84,98 · 87,95** | <https://www.hostinger.com/vps/servers/brazil> |
| VPS (BR) | **Magalu Cloud VM** | 1 vCPU/2 GB/20 GB | **R$ 54,99/mês** (impostos inclusos) | **54,99** — BRL, **sem IOF** | <https://docs.magalu.cloud/docs/computing/virtual-machine/instance-types-and-pricing/pricing> |
| Postgres gerenciado (BR) | **Magalu Cloud DBaaS** | PostgreSQL Single Instance 1 vCPU/4 GB/10 GB | **R$ 94,22/mês** (impostos inclusos) | **94,22** — BRL, **sem IOF** | <https://docs.magalu.cloud/docs/dbaas/prices> |
| **Nuvem BR (par)** | **Magalu Cloud VM + DBaaS** | o par que substitui "Postgres gerenciado" ficando no Brasil | — | **149,21** — BRL, **sem IOF** | as duas linhas acima |
| K8s (BR) | **Magalu Cloud Kubernetes** | control plane + nodes | **R$ 330/mês** (só o control plane) + nós | **330,00** — BRL, **sem IOF** | <https://docs.magalu.cloud/docs/containers-manager/kubernetes/prices> |

**Região e limites que o preço não mostra** (lidos em 2027-01-02):

- **Render não tem região no Brasil**: são três nos EUA, Frankfurt e Singapura
  (<https://render.com/docs/regions>). O banco é cifrado em repouso, backup incluído, e o plano
  gratuito de workspace dá **3 dias** de restauração a um ponto no tempo.
- **Fly.io oferece Postgres gerenciado em São Paulo** (`gru`, <https://fly.io/docs/mpg>). Logo,
  ficar no Brasil **não** exige VPS nem Magalu. O preço em `gru` não foi confirmado: o de tabela é o
  das regiões mais baratas (US$ 3,69 da máquina + US$ 4 do banco, na releitura).
- **O Managed Postgres Developer do Fly.io é para desenvolvimento**: 20 conexões, sem restauração a
  um ponto no tempo e sem suporte
  (<https://fly.io/changelog/highly-available-managed-postgres-for-4-a-month.md>). O plano seguinte,
  Basic, custa **US$ 38/mês** mais armazenamento (<https://docs.fly.io/mpg/overview>).

- **Lightsail como VPS tem região em São Paulo**, cobra por hora até o teto mensal, sem adiantamento,
  e cifra em repouso o **disco adicional** e os snapshots dele; a documentação não diz o mesmo do
  disco do sistema. Por isso o Postgres fica no disco adicional
  (<https://aws.amazon.com/lightsail/faq/>). Instância **parada continua cobrando**: para não pagar, é
  preciso apagá-la.

### Custo dos dois ambientes

A tabela acima é de **um** ambiente. A produção tem banco e segredo separados da homologação
([#114](https://github.com/rafabene/avantpro-architecture/issues/114)), então a conta do piloto é a
de dois:

| Opção | Composição | **R$/mês com IOF** |
| --- | --- | --- |
| **Lightsail 1 GB**, homologação só durante o teste de versão | US$ 7,80 + horas de homologação | **45,77** + cerca de 8 a cada 5 dias ligada |
| Lightsail 1 GB, os dois sempre ligados | 2 × US$ 7,80 | **91,53** |
| Hostinger KVM 1, uma máquina para os dois | US$ 6,49 → renova US$ 11,99 | 38,08 → **70,35** |
| Hostinger KVM 1, uma máquina para cada | 2 × o valor acima | 76,16 → **140,70** |
| **Render** | 2 × US$ 14,50 | **170,16** |
| DigitalOcean App Platform | 2 × US$ 19 | **222,97** |
| Magalu Cloud VM + DBaaS (sem IOF) | 2 × R$ 149,21 | **298,42** |

Com uma máquina só, a homologação disputa CPU e memória com a produção, e uma falha da máquina
derruba as duas. O VPS ainda paga à parte o **destino do backup fora da máquina**: no
Lightsail, o snapshot custa US$ 0,05 por GB por mês, e a cópia fora da conta não foi cotada.

Um aviso de honestidade sobre a linha "Nuvem BR (par)": o **DBaaS** da Magalu é gerenciado, mas a
**VM** é IaaS — você continua operando o SO. Então "ficar no Brasil sem operar" é relativo: a Magalu
tira o banco das suas mãos e traz a fatura em BRL, não a operação inteira.

**Saída de caixa de uma vez (Hostinger, 1º ciclo de 24 meses adiantados):**

| Item | Original | R$ (sem IOF) | **R$ (com IOF)** |
| --- | --- | --- | --- |
| KVM 1, 24 meses adiantados | US$ 155,76 | R$ 883,02 | **R$ 913,92** |
| KVM 2, 24 meses adiantados | US$ 215,76 | R$ 1.223,17 | **R$ 1.265,98** |
| Renovação KVM 1 (mais 24 meses) | US$ 287,76 | R$ 1.631,34 | **R$ 1.688,44** |

## VPS + Traefik (Hostinger): o que foi medido

### Hostinger VPS

Fontes: <https://www.hostinger.com/vps-hosting> e <https://www.hostinger.com/vps/servers/brazil>,
lidas em **2026-12-28**.

Planos de tabela (USD). **A promoção é do primeiro ciclo e exige pagamento adiantado de 24
meses; a renovação tem preço maior** — os dois valores estão abaixo.

| Plano | vCPU | RAM | NVMe | Banda incluída | 1º ciclo (24 meses, adiantado) | Renovação | **R$/mês** (sem IOF · **com IOF**) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KVM 1 | 1 | 4 GB | 50 GB | 4 TB | **US$ 6,49/mês** (US$ 155,76 no total) | **US$ 11,99/mês** | **36,79 · 38,08** → renova **67,97 · 70,35** |
| KVM 2 | 2 | 8 GB | 100 GB | 8 TB | **US$ 8,99/mês** (US$ 215,76) | **US$ 14,99/mês** | **50,97 · 52,75** → renova **84,98 · 87,95** |
| KVM 4 | 4 | 16 GB | 200 GB | 16 TB | **US$ 12,99/mês** (US$ 311,76) | **US$ 28,99/mês** | **73,64 · 76,22** → renova **164,35 · 170,10** |

- **Faixa que serviria:** **1–2 vCPU e 4–8 GB de RAM** — o menor plano (KVM 1) já entrega 4 GB. O
  binário + Postgres + Traefik + Docker dividem a mesma caixa. A memória do processo está em
  "Medição do processo". O aperto do menor plano não é a RAM, é o
  **vCPU único** dividido com o Postgres; se ficar justo, o degrau é o KVM 2.
- **Região — tem datacenter no Brasil.** A página de VPS no Brasil fala em "our data center in
  Brazil" e é escolhida na criação. Regiões anunciadas: **EUA, Brasil**, Reino Unido, Alemanha,
  França, Lituânia, Índia, Indonésia, Malásia. **Mudar de região depois exige reinstalar o VPS, o
  que apaga dados, backups e snapshots.**
- **Gerenciado? Não — é VPS não gerenciado.** A própria FAQ: "You'll be responsible for your virtual
  private servers, we'll take care of the speed, uptime, and stability of our physical servers". O
  **SO, o patch, o firewall do SO, o Docker, o TLS e o banco são nossos**; a Hostinger oferece
  firewall gerenciado (AI firewall) e DDoS como recurso, não como operação do SO. Há acesso root,
  terminal no navegador e nível de API.
- **Backup e snapshot** (fontes: <https://www.hostinger.com/support/1583232-how-to-back-up-or-restore-a-vps-at-hostinger/>
  e <https://docs.hostinger.com/vps/snapshots-and-backups>, última atualização 2026-12-03):
  - Backup automático **semanal** ligado por padrão, guardando **2 cópias** (a nova substitui a mais
    antiga); backup **diário** é **add-on pago** (2 diárias + 2 semanais). Ele restaura o **VPS
    inteiro** — "you can't restore single files from them". Restaurar sobrepõe tudo, trava o
    servidor e pode levar ~30 min.
  - Snapshot é **manual**, só **um** por vez, e **expira em 1 dia**.
  - **O que ele NÃO cobre — e é o ponto do C8:** a Hostinger **não cifra backup nem snapshot em
    repouso**, e **nem o disco do VPS** ("Hostinger doesn't encrypt VPS disks, automated VPS backups,
    or VPS snapshots at rest"; o trânsito é cifrado). Cifrar o volume do Postgres também é nosso.
    Logo, para o C8 (backup cifrado com restore ensaiado) **isso não serve como resposta**: o backup
    cifrado continua sendo **nosso** (`pg_dump` + cifra + destino fora da caixa), e o backup da
    Hostinger é uma rede de segurança grossa, não o que a filha #23 pede.
- **Banda:** 4 TB incluídos no KVM 1. SSE é conexão longa e ociosa (heartbeat) e o webhook é rajada —
  a banda não é o gargalo do piloto. **A tarifa de estouro não foi apurada** (não está publicada
  nessa página).

### Traefik

Fontes: ACME <https://doc.traefik.io/traefik/https/acme/>, provider Docker
<https://doc.traefik.io/traefik/providers/docker/> e rótulos do Docker
<https://doc.traefik.io/traefik/reference/routing-configuration/other-providers/docker/> — todas
lidas em **2026-12-28**.

**O que o Traefik resolve de fato:**

- **ACME / Let's Encrypt**: emite o certificado e **renova sozinho** (certificado de 90 dias, renova
  30 dias antes de expirar). É o C1 resolvido sem certificado manual.
- **Provider do Docker**: lê **rótulos** dos containers e monta a rota sozinho — o container novo
  sobe e já ganha rota, sem editar arquivo de proxy.
- **Health check do serviço** (`traefik.http.services.<svc>.loadbalancer.healthcheck.path`,
  `.interval`, …): tira do balanceamento o container que não responde. É o que permite trocar versão
  sem mandar tráfego para um container doente.

**O que continua sendo nosso:**

- **A pegadinha do volume do ACME.** A conta e o certificado vivem num arquivo (`acme.json`, a opção
  `acme.storage`). Se esse volume se perde — o box é recriado, o volume não foi para o backup —, o
  Traefik **tenta reemitir** o certificado. O Let's Encrypt limita a **5 certificados por conjunto
  exato de identificadores a cada 7 dias**, **sem override** (e 50 por domínio registrado / 7 dias)
  — fonte <https://letsencrypt.org/docs/rate-limits/>, atualizada em **2026-08-05**. Renovação por
  ARI é isenta; **reemissão por volume perdido não é renovação** e queima a cota. Consequência
  direta: **o volume do ACME entra no backup**, e o primeiro deploy usa o ambiente de *staging* do
  Let's Encrypt.
- **Zero downtime de verdade não sai de um container só.** Um `docker compose up -d` derruba o
  container antigo e sobe o novo — há um intervalo. Zerar o intervalo exige desenho com **duas
  instâncias atrás do Traefik** (o health check tira a que sai) ou blue-green. O épico pede "restart
  com zero downtime" (filha #21), então isso é **trabalho nosso**, não um botão.
- **Traefik precisa do socket do Docker**, e a própria doc marca o risco: "if Traefik is attacked,
  then the attacker might get access to the underlying host".
- **O front embutido não muda nada aqui.** Como o binário serve front e API na mesma origem
  (ADR-020), o Traefik só faz proxy para **um** container: não há estático à parte para servir, nem
  CORS, nem caminho separado de `/api`.

### VPS + Traefik contra os C1–C10

| Critério | Quem resolve | Fica conosco |
| --- | --- | --- |
| C1 HTTPS + domínio | **Traefik + ACME** | manter o volume do ACME no backup; ports 80/443 |
| C2 always-on | **VPS** (sempre ligado) | nada |
| C3 Postgres | — | **nós**: container Postgres, sem porta pública, TLS |
| C4 deploy por tag | — | **nós**: CI builda e publica a imagem; script faz pull + up |
| C5 migração antes do restart | — | **nós**: passo de `migrate up` no script/CI antes do restart |
| C6 rollback | — | **nós**: guardar a tag anterior e redeployá-la |
| C7 segredos + rotação | — | **nós**: Docker secrets/arquivo no box + procedimento de rotação |
| C8 backup cifrado + restore ensaiado | — | **nós**: backup da Hostinger **não** é cifrado nem granular |
| C9 receita reproduzível | — | **nós**: `docker compose` + `.env` + script de bootstrap |
| C10 custo 1 escola | **VPS** — o mais barato | horas de operação |

Em uma linha: o Traefik resolve **C1 e parte do C2**; **C3 a C9 continuam sendo nosso trabalho** —
exatamente o que as filhas #21, #22, #23 e #112 definem. Não é um "vem pronto"; é o mesmo escopo,
com a infraestrutura na nossa mão.

## Motivo de cada rejeição

- **Orquestrador gerenciado (Kubernetes)** — rejeitado. O control plane sozinho custa
  R$ 330/mês na Magalu Cloud; um cluster para **uma instância** e **uma escola** é custo e
  operação sem contrapartida. K8s passa a fazer sentido a partir de multi-instância, multi-tenant
  ou vários ambientes simultâneos — nenhum é o piloto.
- **VPS na Hostinger** — perde para o Lightsail: o disco não é cifrado em repouso, e o preço do
  1º ciclo exige 24 meses adiantados, prazo maior que o de um piloto.
- **VPS na DigitalOcean ou na Hetzner** — custa cerca de R$ 10 a menos por mês, sem região no Brasil. A
  diferença não paga o registro de transferência internacional nem a latência.
- **PaaS (Render)** — é o que menos dá trabalho, e custa R$ 85,08 por mês por ambiente, quase o dobro
  do Lightsail. O dono do produto considerou caro para o piloto em 2027-01-02. Fica como alternativa
  se operar a máquina pesar demais.
- **Fly.io em São Paulo** — viável, e a primeira alternativa se os dados tiverem de ficar no Brasil.
  Não é o default porque o banco barato é de desenvolvimento, e o seguinte custa US$ 38/mês.
- **Container gerenciado "puro" (Lightsail *containers*, ECS Fargate)** — rejeitado. É viável, mas o piso
  do Lightsail é **US$ 40/mês (R$ 234,70 com IOF)** com Load Balancer obrigatório e um Postgres gerenciado cujo
  **degrau de 1 GB não tem criptografia em repouso** (a criptografia começa na faixa de
  US$ 30/mês) — atrito direto com o C8. ECS Fargate + RDS custa e configura mais para o mesmo
  resultado. O DigitalOcean App Platform não cai nessa rejeição: é essencialmente um PaaS com
  outro nome e permanece como alternativa aceitável.
- **Free tiers de PaaS e qualquer opção que escala a zero (Railway Free, Render Free, Cloud Run
  sem `min-instances`)** — rejeitados **para o ambiente que recebe webhook**. Instância que
  hiberna por ociosidade perde entrega (o provedor repete 8× em ~67 min e depois pausa com
  `circuitOpen`, guardando por ≤ 48 h) e derruba o SSE. O ambiente de homologação precisa de
  instância **paga always-on** (C2).
- **Hyperscaler no atacado (Cloud Run + Cloud SQL, ECS + RDS, AKS/EKS)** — rejeitados. Custo e
  cerimônia de IAM/rede muito acima da escala de uma escola, com o mesmo resultado de um PaaS.

## Recomendação

**VPS: AWS Lightsail de 1 GB em São Paulo, contratado só no fim da v0.5.** Custa cerca de
R$ 46/mês, com o Postgres na mesma máquina, em disco adicional cifrado.

- **Produção fica ligada; homologação só existe durante o teste de uma versão.** Ela é criada pela
  mesma receita, usada e apagada. Isso corta o segundo ambiente da conta, e cada versão ensaia a
  reconstrução (C9).
- **Mensal e sem adiantamento**: se o piloto não seguir, a conta para.
- **O preço da escolha é o trabalho**: C3–C9 ficam conosco — Postgres, deploy por tag, migração antes do
  restart, rollback, segredos, backup e atualização do sistema.

Três condições acompanham a escolha:

1. **Limitar os logins simultâneos antes de o ambiente ficar público.** Com 1 GB dividido com o
   Postgres e o Traefik, poucas tentativas ao mesmo tempo derrubam a API.
2. **O aperto de 1 GB é medido na homologação.** Se não couber, o degrau é o de 2 GB, R$ 75,10/mês.
3. **O backup sai da máquina.** O snapshot do Lightsail não substitui o backup com retenção definida da
   [#117](https://github.com/rafabene/avantpro-architecture/issues/117).

Os dados **podem** sair do Brasil (respondido pelo dono do produto em 2027-01-02); São Paulo foi
escolhido porque no Lightsail a tabela é a mesma (muda só a banda incluída, pela metade) e evita incluir a hospedagem no registro de transferência internacional
da [ADR-019](../adr/019-lgpd-retencao-e-eliminacao.md).

### Quando contratar

**No fim da v0.5, antes de ligar o bot**, e não agora. Até lá o produto se desenvolve contra o
provedor falso, e nenhum ticket do bot exige ambiente público. Pagar antes seria pagar por máquina
parada.

- **O que se abre mão**: a escola só começa a usar a inbox junto com o bot.
- **O risco**: descobrir tarde uma diferença entre o provedor falso e o real. Ele é coberto cedo por um
  teste do número de teste contra a máquina de desenvolvimento, por um túnel HTTPS, sem servidor.

### Por que o Render, se a escolha voltar a ser PaaS

A documentação confirma, explicitamente, os três pontos
que o épico exige e são raros de achar de graça — **deploy de imagem pré-construída com tag**,
**comando de pré-deploy** ("ideal para migrações de banco") e **rollback instantâneo** que reaproveita
o artefato anterior.

- Pre-deploy: <https://render.com/docs/deploys.md>
- Rollback: <https://render.com/docs/rollbacks.md>

O Render mantém a instância antiga atendendo até a nova responder ao health check, e só 60 s depois
manda o `SIGTERM`, com 30 s de prazo por padrão. O encerramento de 10 s com SSE cabe aí, mas sai com
erro.

### O câmbio e o IOF mudam a conclusão?

**Não.** Três checagens, todas com a PTAX e o IOF de 2026-12-28:

1. **A ordem é robusta ao câmbio.** Todas as opções de fora são multiplicadas pelo mesmo dólar (ou
   euro), então o câmbio **não muda a ordem entre elas**. A ordem de hoje, por ambiente, é
   **Lightsail (R$ 46) < Hostinger BR na renovação (R$ 70) < Render (R$ 85) < Magalu (R$ 149)**.
   Para o **Render** empatar com a **Magalu**, o dólar teria de ir a **≈ R$ 9,94** (hoje R$ 5,67 — **+75%**); para a **renovação da Hostinger** empatar com
   a Magalu, a **≈ R$ 12,02**. Nenhum desses cenários é plausível para uma decisão de piloto.
2. **O IOF não muda a ordem — só aproxima a Magalu.** Os 3,5% incidem **igualmente** sobre todas as
   opções em moeda estrangeira; encarecem as três na mesma proporção e reduzem a distância até a
   Magalu (que não paga IOF), **sem** torná-la a mais barata.
3. **Dólar mais alto favorece o VPS.** Ele encarece todos na mesma proporção, e a diferença em reais
   para o PaaS aumenta.

**Conclusão:** a recomendação é robusta ao câmbio e ao IOF na faixa plausível. O câmbio move o
**tamanho** da diferença, não a **ordem**.

### Arquitetura de entrega implícita (para as filhas)

1. `make build` → imagem de container mínima (front embutido + binário estático + CA roots),
   publicada num registry com a **tag** da release.
2. A mesma imagem carrega o binário da API e o comando de migração (`cmd/migrate`) — o
   artefato é um, o comando muda. Hoje `make build` só compila `cmd/api`; empacotar o
   `cmd/migrate` na imagem é um passo da filha #21.
3. **Homologação**: a migração roda **antes** do restart — hook de pré-deploy no PaaS, passo de
   script no VPS; o tráfego só vai para a instância nova depois do `/health/ready` responder `200`,
   e a antiga permanece viva durante a troca (no VPS, isso exige duas instâncias atrás do Traefik).
4. **Produção**: a **mesma tag** aprovada em homologação é promovida (filha #115), com aprovação
   registrada.
5. **Rollback**: volta a tag anterior. Como a migração é *forward-only*, o rollback só é seguro
   para uma versão compatível com o schema já aplicado
   ([ADR-020](../adr/020-front-embutido-no-binario.md)) — o runbook de
   deploy (#113) tem de dizer isso.

## Critério de revisão (o que me faria mudar de ideia)

1. **Operar a máquina pesar demais** — incidente repetido, restore que não funciona ou atualização
   atrasada → PaaS (Render), ou Fly.io se os dados precisarem ficar no Brasil.
2. **A escola precisar da inbox antes do bot** → contratar antes do fim da v0.5.
3. **SSE ou webhook incompatível** na plataforma escolhida (timeout de conexão longa, limite de
   requisição) → trocar de categoria/plano. Só o teste de fumaça (#20/#24) fecha isso.
4. **Provedor já contratado** pelo usuário/escola → a categoria recomendada continua, só muda o
   fornecedor.

## Perguntas que são do usuário (não do spike)

1. **Os dados podem sair do Brasil?** **Respondida em 2027-01-02: podem.**
2. **Custo mensal aceitável** — **respondida em parte**: o PaaS, a R$ 85,08 por ambiente, é caro para o
   piloto. A proposta é R$ 45,77, mais as horas de homologação e o spread do emissor do cartão.
3. **Preferência de provedor / conta existente.**
4. **Forma de pagamento/moeda.** O Lightsail tem preço em **USD**; PIX, boleto ou nota em BRL é
   restrição que empurraria para um provedor brasileiro.

## O que este spike não conseguiu apurar

- **Memória sob uso prolongado.** A medição é de picos curtos, em `arm64` e com banco vazio; falta
  repetir na homologação, em `amd64`.
- **Créditos e impostos da AWS.** Conta nova recebe até US$ 200 em créditos
  (<https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan/>); se
  valem para o Lightsail, e que imposto a AWS cobra no Brasil, não foi confirmado.
- **O aperto de 1 GB** com Postgres, Traefik e a API na mesma máquina.
- **Pré-deploy com imagem pronta no Render.** A documentação o oferece em web service pago, e não diz
  se vale para serviço criado de imagem. Só importa se a escolha voltar a ser PaaS.
- **Preço e plano do banco do Fly.io em São Paulo**, e o custo do destino do backup fora da máquina
  no VPS.
- **O VPS + Traefik não foi posto de pé.** Não subi box nem testei o desenho de zero downtime com
  duas instâncias atrás do Traefik, nem a primeira emissão do ACME no ambiente de *staging*. É
  desenho, não resultado.
- **Comportamento de SSE e de conexões longas em cada plataforma** (timeouts de proxy,
  keep-alive) — inclusive o Traefik e o proxy da Hostinger. Exige teste de fumaça — é o que as
  filhas #20 e #24 provam.
- **Preço efetivo final** de cada candidato (IVA, spread do cartão, eventuais add-ons). Usei preço
  de tabela com data; fatura real não foi simulada no console de nenhum provedor.
- **O spread do emissor do cartão.** A conversão usa a PTAX e o IOF, mas o cartão aplica a taxa dele
  (PTAX + spread, que varia por banco e por dia) — **não dá para cotar de fora**. A coluna "com IOF"
  é o **piso**, não a fatura.
- **Tributos além do IOF.** Verifiquei só o **IOF-câmbio de 3,5%** (Decreto 6.306/2007, art. 15-B,
  VII). Retenção na fonte, tributo sobre serviço estrangeiro ou outro encargo ligado à forma da
  contratação **não** foram verificados e **não** entram na conta.
- **A cotação é uma foto de 2026-12-28.** Serve para conferir a conta, não para prever a fatura.
- **Tarifa de estouro de banda da Hostinger** — não está publicada na página de preços; só confirmei
  os 4 TB incluídos no KVM 1.
- **Disponibilidade/estoque** dos planos Hetzner "cost-optimized": a própria página do fornecedor
  os marca como indisponíveis no momento da leitura.
- **Se já existe domínio e certificado** para a homologação (o `arquitetura.md` registra o
  ambiente de homologação como `TBD`).

## Observação de localização (a confirmar)

Este repositório **não tinha** pasta nem arquivo de spike antes deste documento; a estrutura do
produto em `README.md` e a tabela "Onde cada coisa vai" do `AGENTS.md` não reservam lugar para
spike (ADR, negócio, arquitetura, interface e runbook têm casa; spike, não). Seguindo a
convenção externa `docs/spike-*.md` e o escopo por produto, criei
`products/prospecta/docs/`. **Confirmar** se o lugar certo é `products/<produto>/docs/` (e
atualizar a estrutura do produto no README), ou `docs/` na raiz do repositório.

## Referências (lidas em 2026-12-28, salvo indicação)

- Render, preços: <https://render.com/pricing>
- Render, deploy e pré-deploy: <https://render.com/docs/deploys.md>
- Render, rollback: <https://render.com/docs/rollbacks.md>
- Render, regiões (2027-01-02): <https://render.com/docs/regions>
- Render, cifra do banco (2027-01-02): <https://render.com/docs/postgresql-creating-connecting>
- Railway, preços: <https://railway.com/pricing>
- Fly.io, preços: <https://fly.io/docs/about/pricing/>
- Fly.io, Managed Postgres (2027-01-02): <https://docs.fly.io/mpg/overview>
- DigitalOcean App Platform, preços: <https://www.digitalocean.com/pricing/app-platform>
- DigitalOcean Droplets, preços: <https://www.digitalocean.com/pricing/droplets>
- AWS Lightsail, regiões (2027-01-02): <https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-regions-and-availability-zones-in-amazon-lightsail.html>
- AWS Lightsail, cobrança e cifra (2027-01-02): <https://aws.amazon.com/lightsail/faq/>
- AWS Lightsail, preços (containers, bancos, load balancer): <https://aws.amazon.com/lightsail/pricing/>
- Hetzner Cloud, preços: <https://www.hetzner.com/cloud/>
- Magalu Cloud, preços de VM: <https://docs.magalu.cloud/docs/computing/virtual-machine/instance-types-and-pricing/pricing>
- Magalu Cloud, preços de DBaaS: <https://docs.magalu.cloud/docs/dbaas/prices>
- Magalu Cloud, preços de Kubernetes: <https://docs.magalu.cloud/docs/containers-manager/kubernetes/prices>
- Hostinger, preços de VPS: <https://www.hostinger.com/vps-hosting>
- Hostinger, VPS no Brasil: <https://www.hostinger.com/vps/servers/brazil>
- Hostinger, backup e restore de VPS: <https://www.hostinger.com/support/1583232-how-to-back-up-or-restore-a-vps-at-hostinger/>
- Hostinger, snapshots e backups (docs; última atualização 2026-12-03): <https://docs.hostinger.com/vps/snapshots-and-backups>
- Traefik, ACME (emissão e renovação): <https://doc.traefik.io/traefik/https/acme/>
- Traefik, provider do Docker: <https://doc.traefik.io/traefik/providers/docker/>
- Traefik, rótulos do Docker (health check): <https://doc.traefik.io/traefik/reference/routing-configuration/other-providers/docker/>
- Let's Encrypt, limites de emissão (atualizado 2026-08-05): <https://letsencrypt.org/docs/rate-limits/>
- Banco Central do Brasil, PTAX — série oficial de câmbio (usada para USD e EUR, PTAX venda de 2026-12-28): <https://www.bcb.gov.br/estabilidadefinanceira/historicocotacoes>
- Planalto, Decreto 6.306/2007 — Regulamento do IOF, texto compilado (art. 15-B, redação do Decreto 12.499/2025): <https://www.planalto.gov.br/ccivil_03/_ato2007-2010/2007/decreto/d6306.htm>

## Próximo passo

Agora: o teste do provedor real pelo túnel. No fim da v0.5: reler os preços e escrever a **ADR de
hospedagem** ([#134](https://github.com/rafabene/avantpro-architecture/issues/134)), com a categoria, o
fornecedor e a região, a alternativa descartada e o motivo, cobrindo TLS e migração no deploy. As
filhas #20 a #24 e #112 a #117 dependem dela e são, na maior parte, código e runbook nossos.
