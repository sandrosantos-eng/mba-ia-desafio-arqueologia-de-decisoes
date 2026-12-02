---
status: Accepted
data: 2020-03-10
relacoes:
  - amended by: [ADR-012](ADR-012-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)
---

# ADR-005: Abstração de canal de lembrete (`CanalLembrete`), com SMS via Twilio

## Status

Accepted — amended by [ADR-012](ADR-012-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)

## Contexto

Em 2020-03-10, Helena Duarte relatou que, após conversar com 6 clínicas, a reclamação comum era que pacientes não liam o e-mail de lembrete; a Odonto Vila Mariana media 22% de faltas em fevereiro. Clínicas pediam SMS e, com reservas sobre a burocracia da API oficial, também WhatsApp no futuro. A equipe avaliou manter apenas e-mail com ajustes de texto/horário, mas concluiu que o problema era o canal, não o conteúdo.

## Opções consideradas

### Opção A — Manter apenas e-mail, ajustando horário/texto do lembrete

**Descartada**: Helena e Rafael concordaram que o problema não era o momento do envio, e sim que o paciente simplesmente não abria o e-mail.

### Opção B — Integrar WhatsApp oficial imediatamente

**Descartada por ora**: a API oficial de WhatsApp era considerada "bem burocrática" na época; o SMS foi visto como solução mais rápida de entregar, com o WhatsApp deixado como evolução prevista.

### Opção C — SMS via Twilio, por trás de uma interface de canal plugável (escolhida)

## Decisão

Introduzir uma interface `CanalLembrete` (com método `enviar($paciente, $mensagem)`), desacoplando o job de envio do meio de entrega. O e-mail existente torna-se uma implementação dessa interface, e SMS via Twilio (provedor externo, escolhido por ter API simples e número brasileiro) é adicionado como segunda implementação. A escolha do canal, nesta decisão, é única e global — configurada no `.env`, igual para todas as clínicas — deixando espaço explícito para que canais futuros (como WhatsApp) sejam adicionados como novas implementações sem alterar o job.

## Consequências

### Positivas

- O job de envio de lembrete (`EnviarLembreteAgendamento`) deixou de depender de um mecanismo de entrega específico.
- A extensibilidade projetada se confirmou na prática: a adição do WhatsApp em 2023 ([ADR-012](ADR-012-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)) exigiu apenas uma nova implementação da interface, "quase não mexendo no job" (relato de Marcos Teixeira no Slack).

### Negativas

- A escolha de canal única e global (via `.env`), sem seleção por clínica ou por paciente, foi uma simplificação deliberada que permaneceu até a introdução do campo `aceita_whatsapp` por paciente em 2023 (ver [ADR-012](ADR-012-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)) — até então, não havia granularidade de canal por paciente.
- Dependência de um provedor externo (Twilio) com custo por mensagem, posteriormente apontado como fator de custo relevante frente ao WhatsApp.

## Evidências

- Commit: `850b301` — "interface de canal pros lembretes" (2020-03-10), cria `app/Lembretes/CanalLembrete.php`.
- Commit: `8aad430` — "canal de sms (twilio)" (2020-03-12), cria `app/Lembretes/Canais/SmsTwilio.php`.
- Commit: `ecca671` — "config dos lembretes no env" (2020-03-16).
- Arquivo: `app/Lembretes/CanalLembrete.php`.
- Arquivo: `app/Lembretes/Canais/SmsTwilio.php`.
- Arquivo: `config/lembretes.php`.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2020-03-10 a 2020-03-16.
