# ADRs do Horalis — índice e linha do tempo

Este índice é a porta de entrada das decisões arquiteturais reconstruídas a partir do código, do histórico de git (abril/2019 a novembro/2025) e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Cada ADR cita as evidências em que se apoia; aqui ficam a visão de conjunto, a linha do tempo, o grafo de relações e os candidatos que foram avaliados e descartados.

## Linha do tempo

| # | Título | Status | Data | Link |
|---|--------|--------|------|------|
| 001 | Monólito em PHP/Laravel com Blade, sem front-end separado | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-com-blade-sem-frontend-separado.md) |
| 002 | Isolamento multi-tenant por schema dedicado por clínica | Superseded (por ADR-010) | 2019-04-02 | [ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md) |
| 003 | Lembretes síncronos por e-mail, via cron | Superseded (por ADR-004) | 2019-06-04 | [ADR-003](ADR-003-lembretes-sincronos-por-email-via-cron.md) |
| 004 | Fila com Redis e worker dedicado para lembretes | Accepted | 2020-02-12 | [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) |
| 005 | Abstração de canal de lembrete (`CanalLembrete`), com SMS via Twilio | Accepted (amended por ADR-011) | 2020-03-10 | [ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md) |
| 006 | API REST versionada por URL (`/api/v1`), com Laravel Sanctum | Accepted | 2021-02-17 | [ADR-006](ADR-006-api-rest-versionada-com-laravel-sanctum.md) |
| 007 | Migração de infraestrutura da VPS para AWS | Accepted | 2021-06-07 | [ADR-007](ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md) |
| 008 | Anexos no S3 (URL pré-assinada) e sessões no Redis | Accepted | 2021-08-10 | [ADR-008](ADR-008-anexos-no-s3-e-sessoes-no-redis.md) |
| 009 | Criptografia de campo para CPF e notas clínicas, com hash para busca | Accepted | 2022-05-04 | [ADR-009](ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md) |
| 010 | Schema único com `tenant_id`, no lugar de schema por clínica | Accepted | 2022-05-20 | [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md) |
| 011 | WhatsApp via Cloud API como canal principal de lembretes | Accepted | 2023-09-12 | [ADR-011](ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md) |

## Grafo de relações

```mermaid
graph LR
    ADR002[ADR-002: Schema por clínica] -- superseded by --> ADR010[ADR-010: tenant_id em schema único]
    ADR003[ADR-003: Lembrete síncrono via cron] -- superseded by --> ADR004[ADR-004: Fila Redis + worker]
    ADR005[ADR-005: Canal de lembrete + SMS Twilio] -- amended by --> ADR011[ADR-011: WhatsApp principal + fallback SMS]
    ADR009[ADR-009: Criptografia de CPF e notas clínicas] -- is a dependency of --> ADR010
    ADR007[ADR-007: Migração VPS para AWS] -- is a dependency of --> ADR008[ADR-008: Anexos no S3 + sessão no Redis]
    ADR001[ADR-001: Monólito Laravel/Blade] -. relates to .-> ADR006[ADR-006: API REST + Sanctum]
    ADR004 -. relates to .-> ADR005
```

## Candidatos avaliados que não geraram ADR

Pela regra dos 3 Es (a decisão precisa ser **estrutural**, **evidente** e **estável**), os itens abaixo foram deliberadamente deixados de fora do conjunto de ADRs:

1. **Upgrades sucessivos de versão do Laravel/PHP** (Laravel 5.8 → 6 → 8 → 9 → 10; PHP 7.4 → 8.0 → 8.1 → 8.2). Evidência: commits `5f57d55` (2019-12-10), `2069974` (2021-01-12), `9cae2ef` (2022-09-13), `40d1dc9` (2023-07-11). **Motivo do descarte**: são atualizações de dependência rotineiras, sem alternativas avaliadas nem mudança de arquitetura — o próprio Slack registra, em 2023-07-05, que a API "não mudou nada pra fora, só dependência". Não há decisão estrutural aqui, apenas manutenção.

2. **Troca do php-cs-fixer pelo Pint**. Evidência: commit `d179407` (2023-01-10) e rastro `contexto/slack/geral.md`, thread de 2023-01-10. **Motivo do descarte**: é uma escolha de ferramenta de formatação de código, sem efeito na arquitetura do sistema — não é estrutural.

3. **Correção do bug de fuso horário nos lembretes (UTC vs. horário de Brasília)**. Evidência: commit `81c9949` (2022-11-08) e rastro `contexto/slack/geral.md`, thread de 2022-11-08. **Motivo do descarte**: é a correção de um defeito introduzido na reescrita de 2022 (unificação de tenant), não uma decisão arquitetural com alternativas avaliadas — é evidente no histórico, mas não é estrutural nem o resultado de uma escolha entre opções.

4. **Ajuste de timeout, tries e backoff do job de lembrete**. Evidência: commit `83763e2` (2024-03-12) e rastro `contexto/slack/arquitetura.md`, thread de 2024-03-12. **Motivo do descarte**: é um ajuste de parâmetros operacionais de um mecanismo já decidido em [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), motivado por uma instabilidade pontual do provedor de SMS — não introduz nem substitui uma estrutura do sistema, é sintonia fina sobre uma decisão existente.

5. **Extração do serviço de disponibilidade da agenda**. Evidência: commit `e3b2252` (2025-01-21) e commit `8cd4f7d` (2025-02-18). **Motivo do descarte**: é um refactor interno de organização de código (mover lógica de dentro do controller/model para uma classe de serviço dedicada), sem registro de alternativas avaliadas nem mudança perceptível de comportamento, contrato ou componente do sistema do ponto de vista externo — não é estável o suficiente como "decisão" distinta de uma melhoria contínua de código, nem estrutural no nível de arquitetura tratado pelas demais ADRs.

6. **Busca de pacientes com Laravel Scout + Meilisearch (piloto revertido)**. Evidência: commits `a08461f`, `0494bd3`, `8629f57` (implementação, 2023-05-16/18) e `a9de541`, `307e564`, `c99efbb` (reverts, 2023-06-06); rastro `contexto/slack/geral.md`, thread de 2023-05-09 a 2023-06-07. **Motivo do descarte**: a própria equipe tratou a adoção como um **experimento com prazo e critério de decisão definidos de antemão** ("é teste. duas semanas e a gente decide" — Rafael Lima, 2023-05-09), não como uma decisão arquitetural que passou a vigorar. O resultado foi reverter integralmente a mudança (três commits de revert na mesma data da decisão), sem nenhum traço do Meilisearch permanecer no sistema — falha o critério de **estabilidade**: não há uma escolha que tenha se fixado como parte da arquitetura, apenas um piloto que concluiu que a mudança não compensava e voltou ao estado anterior.
