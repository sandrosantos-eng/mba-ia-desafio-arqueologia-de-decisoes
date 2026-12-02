---
status: Accepted
data: 2020-02-12
relacoes:
  - supersedes: [ADR-003](ADR-003-lembretes-sincronos-por-email-via-cron.md)
---

# ADR-004: Fila com Redis e worker dedicado para envio de lembretes

## Status

Accepted

## Contexto

Em 2020-02-11, Marcos Teixeira reportou que o comando de lembretes (`lembretes:enviar`, ver [ADR-003](ADR-003-lembretes-sincronos-por-email-via-cron.md)) estava levando 14 minutos para rodar — mais que o intervalo de 10 minutos do cron —, e que o SMTP da VPS ficava lento à tarde. O resultado eram execuções sobrepostas processando os mesmos agendamentos, gerando lembretes duplicados (2 a 3 vezes) e reclamações de clínicas parceiras.

## Opções consideradas

### Opção A — `withoutOverlapping` como paliativo

Impedir que a próxima execução do schedule comece antes da anterior terminar.

**Descartada** (como solução definitiva, usada apenas como mitigação temporária): resolveria a duplicação, mas não o atraso — a execução seguinte simplesmente seria pulada, atrasando lembretes.

### Opção B — Fila com driver `database`

Usar o driver de fila do Laravel baseado em tabela (`jobs`).

**Descartada**: geraria polling e lock constantes na tabela `jobs` do PostgreSQL, que já ficava apertado na VPS à tarde; além disso, havia dúvida sobre em qual schema essa tabela ficaria, dado o isolamento por schema vigente ([ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md)).

### Opção C — Fila com Amazon SQS

**Descartada**: a empresa não tinha conta na AWS na época, e Rafael Lima decidiu não abrir conta só para ter fila — avaliação ficaria para quando (e se) houvesse migração para a AWS.

### Opção D — Fila com Redis e worker dedicado (escolhida)

Subir um container de Redis na VPS e um worker dedicado em container separado.

## Decisão

Adotar Redis como driver de fila, com um worker dedicado rodando em container próprio (com supervisor reiniciando o processo se cair). O comando `lembretes:enviar` foi substituído por `lembretes:enfileirar`, que apenas seleciona os agendamentos elegíveis e despacha um job (`EnviarLembreteAgendamento`) por lembrete na fila `notificacoes` (fila dedicada, separada da fila `default`). Foi adicionada uma trava (lock no cache por agendamento) para evitar despacho duplicado do mesmo lembrete.

## Consequências

### Positivas

- Tempo do `lembretes:enfileirar` caiu para ~3 segundos (de 14 minutos no comando anterior), eliminando a sobreposição e a duplicação.
- Processamento assíncrono e paralelizável pelo worker, independente da latência do SMTP.
- Abriu caminho para o desenho de canais de lembrete plugáveis (ver [ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md)), já que o job passou a ser o ponto único de envio.

### Negativas

- Passou a existir uma peça de infraestrutura adicional a operar (Redis + worker + supervisor), com necessidade de monitoramento própria (retomada depois no ajuste de timeout/retry de 2024-03, fora do escopo desta ADR).
- Jobs na fila podem falhar e precisam de tratamento de retry — tratado por uma tabela `failed_jobs`, criada junto.

## Evidências

- Commit: `e4cf1d5` — "redis e worker no docker-compose" (2020-02-12).
- Commit: `2fb26b9` — "job de envio do lembrete" (2020-02-13), cria `app/Jobs/EnviarLembreteAgendamento.php`.
- Commit: `d79772d` — "lembretes:enviar vira lembretes:enfileirar" (2020-02-17).
- Commit: `6252025` — "tabela de failed jobs" (2020-02-19).
- Commit: `8142e75` — "evita lembrete duplicado na fila" (2020-02-27).
- Arquivo: `app/Jobs/EnviarLembreteAgendamento.php`.
- Arquivo: `config/queue.php`.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2020-02-11 a 2020-02-18.
