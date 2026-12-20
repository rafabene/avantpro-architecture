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

- Validação espelhada do schema do contrato; erro por campo usando o `errors[].field`.
- Botão desabilitado durante submit, com feedback; nunca duplo-envio.
- Mensagem de erro com ação ("tentar de novo"), não só "erro".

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
- Formulário com `label` associado e erro anunciado.

## Performance

- Lista longa virtualizada: o caso comum é lista grande, não exceção.
- Code-split por rota; bundle inicial sem biblioteca de gráfico.
- Imagem servida por rota autenticada, com `loading="lazy"`.

## Proibições

- Segredo ou token no bundle.
- `dangerouslySetInnerHTML` com dado de terceiro.
- Lógica de autorização no cliente como única barreira (a decisão é do servidor).
