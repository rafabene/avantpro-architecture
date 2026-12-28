# Padrão de tempo e fuso

## Princípio

- **Armazenar em UTC** (coluna `timestamptz`, `time.Time` em UTC).
- **Decidir e exibir no fuso do negócio** — uma variável IANA, nunca no fuso do servidor, do
  container ou da máquina de quem desenvolve.

Servidor em UTC é o padrão; qualquer `time.Now()` sem conversão explícita é bug.

## Tipos e formato

| Camada | Regra |
| --- | --- |
| Banco | `timestamptz`, nunca `timestamp` sem fuso |
| Go | `time.Time` em UTC; conversão para o fuso do negócio só na borda |
| API | RFC 3339 com offset explícito (`2026-12-15T18:00:00-03:00`) |
| UI | horário local do negócio, com o fuso visível quando houver dúvida |
| Log | RFC 3339 em UTC |
| ICS | `TZID=America/Sao_Paulo`, com `VTIMEZONE` |

## Duração não é horário

Duas coisas diferentes que se confundem:

| Tipo | Exemplo | Como calcular |
| --- | --- | --- |
| **Duração** | janela de 24h, 20h após um evento, 48h, sessão de 30 min | instante + duração absoluta; independe de calendário |
| **Horário de calendário** | véspera às 18h, dia do evento às 8h, mês do aniversário | data local no fuso do negócio, convertida para UTC ao gravar |

Erro clássico: calcular "véspera" como `−24h`. Véspera é **dia anterior às 18h locais**, o
que pode ser 45h ou 21h antes, dependendo do horário do evento.

## Fórmulas de tempo do produto

As fórmulas concretas — lembrete de véspera, retomada, follow-up, reoferta e aniversário —
são **regra de negócio** e vivem em
[`products/prospecta/negocio/regras.md`](../products/prospecta/negocio/regras.md). Este padrão
define **como** elas são calculadas; a lista é do produto.

O **relógio de SLA** é a exceção: o prazo é política da escola, dado editável na tela, não
uma constante de regra
([ADR-023](../products/prospecta/adr/023-sla-como-dado-do-playbook.md)); este padrão
continua definindo como ele é calculado.

## Dia, semana e mês

- Evento **recorrente** guarda dia da semana + horário local, sem data absoluta: a data é
  derivada do calendário.
- Fronteira de dia, semana e mês é sempre no fuso do negócio.
- "Hoje" é o dia local, não o UTC — às 22h locais já é "amanhã" em UTC.

## Horário de atendimento

- Faixas em hora local, com dias da semana.
- `esta_aberto(agora)` converte para o fuso e compara; alimenta aviso de fora do horário,
  pausa de relógio e adiamento de alerta.
- Fora do expediente, "próxima abertura" é a próxima faixa válida — pode ser o mesmo dia.

## Casos de fronteira que precisam de teste

1. evento às 23:59 e o cálculo de "véspera";
2. horário com piso no início do dia (D-0);
3. virada de mês no aniversário;
4. 29 de fevereiro em ano não bissexto;
5. janela de 24h aberta por 1 minuto;
6. reancoragem de "N dias" quando a última interação foi um dia antes;
7. horário fixo às 22h que atravessa a meia-noite local.

## Testes

- **Clock injetado**: nenhum teste depende de `time.Now()` real.
- Fuso fixo no teste (`America/Sao_Paulo`), nunca o da máquina.
- Asserção sobre instante UTC **e** sobre a representação local.

## Armadilhas

| Armadilha | Consequência |
| --- | --- |
| `time.Local` | comportamento muda conforme a máquina |
| `time.Parse` sem localização | assume UTC e "perde" 3 horas |
| Comparar string de data | ignora fuso e ordena errado |
| Arredondar para o dia | quebra D-0 e janela de 24h |
| Assumir que o Brasil não terá horário de verão | regra pode voltar; use IANA, não offset fixo |
