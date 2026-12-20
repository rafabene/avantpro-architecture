# Padrão de revisão de código

## Tamanho e forma

- PR de até ~400 linhas de diff, fora de arquivo gerado. Acima disso, dividir por assunto.
- Um PR, um assunto. Refatoração e funcionalidade não viajam juntas.
- Código gerado (oapi, tipos do contrato) não é revisado linha a linha — revisa-se o
  contrato que o gerou.

## O que o revisor procura

| Dimensão | Pergunta |
| --- | --- |
| Comportamento | o código faz o que a descrição diz, inclusive no caminho triste? |
| Autorização | a rota declarou permissão? o objeto é autorizado, não só a ação? ([segurança](./seguranca.md)) |
| Erro | o erro está mapeado com `code` estável e sem detalhe interno? |
| Dado | `timestamptz`, centavos, `uuid`, constraint no banco? ([dados](./dados-e-migracoes.md)) |
| Integração | webhook com HMAC, dedupe e resposta rápida? ([integração](./integracao-provedor.md)) |
| Observabilidade | evento relevante logado com ids e sem PII? métrica de fila/canal afetada? |
| Teste | existe teste do caminho feliz **e** do caso de recusa? |
| Migração | `down` roda? expand/contract respeitado? |
| Fronteira | IA continua sem decidir nada? regra de negócio está no serviço, não na tela? |

Estilo não entra: formatter e linter resolvem; discussão de estilo em review é ruído.

## Comentários e nomes

- Comentário explica **por que**, não o quê. Código que precisa de "o que" está mal nomeado.
- Nome segue o vocabulário do produto (`negocio/glossario.md`) e a regra de
  [idioma](./glossario.md); sinônimo novo no código é bug de vocabulário.
- `TODO` só com dono e motivo; `TODO` órfão é dívida escondida.

## Definition of done

1. Teste automatizado cobrindo o comportamento novo (ou justificativa de por que não).
2. Erro catalogado, se o PR cria um `code` novo ([catálogo](./catalogo-de-erros.md)).
3. Migração com `down` testado, se mexeu no banco.
4. ADR ou atualização de documento, se a decisão muda arquitetura ou comportamento.
5. Commit no padrão que o release-it entende ([git](./git-workflow.md)).

## Regras de convivência

- Revisão em até 24h úteis; PR parado é PR que envelhece.
- Comentário traz sugestão concreta, não só "isso está errado".
- Autor resolve a thread; revisor confirma.
- **Não se aprova com CI vermelho**, nem "para destravar". Se precisa destravar, use o
  bypass de admin e registre o motivo.
- Discordância técnica se resolve com dado (teste, benchmark, documentação), não com
  hierarquia.

## Revisão de documento

Documento passa pelo mesmo crivo, com dois itens extras:

- a decisão está justificada, ou só descreve?
- o texto contradiz alguma ADR anterior? Se sim, uma das duas muda.
