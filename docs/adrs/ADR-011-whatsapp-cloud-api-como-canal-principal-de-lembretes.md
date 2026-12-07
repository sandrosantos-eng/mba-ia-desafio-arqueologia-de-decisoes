---
status: Accepted
data: 2023-09-12
relacoes:
  - amends: [ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md)
---

# ADR-011: WhatsApp via Cloud API como canal principal de lembretes, com fallback para SMS

## Status

Accepted — amends [ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md)

## Contexto

Desde 2020 ([ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md)), o Horalis enviava lembretes por SMS via Twilio, com a possibilidade de WhatsApp já prevista como evolução futura. Em 2023-09-12, Rafael Lima anunciou os resultados de um piloto de dois meses (julho e agosto, 40 clínicas): faltas cairam de 18% para 11% com o uso do WhatsApp como canal principal.

## Opções consideradas

### Opção A — Manter apenas SMS

Questionada por Thiago Fonseca (então já na empresa, mas sem contexto histórico completo): "por que não ficamos só no SMS, já que funcionava?"

**Descartada**: Rafael respondeu que o SMS é o resultado do piloto com WhatsApp já ativo (18% de faltas) frente a 11% com WhatsApp — além de o SMS ser mais caro por mensagem e ter taxa de leitura menor que o WhatsApp.

### Opção B — Integrar via um BSP (Business Solution Provider) terceirizado

Avaliada por Juliana Prado e pela equipe: dois BSPs foram avaliados.

**Descartada**: os BSPs cobravam por mensagem em cima do que a própria Meta já cobra, e introduziriam mais um intermediário armazenando dados de pacientes.

### Opção C — Integração direta com a Cloud API da Meta (escolhida)

Template de mensagem aprovado no gerenciador da Meta, com uma chamada HTTP por lembrete, sem intermediário.

## Decisão

Adotar o WhatsApp, via Cloud API da Meta, como canal principal de lembretes, com fallback automático para SMS (Twilio) quando o paciente não tiver optado por WhatsApp (campo `aceita_whatsapp`, controlado no cadastro do paciente pelo painel) ou quando o envio por WhatsApp falhar. Implementado como uma nova implementação de `CanalLembrete` ([ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md)), combinada em uma cadeia de fallback (`CanalComFallback`) que tenta WhatsApp e, se indisponível ou recusado, cai para SMS.

## Consequências

### Positivas

- Redução mensurada de faltas de 18% para 11% no piloto de 40 clínicas (jul-ago/2023).
- A interface `CanalLembrete`, desenhada em 2020 justamente para permitir novos canais, absorveu o WhatsApp como nova implementação "quase sem mexer no job" (relato de Marcos Teixeira) — validação prática do desenho da ADR-005.
- Evita dependência de um BSP intermediário adicional guardando dados de pacientes, alinhado à postura de minimizar exposição de dados sensíveis também presente em [ADR-009](ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md).

### Negativas

- Introduz dependência de um novo canal mantido por um único integrador (Meta), com templates de mensagem sujeitos a aprovação externa no gerenciador da Meta.
- O fallback para SMS mantém a dependência do Twilio (e o custo por mensagem associado) para a fração de pacientes sem WhatsApp habilitado ou quando o envio falha.
- O campo `aceita_whatsapp` é um controle apenas no cadastro feito pelo painel da recepção; a ata/slack registra que o app do paciente só receberia essa opção "na próxima versão", deixando uma lacuna temporária de autoatendimento para o próprio paciente controlar sua preferência.

## Evidências

- Commit: `174d1ba` — "feat: canal de whatsapp pela cloud api" (2023-09-05).
- Commit: `e1dc55f` — "feat: opt-in de whatsapp no cadastro do paciente" (2023-09-06).
- Commit: `16d93d2` — "feat: whatsapp como canal principal com fallback para sms" (2023-09-12).
- Commit: `0e38e8f` — "test: fallback dos canais de lembrete" (2023-09-19).
- Arquivo: `app/Lembretes/Canais/WhatsAppCloud.php`.
- Arquivo: `app/Lembretes/CanalComFallback.php`.
- Arquivo: `app/Lembretes/FabricaDeCanais.php`.
- Rastro: `contexto/slack/geral.md`, thread de 2023-09-12 a 2023-09-13.
