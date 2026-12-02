---
status: Superseded
data: 2019-04-02
relacoes:
  - superseded by: [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)
---

# ADR-002: Isolamento multi-tenant por schema dedicado por clínica

## Status

Superseded by [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)

## Contexto

O Horalis guarda dados de saúde de pacientes de várias clínicas, que a LGPD classifica como dados sensíveis. Na ata do kickoff técnico, Helena Duarte (CEO) trouxe a orientação do advogado da empresa (Dr. Otávio): os dados de cada clínica deveriam ficar isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica a outra.

## Opções consideradas

### Opção A — Um schema PostgreSQL por clínica (escolhida)

Cada clínica recebe seu próprio schema (`clinica_<slug>`) com as mesmas tabelas; o schema `public` guarda apenas o que é comum a todas (`tenants`, `users`).

### Opção B — Banco único com coluna `clinica_id`

Uma base única, com uma coluna de identificação da clínica em cada tabela, filtrando por ela nas consultas.

**Descartada**: pelo risco de vazamento de dados entre clínicas — bastaria uma consulta sem o filtro para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não tem como enxergar outra clínica.

## Decisão

Isolar os dados por **um schema por clínica** no PostgreSQL. A aplicação identifica a clínica pelo usuário logado e ajusta o `search_path` da conexão para `clinica_<slug>, public` antes de qualquer consulta.

Implementação:

- middleware `DefinirSchemaTenant` troca o `search_path` conforme a clínica do usuário logado;
- migrations das tabelas de clínica ficam em `database/migrations/tenant` e rodam em todos os schemas via `php artisan tenants:migrate`;
- migrations do schema `public` continuam no fluxo normal (`php artisan migrate`);
- criação de clínica nova via `php artisan tenants:criar`.

## Consequências

### Positivas

- Isolamento forte: um filtro esquecido numa consulta não expõe dados de outra clínica, pois cada clínica literalmente não existe no `search_path` da requisição de outra.
- Atendeu à exigência jurídica levantada no kickoff sem exigir regras de autorização complexas no nível da aplicação.

### Negativas (que motivaram a substituição)

- O comando `tenants:migrate`, que aplica migrations em cada schema sequencialmente, tem tempo total proporcional ao número de clínicas. Com 380 clínicas, uma migration que cria uma coluna e um índice em tabela grande levou cerca de 5h30 para completar (ver postmortem).
- Durante esse período, parte das clínicas ficava com código novo e schema antigo, e parte com os dois atualizados — um estado misto que gerou indisponibilidade de até 5h30 em algumas clínicas no incidente de 12/04/2022.
- Essas consequências levaram à decisão registrada em [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md), que substitui esta ADR.

## Evidências

- Commit: `3b304c1` — "wip tenancy" (2019-05-06).
- Commit: `7a4da6a` — "schema por clinica: migrations da clinica separadas e search_path no middleware" (2019-05-08).
- Commit: `797ec44` — "comando tenants:migrate" (2019-05-10).
- Commit: `47031f4` — "comando pra criar clinica nova (tenants:criar)" (2019-05-17).
- Arquivo histórico (removido em `827b1b7`): `app/Http/Middleware/DefinirSchemaTenant.php`.
- Arquivo histórico: `database/migrations/tenant/2019_05_28_104000_create_bloqueios_table.php`.
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "3. Dados das clínicas e LGPD".
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md`.
