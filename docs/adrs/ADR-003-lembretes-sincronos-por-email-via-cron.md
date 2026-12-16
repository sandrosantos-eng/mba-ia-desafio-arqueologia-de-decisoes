---
status: Superseded
data: 2019-06-04
relacoes:
  - superseded by: [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)
---

# ADR-003: Lembretes de consulta síncronos por e-mail, via cron

## Status

Superseded by [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

O escopo do MVP, fechado no kickoff técnico de 2019-04-02, incluía lembrete do atendimento para o paciente por e-mail. A mesma ata registra, nos pontos de stack, "Envio de e-mail: SMTP do provedor da VPS por enquanto" e "Lembretes: comando agendado no cron (detalhes com a Juliana)". No lançamento eram três clínicas parceiras.

## Opções consideradas

### Opção escolhida — comando agendado no cron, com envio síncrono por SMTP

Descrita na seção Decisão.

### Needs Input — alternativas avaliadas

As fontes não registram nenhuma alternativa discutida para o mecanismo de envio (por exemplo, enfileirar os envios desde o início ou usar um provedor de e-mail transacional em vez do SMTP da VPS). Falta saber se alguma outra forma foi considerada e, se foi, por que ficou de fora. O único motivo registrado é o do volume da época (ver Decisão).

## Decisão

Implementar o envio de lembretes como um comando Artisan (`lembretes:enviar`) agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos, com o cron do servidor chamando `schedule:run` a cada minuto. O comando percorre todas as clínicas, busca os agendamentos das próximas 24 horas que ainda não tiveram lembrete, envia o e-mail na hora, de forma síncrona, pelo SMTP configurado no `.env`, e grava `lembrete_enviado_em`.

Motivo registrado: ao anunciar o comando pronto em 2019-06-03, Juliana Prado descreveu o desenho e Rafael Lima respondeu "por enquanto síncrono mesmo, são 3 clínicas" (`contexto/slack/arquitetura.md`). O "por enquanto" indica que o envio síncrono foi aceito pelo volume pequeno do MVP, não como desenho definitivo.

## Consequências

### Positivas

- Nenhuma infraestrutura adicional (fila, worker) para operar com três clínicas.
- Segundo Juliana Prado, com 3 clínicas o comando rodava em cerca de 20 segundos (`contexto/slack/arquitetura.md`, 2020-02-11).

### Negativas (que motivaram a substituição)

- Em 2020-02-11, com mais clínicas, uma execução levou 14 minutos, mais que o intervalo de 10 minutos do cron. A execução seguinte começava antes da anterior terminar, as duas pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes. Juliana atribuiu a lentidão ao envio síncrono, com uma conexão SMTP por e-mail, e ao SMTP da VPS lento à tarde.
- Esse problema levou à decisão registrada em [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), que substitui esta ADR.

## Evidências

- Commit: `2187466` — "lembrete de consulta por email" (2019-06-04).
- Commit: `4115d91` — "nao mandar lembrete pra agendamento cancelado" (2019-07-05).
- Arquivo: `app/Console/Kernel.php`.
- Arquivo: `docs/ARQUITETURA.md`, seção "Lembretes" (descreve o desenho síncrono original, hoje defasado em relação ao HEAD).
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "2. Stack e forma de construir o sistema".
- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2019-06-03 (implementação e motivo) e de 2020-02-11 (problema de duplicação).
