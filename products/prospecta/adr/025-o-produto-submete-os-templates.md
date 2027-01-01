# ADR-025: O template nasce do playbook, e o produto o submete

## Status

Proposta

Data: 2027-01-01

Revê a regra dos templates da [ADR-001](./001-whatsapp-cloud-api.md).

## Contexto

A [ADR-001](./001-whatsapp-cloud-api.md) decidiu que os **templates são versionados no repositório de código** e submetidos à aprovação; a [ADR-024](./024-playbook-de-versao-unica.md) decidiu que o playbook é **editado no lugar, e a edição vale na hora**.

As duas se contradizem **num ponto**, e ele apareceu na tela do Playbook: dentro da janela de 24h, o texto do playbook **é** a mensagem; **fora dela**, o que sai é o **template aprovado** na Meta — e não o texto. Para `utility` e `marketing`, **editar o texto não muda o que a escola envia**, e a tela dizia *"exige template aprovado"* sem dizer isso. Eram **duas cópias** do mesmo conteúdo, e só uma saía.

## Alternativas consideradas

1. **Manter os templates no código** (a de hoje): a escola edita o texto de uma mensagem de `marketing` e **nada muda** no envio; mudá-lo de verdade é PR nosso e uma submissão à mão. A ADR-024 fica pela metade, e a escola descobre a diferença quando a mensagem sai com o texto antigo.
2. **O texto de template vira só-leitura no playbook**: honesto e barato — mas tira da escola justamente o que ela mais muda (a campanha), e deixa o conteúdo dividido entre o código e o playbook.
3. **O template nasce do playbook, e o produto o submete**: o texto do playbook é a **fonte**; o produto cria/atualiza o template e lê o status. Custa a porta do canal, o mapeamento dos marcadores para variáveis, a validação dos limites da Meta e a submissão como ato.

## Decisão

**O template nasce do playbook, e o produto o submete.** O texto é o do playbook — **uma cópia só**.

Regras:

1. **Uma cópia só.** O texto da mensagem de `utility` e `marketing` **é** o template: não há redação versionada no código, e não há segunda.
2. **O nome do texto é o nome do template.** A chave do playbook (`lembrete_d_0`) é o `name` do template — a mesma igualdade que a leitura já usava.
3. **O marcador vira variável.** Cada `[MARCADOR]` do texto sai como variável (`[NOME]` → `{{nome}}`), e a diretiva `[botão: Ver no mapa]` vira botão de URL. A tradução é do produto, e é a mesma nos dois provedores.
4. **O produto submete, e lê o status.** Criar ou atualizar é chamada do produto ao provedor; a **aprovação é da Meta**, assíncrona, e o produto **não presume** — pergunta ao catálogo (`metaStatus`, `source`).
5. **O regime depende do número, não do provedor.** Em número **Meta** há aprovação (`PENDING` → `APPROVED`); em número **não oficial** (QR) o template é **local e imediatamente utilizável**, sem etapa de aprovação.
6. **Os limites da Meta são validação do servidor**: o corpo, o formato do nome, os botões e o valor de exemplo de cada variável. Violação é recusa **com o campo**, como o resto do playbook.
7. **A submissão é ato auditado**, e a tela diz em que pé está: não submetido, aguardando a Meta, aprovado ou recusado.

## Consequências

- **A regra dos templates da ADR-001 é revista**: deixa de ser "versionado no código" e passa a ser o que esta ADR diz. A ADR-001 recebe a **nota**.
- **A ADR-024 passa a valer inteira**: editar no playbook muda o que sai, **inclusive fora da janela**, assim que a Meta aprovar.
- **A porta do canal ganha um método** (`CriarTemplate`/`AtualizarTemplate`): o agregador mapeia para a API dele, a Meta para o Graph — a **portabilidade da ADR-017 se mantém**, e a migração de provedor não muda o desenho.
- **Um template recusado vira estado visível**, e não silêncio: a mensagem não sai, e a tela diz por quê.
- **Custo assumido**: o mapeamento dos marcadores para variáveis, a validação dos limites da Meta, a submissão na trilha e o estado por mensagem na tela.
- **Gatilho de revisão**: se a Meta passar a exigir revisão humana antes de o template de `utility` sair, ou se um agregador deixar de expor a criação, a submissão volta a ser passo de fora.
