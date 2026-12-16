# ADRs do Horalis — índice e linha do tempo

Este índice é a porta de entrada das decisões arquiteturais reconstruídas a partir do código, do histórico do git (abril de 2019 a novembro de 2025) e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Cada ADR cita as evidências em que se apoia. Aqui ficam a linha do tempo, o grafo de relações e os candidatos avaliados que não viraram ADR.

## Linha do tempo

| # | Título | Status | Data | Link |
|---|--------|--------|------|------|
| 001 | Monólito em PHP/Laravel com Blade, sem front-end separado | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-com-blade-sem-frontend-separado.md) |
| 002 | Isolamento multi-tenant por schema dedicado por clínica | Superseded | 2019-04-02 | [ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md) |
| 003 | Lembretes síncronos por e-mail, via cron | Superseded | 2019-06-04 | [ADR-003](ADR-003-lembretes-sincronos-por-email-via-cron.md) |
| 004 | Fila com Redis e worker dedicado para lembretes | Accepted | 2020-02-12 | [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) |
| 005 | Abstração de canal de lembrete (`CanalLembrete`), com SMS via Twilio | Accepted | 2020-03-10 | [ADR-005](ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md) |
| 006 | API REST versionada por URL (`/api/v1`), com Laravel Sanctum | Accepted | 2021-02-17 | [ADR-006](ADR-006-api-rest-versionada-com-laravel-sanctum.md) |
| 007 | Migração da infraestrutura da VPS para a AWS | Accepted | 2021-06-07 | [ADR-007](ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md) |
| 008 | Anexos no S3 (URL pré-assinada) e sessões no Redis | Accepted | 2021-08-10 | [ADR-008](ADR-008-anexos-no-s3-e-sessoes-no-redis.md) |
| 009 | Criptografia de campo para CPF e notas clínicas, com hash para busca | Accepted | 2022-05-04 | [ADR-009](ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md) |
| 010 | Schema único com `tenant_id`, no lugar de schema por clínica | Accepted | 2022-05-20 | [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md) |
| 011 | WhatsApp via Cloud API como canal principal de lembretes | Accepted | 2023-09-12 | [ADR-011](ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md) |

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs, com o mesmo termo usado lá.

```mermaid
graph LR
    ADR001["ADR-001 Monólito Laravel/Blade"]
    ADR002["ADR-002 Schema por clínica"]
    ADR003["ADR-003 Lembrete síncrono via cron"]
    ADR004["ADR-004 Fila Redis + worker"]
    ADR005["ADR-005 Canal de lembrete + SMS"]
    ADR006["ADR-006 API REST + Sanctum"]
    ADR007["ADR-007 VPS para AWS"]
    ADR008["ADR-008 Anexos no S3 + sessão no Redis"]
    ADR009["ADR-009 Criptografia de CPF e notas"]
    ADR010["ADR-010 tenant_id em schema único"]
    ADR011["ADR-011 WhatsApp + fallback SMS"]

    ADR010 -- supersedes --> ADR002
    ADR004 -- supersedes --> ADR003
    ADR011 -- amends --> ADR005
    ADR010 -- depends on --> ADR009
    ADR008 -- depends on --> ADR007
    ADR001 -- relates to --> ADR006
```

| Relação nos metadados | ADRs |
|---|---|
| supersedes / superseded by | ADR-010 → ADR-002; ADR-004 → ADR-003 |
| amends / amended by | ADR-011 → ADR-005 |
| depends on | ADR-010 → ADR-009; ADR-008 → ADR-007 |
| relates to | ADR-001 ↔ ADR-006 |

## Candidatos avaliados que não viraram ADR

Pela regra dos 3 Es, uma decisão só vira ADR se for **estrutural** (muda a forma do sistema), **evidente** (há prova de que foi tomada) e **estável** (se fixou e continua valendo ou foi formalmente substituída). Os itens abaixo foram avaliados e ficaram de fora.

1. **Upgrades de versão do Laravel e do PHP** (5.8 → 6 → 8 → 9 → 10; PHP 7.4 → 8.0 → 8.1 → 8.2). Evidência: commits `5f57d55` (2019-12-10), `2069974` (2021-01-12), `9cae2ef` (2022-09-13) e `40d1dc9` (2023-07-11); `contexto/slack/arquitetura.md`, 2023-07-05. **Por que ficou de fora**: não é estrutural. São atualizações de dependência sem alternativa avaliada nem mudança de arquitetura; Rafael Lima registrou que a API "não mudou nada pra fora, só dependência".

2. **Troca do php-cs-fixer pelo Pint**. Evidência: commit `d179407` (2023-01-10); `contexto/slack/geral.md`, 2023-01-10. **Por que ficou de fora**: não é estrutural. É uma ferramenta de formatação de código, sem efeito na forma do sistema.

3. **Correção dos lembretes saindo 3 horas adiantados (UTC vs. horário de Brasília)**. Evidência: commit `81c9949` (2022-11-08); `contexto/slack/geral.md`, 2022-11-08. **Por que ficou de fora**: não é estrutural. É a correção de um defeito introduzido na reescrita do comando durante a unificação de 2022, sem escolha entre opções.

4. **Ajuste de timeout, tentativas e backoff do job de lembrete**. Evidência: commit `83763e2` (2024-03-12); `contexto/slack/arquitetura.md`, 2024-03-12. **Por que ficou de fora**: não é estrutural. É calibragem de parâmetros de um mecanismo já decidido na [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), motivada por uma instabilidade pontual do provedor de SMS.

5. **Extração do serviço de disponibilidade da agenda**. Evidência: commits `e3b2252` (2025-01-21), `a09664a` (2025-01-23) e `8cd4f7d` (2025-02-18). **Por que ficou de fora**: não é estrutural. É um refactor interno que move a regra de horários livres para `app/Agenda/Disponibilidade.php` e passa a usá-la no painel e na API, sem mudar container, contrato externo ou tecnologia, e sem alternativa registrada.

6. **Busca de pacientes com Laravel Scout + Meilisearch (piloto revertido)**. Evidência: commits `a08461f`, `0494bd3` e `8629f57` (2023-05-16 a 2023-05-18) e os reverts `a9de541`, `307e564` e `c99efbb` (2023-06-06); `contexto/slack/geral.md`, 2023-05-09 a 2023-06-07. **Por que ficou de fora**: não é estável. A equipe tratou a mudança como teste com prazo ("é teste. duas semanas e a gente decide", Rafael Lima, 2023-05-09) e a reverteu por completo; nada do Meilisearch ficou no sistema.

7. **Remoção da classe do canal de e-mail dos lembretes**. Evidência: commit `5b4aca3` (2023-12-05), que apaga `app/Lembretes/Canais/EmailCanal.php`. **Por que ficou de fora**: não é estrutural por si só. Desde o commit `16d93d2` (2023-09-12, [ADR-011](ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)), a lista de canais é `['whatsapp', 'sms']` e a `FabricaDeCanais` não constrói mais um canal de e-mail; a remoção de 2023-12-05 apagou código que já não era usado. Não há rastro explicando a limpeza.

8. **Separar a agenda num microsserviço em 2020**. Evidência: `docs/ARQUITETURA.md`, seção "Próximos passos", escrita no commit `fd9a487` (2019-06-14). **Por que ficou de fora**: não é evidente. É um plano escrito em 2019 que nunca aparece em commit nem em outro rastro; a agenda continua dentro do monólito no HEAD (`app/Agenda/Disponibilidade.php`).
