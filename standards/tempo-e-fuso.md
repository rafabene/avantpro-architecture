# Padrão de tempo e fuso

## Princípio

- **Armazenar em UTC** (coluna `timestamptz`, `time.Time` em UTC).
- **Decidir e exibir no fuso da escola** (`SCHOOL_TIMEZONE`, IANA). Nunca no fuso do
  servidor, do container ou da máquina de quem desenvolve.

Servidor em UTC é o padrão; qualquer `time.Now()` sem conversão explícita é bug.

## Tipos e formato

| Camada | Regra |
| --- | --- |
| Banco | `timestamptz`, nunca `timestamp` sem fuso |
| Go | `time.Time` em UTC; conversão para o fuso da escola só na borda |
| API | RFC 3339 com offset explícito (`2026-12-15T18:00:00-03:00`) |
| UI | horário local da escola, com o fuso visível quando houver dúvida |
| Log | RFC 3339 em UTC |
| ICS | `TZID=America/Sao_Paulo`, com `VTIMEZONE` |

## Duração não é horário

Duas coisas diferentes que se confundem:

| Tipo | Exemplo | Como calcular |
| --- | --- | --- |
| **Duração** | janela de 24h, 20h após mensagem, 48h após falta, sessão de 30 min | instante + duração absoluta; independe de calendário |
| **Horário de calendário** | véspera às 18h, dia da aula às 8h, mês do aniversário | data local no fuso da escola, convertida para UTC ao gravar |

Erro clássico: calcular "véspera" como `−24h`. Véspera é **dia anterior às 18h locais**, o
que pode ser 45h ou 21h antes, dependendo do horário da aula.

## Fórmulas deste produto

| Regra | Cálculo |
| --- | --- |
| Lembrete D-1 | `data_da_aula − 1 dia`, às 18:00 no fuso da escola |
| Lembrete D-0 | `início_da_aula − 2h`, com piso às 08:00 locais |
| Janela de 24h | `agora < última_mensagem_recebida + 24h` |
| Retomada de abandono | `última_mensagem + 22h` (duração) |
| Follow-up 20h | `última_mensagem_do_lead + 20h` (duração) |
| Follow-up 7d | `max(t0 + 7 dias, última_interação + 3 dias)` |
| Reoferta após falta | `falta + 48h` (duração) |
| Aniversário | dia do nascimento, no mês corrente, às 10:00 locais; 29/02 vira 28/02 |
| SLA e expediente | faixas locais de atendimento; fora delas o relógio pausa |
| Senha temporária | 24h absolutas a partir da emissão |

## Dia, semana e mês

- **Turma** guarda `weekday` (seg…sáb) + `start_time` local, sem data absoluta: a data é
  derivada do calendário.
- Fronteira de dia, semana e mês é sempre no fuso da escola.
- "Hoje" na agenda é o dia local, não o UTC — às 22h de Brasília já é "amanhã" em UTC.

## Horário de atendimento

- Faixas em hora local, com dias da semana.
- `esta_aberto(agora)` converte para o fuso e compara; alimenta aviso de fora do horário,
  pausa do SLA e adiamento do alerta (ADR-005).
- Fora do expediente, "próxima abertura" é a próxima faixa válida — pode ser o mesmo dia.

## Casos de fronteira que precisam de teste

1. mensagem às 23:59 e o cálculo de "véspera";
2. aula às 8h30 com piso de D-0;
3. virada de mês no aniversário;
4. 29 de fevereiro em ano não bissexto;
5. janela de 24h aberta por 1 minuto;
6. reancoragem do 7º dia quando a última interação foi no 6º;
7. retomada às 22h atravessando a meia-noite local.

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
