# Padrão de frontend

Vale para o front da linha: SPA em React + Vite, com os tipos gerados do contrato
(`packages/contracts/`, no repositório de código).

## Estrutura

```text
src/
├── features/          # uma pasta por domínio de tela
│   └── <dominio>/
│       ├── components/
│       ├── hooks/
│       └── index.tsx
├── components/        # compartilhado, sem regra de negócio
├── api/               # cliente gerado do contrato
├── hooks/             # utilitários transversais
└── pages/             # só composição e rota
```

Regra: **regra de negócio de tela mora na feature**, não em componente compartilhado.

## Estado

- **TanStack Query** é o cache do servidor; nenhum dado remoto em store global.
- Estado local no componente; contexto só para tema, sessão e "tempo real desconectado".
- Sem Redux, sem store global até existir motivo concreto e registro.
- Mutação invalida a query afetada; nunca atualizar cache à mão sem necessidade.

## API

- Cliente gerado do OpenAPI (`openapi-typescript` + `openapi-fetch`); `fetch` manual com
  tipo escrito à mão é proibido.
- Erro consumido pelo `code` do Problem Details, nunca pela mensagem.
- `X-Request-Id` preservado no log do cliente para correlacionar com o servidor.

## Tempo real (SSE)

- `EventSource` com `Last-Event-ID`; reconexão com backoff.
- Evento traz **`{tipo, id}`**; a tela busca o objeto pela query — não monta estado a partir
  do evento.
- Indicador visível de "tempo real desconectado"; silêncio na tela é pior que aviso.
- Um stream por aba, fechado ao desmontar.

## Formulários

- Validação de **forma** é a nativa do navegador (`required`, `type`, `minLength`, `pattern`), e o
  front não reescreve o texto dela. Reimplementar a mesma regra no `onChange` é onde as duas
  passam a divergir.
- Validação de **regra** é do servidor, e é ele que diz o que corrigir em `errors[].message`
  ([mensagens](#mensagens)).
- Botão desabilitado durante submit, com feedback; nunca duplo-envio.
- Mensagem de erro com ação ("tentar de novo"), não só "erro".

## Mensagens

Cada tipo tem **uma** fonte de texto e **uma** âncora. A fonte diz *o que* a mensagem diz; a
âncora diz *onde* ela mora — e o padrão fixa a **âncora**, não o pixel: a mensagem aparece **onde
está o que ela explica**. Componente e estilo ficam no `apps/web`.

| Tipo | Onde aparece | Ancorada em | Texto vem de | `role` |
| --- | --- | --- | --- | --- |
| erro de **campo** | junto do campo que falhou, por `errors[].field` | o campo | `errors[].message` | do input (`aria-describedby`) |
| erro do **formulário** | no **topo** do formulário, sob o título | o formulário | `detail` do Problem | `alert` |
| mensagem do **sistema** | topo da tela de destino | a tela | o **estado** da navegação, que carrega o texto | `status` |
| **degradação** | faixa fixa, no topo da área afetada | a área afetada | o estado do recurso | `status` |
| **recusa** | junto do controle, **antes** da ação | o controle bloqueado | a condição que bloqueia | — (o controle já está desabilitado) |
| **vazio** | no lugar do conteúdo | a área do conteúdo | a tela | — |

A âncora também **explica** o `role`: o que se ancora num campo ou num formulário **interrompe**
(`alert`); o que se ancora na tela ou numa área **espera** (`status`).

### Redação

- **O texto fala com quem está usando, não sobre o nosso sistema.** "Corpo", "CSRF", "payload",
  "assinatura" e "entrega" são palavras nossas; o `detail` diz o que aconteceu **para o usuário**.
- **Duas formas, uma por âncora**: o `detail` (formulário, tela) é **frase**, com ponto final; o
  `errors[].message` (campo) é **rótulo curto**, sem ponto — ele vive colado no campo, e ali a
  frase inteira atrapalha.
- **Diz o que fazer** quando há o que fazer ("Confira o e-mail e a senha…", "Entre de novo."), e
  não culpa a pessoa pelo que não é dela: `INVALID_CSRF` é *"A sessão perdeu a validade"*, não
  *"token inválido"*.
- **A recusa que não chega a uma tela não finge ser para o usuário**: o erro de webhook é técnico
  de propósito, e o código diz isso.

### Severidade

O tipo diz *onde* a mensagem mora; a severidade diz *com que força*. São **eixos separados** — a
mesma mensagem do sistema é informação quando confirma e atenção quando avisa.

| Severidade | Quando | Cor (papel) |
| --- | --- | --- |
| **informação** | algo esperado: confirmação, vazio, estado normal | neutra |
| **atenção** | pede o olho, mas não impede: degradação, recusa, contexto | âmbar |
| **erro** | impediu a ação: campo inválido, recusa da API | vermelha |

- **A cor é um papel, não um valor**: a paleta e o token são do `apps/web`.
- **Cor nunca é o único sinal**: o texto da mensagem já diz o que aconteceu, e a cor confirma; num
  indicador sem texto (um ponto, um selo) a severidade vem com palavra ou ícone — quem não
  distingue vermelho de verde perderia a informação (WCAG 1.4.1). O contraste AA já vale aqui.
- A mensagem do sistema **leva a severidade junto do texto** no estado: quem navega sabe o que
  aconteceu e com que força.

- **O `code` decide comportamento, nunca texto.** A tela faz `switch` no `code` para escolher o
  que *fazer* (voltar ao login, esperar, tentar de novo) — a frase vem no corpo. O front não
  guarda cópia do texto de erro.
- **`detail` e `errors[].message` são escritos para o usuário** — curados, sem SQL, stack ou nome
  de tabela —, e é por isso que a tela os mostra direto. `title` é a categoria, e não aparece.
- **A API manda todos os erros de campo de uma vez**; a tela mostra todos, nunca só o primeiro.
- **O erro do formulário não encosta num campo**: no topo, ele lê como *do formulário*; logo abaixo
  do último campo leria como *daquele campo* — e "e-mail ou senha inválidos" vira "senha errada",
  que é outra coisa (e a ADR-018 exige que os dois casos tenham o **mesmo** texto).
- **Regra só da tela** — o navegador não a expressa e o contrato não a cobre (as duas senhas
  batem, por exemplo) — tem o texto na própria tela. É uma **exceção declarada**.
- **Falha sem resposta** (rede caída, timeout, processo morto) não tem `detail`: a tela usa **um**
  texto próprio, genérico e único no app — o mesmo para toda falha de transporte.
- **A mensagem do sistema carrega o texto no estado da navegação**, não numa chave de dicionário
  nem num query param: quem navega sabe o que aconteceu e escreve a frase; a tela de destino só
  conta. Navegue com `replace` para não voltar e revê-la.
- **E a mensagem é consumida, não decorativa.** A tela a lê **uma vez** e apaga o estado do
  histórico: sem isso, um `F5` a ressuscita — `location.state` é `history.state`, e o navegador o
  preserva entre recarregamentos (medido). E ela **morre quando a tela age**: o primeiro envio a
  tira, para o aviso não competir com o erro que acabou de aparecer.
- **Sem toast.** A confirmação é a mensagem do sistema ou o estado da própria tela: o que aparece
  e some sozinho não é lido por leitor de tela e não deixa rastro.
- A degradação é **estado**, não evento: fica enquanto durar, com o motivo. Quais recusas cada
  tela mostra está no [interface](../products/prospecta/interface.md).

## Estados obrigatórios por tela

Toda tela entrega os cinco: **carregando** (esqueleto, não spinner de página inteira),
**vazio** (com ação), **erro** (com código e retry), **sem permissão** (explica o papel
necessário) e **desconectado** (tempo real).

## Datas e números

- Formatar sempre no fuso do negócio ([tempo e fuso](./tempo-e-fuso.md)); nunca
  `toLocaleString()` sem timezone.
- Dinheiro vem em centavos e é formatado na borda de exibição.
- Data relativa ("há 5 min") só em lista; detalhe mostra data absoluta.

## Texto e idioma

- Rótulo de enum vem do dicionário de interface; **nunca exibir o valor cru**
  (`em_analise` → "Em análise").
- Vocabulário do [glossário do produto](../products/prospecta/negocio/glossario.md); acento é
  permitido na tela, não no
  identificador.
- Conteúdo de terceiro é renderizado como **texto puro** ([segurança](./seguranca.md)).

## Acessibilidade mínima

- Foco visível em tudo; navegação por teclado na lista e no formulário de envio.
- Contraste AA; alvo de toque de 40 px.
- `aria-live="polite"` para mensagem nova; nunca mover o foco sem ação do usuário.
- `role="alert"` no erro de formulário e `role="status"` na mensagem do sistema ([mensagens](#mensagens)).
- Formulário com `label` associado e erro anunciado.

## Performance

- Lista longa virtualizada: o caso comum é lista grande, não exceção.
- Code-split por rota; bundle inicial sem biblioteca de gráfico.
- Imagem servida por rota autenticada, com `loading="lazy"`.

## Proibições

- Segredo ou token no bundle.
- `dangerouslySetInnerHTML` com dado de terceiro.
- Lógica de autorização no cliente como única barreira (a decisão é do servidor).
