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

O escopo do MVP (ata do kickoff, 2019-04-02) incluía lembrete de atendimento para o paciente por e-mail. Com três clínicas parceiras no lançamento, o volume de lembretes era pequeno.

## Opções consideradas

Não há registro de alternativas discutidas nas fontes para a implementação inicial — a solução simples (comando agendado, envio direto) atendia ao volume do MVP e não havia histórico de problema que justificasse outra abordagem neste momento. Isso é consistente com o estágio do produto (3 clínicas).

## Decisão

Implementar o envio de lembretes como um comando Artisan (`lembretes:enviar`) agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos (cron do servidor chamando `schedule:run` a cada minuto). O comando percorre todas as clínicas, busca agendamentos das próximas 24 horas sem lembrete enviado, e envia o e-mail de forma síncrona pelo SMTP configurado, gravando `lembrete_enviado_em`.

## Consequências

### Positivas

- Simplicidade: nenhuma infraestrutura adicional (fila, worker) era necessária para 3 clínicas.
- Rápido de implementar dentro do prazo do MVP.

### Negativas (que motivaram a substituição)

- O envio síncrono, com uma conexão SMTP por e-mail, não escalou: em 2020-02-11, com o crescimento da base de clínicas, a execução do comando passou a levar 14 minutos — mais que o intervalo de 10 minutos do cron —, causando sobreposição de execuções e lembretes duplicados (até 2–3 vezes) para pacientes.
- Essas consequências levaram à decisão registrada em [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), que substitui esta ADR.

## Needs Input

As fontes não registram se outra abordagem foi considerada já em 2019 (por exemplo, enfileiramento desde o início). O LEIA-ME de `contexto/` indica que decisões tomadas sem registro de discussão prévia são comuns no histórico inicial do projeto; aqui, a ausência de debate é coerente com a simplicidade exigida pelo volume da época, mas não há uma fonte que confirme explicitamente que a fila foi considerada e descartada.

## Evidências

- Commit: `2187466` — "lembrete de consulta por email" (2019-06-04).
- Commit: `4115d91` — "nao mandar lembrete pra agendamento cancelado" (2019-07-05).
- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2019-06-03 (implementação) e 2020-02-11 (problema de duplicação que motivou a mudança).
- Arquivo: `docs/ARQUITETURA.md`, seção "Lembretes" (descreve o desenho síncrono original, hoje defasado em relação ao HEAD).
