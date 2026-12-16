---
status: Accepted
data: 2020-03-10
relacoes:
  - amended by: [ADR-011](ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)
---

# ADR-005: Abstração de canal de lembrete (`CanalLembrete`), com SMS via Twilio

## Status

Accepted — amended by [ADR-011](ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)

## Contexto

Em 2020-03-10, Helena Duarte relatou no `#arquitetura` que as 6 clínicas com quem tinha conversado naquela semana diziam a mesma coisa: paciente não lê e-mail. A Odonto Vila Mariana mediu faltas de 22% em fevereiro. As clínicas pediam SMS e muitas pediam WhatsApp.

## Opções consideradas

### Opção A — Continuar só no e-mail, mudando texto e horário

Proposta por Marcos Teixeira: mandar 24 horas antes e de novo 2 horas antes.

**Descartada**: Helena respondeu que o paciente não abre o e-mail, "não é questão de horário", e Rafael Lima concordou que ficar só no e-mail não resolvia as faltas.

### Opção B — WhatsApp já

**Descartada naquele momento**: Juliana Prado disse que o WhatsApp oficial era "bem burocrático" e que SMS dava para fazer rápido. Helena pediu para deixar o sistema preparado para um WhatsApp futuro.

### Opção C — SMS por provedor externo (Twilio), atrás de uma interface de canal (escolhida)

Rafael Lima: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro". As fontes não registram comparação com outros provedores de SMS; o motivo da escolha do Twilio é só o citado por Rafael.

## Decisão

Introduzir uma interface `CanalLembrete` (com método `enviar($paciente, $mensagem)`), desacoplando o job de envio do meio de entrega. O e-mail existente torna-se uma implementação dessa interface, e SMS via Twilio (provedor externo, escolhido por ter API simples e número brasileiro) é adicionado como segunda implementação. A escolha do canal, nesta decisão, é única e global — configurada no `.env`, igual para todas as clínicas — deixando espaço explícito para que canais futuros (como WhatsApp) sejam adicionados como novas implementações sem alterar o job.

## Consequências

### Positivas

- O job de envio de lembrete (`EnviarLembreteAgendamento`) deixou de depender de um mecanismo de entrega específico.
- A extensibilidade projetada se confirmou na prática: a adição do WhatsApp em 2023 ([ADR-011](ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)) exigiu apenas uma nova implementação da interface, "quase não mexendo no job" (relato de Marcos Teixeira no Slack).

### Negativas

- A escolha de canal única e global (via `.env`), sem seleção por clínica ou por paciente, foi uma simplificação deliberada que permaneceu até a introdução do campo `aceita_whatsapp` por paciente em 2023 (ver [ADR-011](ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)) — até então, não havia granularidade de canal por paciente.
- Dependência de um provedor externo (Twilio) com custo por mensagem, posteriormente apontado como fator de custo relevante frente ao WhatsApp.

## Evidências

- Commit: `850b301` — "interface de canal pros lembretes" (2020-03-10), cria `app/Lembretes/CanalLembrete.php`.
- Commit: `8aad430` — "canal de sms (twilio)" (2020-03-12), cria `app/Lembretes/Canais/SmsTwilio.php`.
- Commit: `ecca671` — "config dos lembretes no env" (2020-03-16).
- Arquivo: `app/Lembretes/CanalLembrete.php`.
- Arquivo: `app/Lembretes/Canais/SmsTwilio.php`.
- Arquivo: `config/lembretes.php`.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2020-03-10 a 2020-03-16.
