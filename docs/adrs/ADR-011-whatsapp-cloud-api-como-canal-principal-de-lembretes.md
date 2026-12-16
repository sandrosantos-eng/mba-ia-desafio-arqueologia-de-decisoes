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

Desde 2020 ([ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md)), os lembretes saíam por um canal único para todas as clínicas, configurado no `.env`, e o SMS via Twilio tinha entrado para reduzir faltas. Na mesma discussão de 2020, Helena Duarte já tinha pedido WhatsApp ("um dia vai ter WhatsApp, deixa preparado"). Em 2023-09-12, Rafael Lima anunciou no `#geral` o resultado de um piloto com 40 clínicas em julho e agosto: com o WhatsApp, as faltas caíram de 18% para 11%.

## Opções consideradas

### Opção A — Continuar só com SMS

Thiago Fonseca, que chegou à empresa depois de 2020, perguntou por que não ficar só no SMS, "já que funcionava".

**Descartada**: Rafael respondeu que "o SMS é o 18% do piloto", ou seja, os 18% de faltas eram o patamar com SMS, contra 11% com WhatsApp. Acrescentou que o SMS é caro por mensagem e que o paciente lê muito menos SMS que WhatsApp.

### Opção B — WhatsApp por um BSP (Business Solution Provider)

Juliana Prado contou que a equipe olhou dois BSPs.

**Descartada**: os BSPs cobram por mensagem em cima do que a Meta já cobra, e seriam mais um intermediário guardando dado de paciente.

### Opção C — Integração direta com a Cloud API da Meta (escolhida)

Rafael descreveu como simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

## Decisão

Adotar o WhatsApp, pela Cloud API da Meta, como canal principal dos lembretes em todas as clínicas, com SMS (Twilio) como fallback. O WhatsApp só é usado para pacientes com `aceita_whatsapp` marcado no cadastro. Sem aceite, ou se a mensagem falhar, sai SMS.

O WhatsApp entrou como mais uma implementação de `CanalLembrete` ([ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md)), e a escolha deixou de ser um canal único configurado no `.env`: passou a ser uma cadeia (`CanalComFallback`, montada pela `FabricaDeCanais` a partir de `config('lembretes.canais')`) que tenta o WhatsApp e cai para o SMS. A lista de canais definida no commit `16d93d2` é `['whatsapp', 'sms']`, sem o e-mail, e a fábrica não sabe mais construir um canal de e-mail.

Esta ADR emenda a [ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md): mantém a abstração de canal, mas troca a regra de "um canal para todos, no `.env`" por uma cadeia com fallback que depende do aceite de cada paciente.

## Consequências

### Positivas

- Faltas caíram de 18% para 11% nas 40 clínicas do piloto (Rafael Lima, 2023-09-12).
- Segundo Marcos Teixeira, o WhatsApp entrou "como mais uma implementação do `CanalLembrete`" e "quase não mexemos no job". Juliana Prado resumiu: "a interface de 2020 se pagou".
- Nenhum intermediário (BSP) a mais guardando dado de paciente.

### Negativas

- O lembrete depende de dois provedores externos, Meta e Twilio, e o envio por WhatsApp depende de template aprovado no gerenciador da Meta.
- Pacientes sem aceite de WhatsApp, ou com falha no envio, continuam no SMS, com o custo por mensagem que motivou parte da troca.
- O aceite só podia ser marcado no cadastro do paciente, pelo painel. Beatriz Nogueira registrou que no app ele entraria "na próxima versão".
- A classe do canal de e-mail ficou no código sem uso até ser apagada em 2023-12-05 (commit `5b4aca3`), sem rastro explicando a remoção. Como a classe já estava fora da cadeia desde esta decisão, a remoção foi tratada como limpeza, não como nova ADR (ver a lista de candidatos descartados em [docs/adrs/README.md](README.md)).

## Evidências

- Commit: `174d1ba` — "feat: canal de whatsapp pela cloud api" (2023-09-05).
- Commit: `e1dc55f` — "feat: opt-in de whatsapp no cadastro do paciente" (2023-09-06).
- Commit: `16d93d2` — "feat: whatsapp como canal principal com fallback para sms" (2023-09-12).
- Commit: `0e38e8f` — "test: fallback dos canais de lembrete" (2023-09-19).
- Arquivo: `app/Lembretes/Canais/WhatsAppCloud.php`.
- Arquivo: `app/Lembretes/CanalComFallback.php`.
- Arquivo: `app/Lembretes/FabricaDeCanais.php`.
- Arquivo: `config/lembretes.php`.
- Rastro: `contexto/slack/geral.md`, thread de 2023-09-12 a 2023-09-13.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2020-03-10 (pedido original de WhatsApp).
