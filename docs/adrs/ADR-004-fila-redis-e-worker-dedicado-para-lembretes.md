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

### Opção A — Só `withoutOverlapping` no schedule

Impedir que a próxima execução do schedule comece antes da anterior terminar, sem mudar o envio.

**Descartada como solução isolada**: Juliana Prado apontou que resolveria a duplicação, mas não o tempo, porque a execução seguinte seria pulada e os lembretes atrasariam. Rafael Lima decidiu tirar o envio de dentro do comando e manter o `withoutOverlapping` junto com a fila ("o withoutOverlapping entra junto"). Ele continua no `app/Console/Kernel.php` no HEAD.

### Opção B — Fila com driver `database`

Usar o driver de fila do Laravel baseado em tabela (`jobs`).

**Descartada**: geraria polling e lock constantes na tabela `jobs` do PostgreSQL, que já ficava apertado na VPS à tarde; além disso, havia dúvida sobre em qual schema essa tabela ficaria, dado o isolamento por schema vigente ([ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md)).

### Opção C — Fila com Amazon SQS

**Descartada**: a empresa não tinha conta na AWS na época, e Rafael Lima decidiu não abrir conta só para ter fila — avaliação ficaria para quando (e se) houvesse migração para a AWS.

### Opção D — Fila com Redis e worker dedicado (escolhida)

Subir um container de Redis na VPS e um worker dedicado em container separado.

## Decisão

Adotar Redis como driver de fila, com um worker dedicado rodando em container próprio (com supervisor reiniciando o processo se cair), mantendo o `withoutOverlapping` no agendamento do comando. O comando `lembretes:enviar` foi substituído por `lembretes:enfileirar`, que apenas seleciona os agendamentos elegíveis e despacha um job (`EnviarLembreteAgendamento`) por lembrete na fila `notificacoes` (fila dedicada, separada da fila `default`). Foi adicionada uma trava (lock no cache por agendamento) para evitar despacho duplicado do mesmo lembrete.

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em cerca de 3 segundos (Juliana Prado, 2020-02-17), contra 14 minutos do comando anterior, e não houve mais reclamação de lembrete duplicado (Marcos Teixeira, 2020-02-18).
- O envio saiu do comando agendado e passou a acontecer no worker, um job por lembrete, sem depender da latência do provedor dentro do comando.

### Negativas

- Passaram a existir mais peças para operar: Redis, worker e supervisor. Em 2024-03-12, uma instabilidade do provedor de SMS expôs um desalinhamento entre o timeout do job e o do worker, com jobs presos e lembretes repetidos, corrigido por ajuste de parâmetros (`contexto/slack/arquitetura.md`).
- Jobs podem falhar e precisam de retry e registro de falhas, o que exigiu a tabela `failed_jobs` (commit `6252025`).

## Evidências

- Commit: `e4cf1d5` — "redis e worker no docker-compose" (2020-02-12).
- Commit: `2fb26b9` — "job de envio do lembrete" (2020-02-13), cria `app/Jobs/EnviarLembreteAgendamento.php`.
- Commit: `d79772d` — "lembretes:enviar vira lembretes:enfileirar" (2020-02-17).
- Commit: `6252025` — "tabela de failed jobs" (2020-02-19).
- Commit: `8142e75` — "evita lembrete duplicado na fila" (2020-02-27).
- Arquivo: `app/Jobs/EnviarLembreteAgendamento.php`.
- Arquivo: `config/queue.php`.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2020-02-11 a 2020-02-18.
