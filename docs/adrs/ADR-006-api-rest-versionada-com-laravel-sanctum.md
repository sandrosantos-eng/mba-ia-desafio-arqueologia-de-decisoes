---
status: Accepted
data: 2021-02-17
relacoes:
  - relates to: [ADR-001](ADR-001-monolito-laravel-com-blade-sem-frontend-separado.md)
---

# ADR-006: API REST versionada por URL (`/api/v1`), autenticação com Laravel Sanctum

## Status

Accepted

## Contexto

Em 2021-02-17, Rafael Lima e Beatriz Nogueira (recém-chegada à equipe) fecharam o escopo da primeira versão do app do paciente (ver horários livres, marcar, ver agendamentos, cancelar). Até então, todo o sistema era servido via Blade ([ADR-001](ADR-001-monolito-laravel-com-blade-sem-frontend-separado.md)); o app precisava de uma API. Um ponto central da discussão foi que apps mobile distribuídos em loja não podem ser forçados a atualizar, então pacientes poderiam continuar usando uma versão antiga do app por meses — a API não poderia simplesmente quebrar contrato.

## Opções consideradas

### Estilo da API: REST (escolhido) vs. GraphQL — Needs Input

O `docs/ARQUITETURA.md`, na seção "Próximos passos" (última atualização em julho de 2019), previa "App do paciente em React Native, consumindo uma API GraphQL". Na discussão de 2021-02-17, Beatriz Nogueira propõe REST com versão na URL e ninguém menciona GraphQL. As fontes não dizem se GraphQL foi reconsiderado e descartado em 2021, nem por quê. Falta saber se a troca de GraphQL para REST foi uma decisão deliberada, com motivo, ou se o plano de 2019 simplesmente foi esquecido quando o app foi de fato construído.

### Versionamento: na URL (escolhido) vs. no header

Beatriz propôs versionar por URL (`/api/v1/...`); Marcos questionou se versão no header não seria "mais correto". Beatriz argumentou que a URL é mais fácil de enxergar em log e de rotear, e no app é só a base da URL. Rafael decidiu por URL, por simplicidade.

### Autenticação: JWT (`tymon/jwt-auth`) vs. Laravel Sanctum (escolhido)

Beatriz propôs JWT por experiência prévia em outro emprego. Juliana levantou o problema de revogação: um JWT stateless é difícil de invalidar quando um paciente perde o celular ou é bloqueado pela clínica. Rafael apontou que resolver isso com blacklist ou token de vida curta + refresh seria reinventar sessão por cima do JWT, e que o Sanctum já resolve com token opaco guardado no banco (revogar = apagar a linha), sendo além disso solução oficial do Laravel, reduzindo uma dependência de terceiro.

## Decisão

Expor o app do paciente através de uma API REST dentro do mesmo monólito (`routes/api.php`), versionada na URL (`/api/v1`), com autenticação via Laravel Sanctum (um token por dispositivo). A API mora no mesmo monólito que o painel Blade — não houve separação de serviço.

Em 2021-02-18, foi decidido que o token (`personal_access_tokens`) ficaria no schema da clínica então vigente ([ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md)): o app enviaria o slug da clínica no login e no header `X-Clinica`, e o middleware ajustaria o `search_path` antes do Sanctum atuar. Depois da unificação de schema ([ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)), o commit `9356b12` (2022-07-12) removeu o middleware que lia o header: no HEAD, o slug da clínica só vai no login (`POST /api/v1/auth/token`) e, nas demais rotas, a clínica é identificada pelo paciente dono do token.

## Consequências

### Positivas

- Contrato estável: em 2023-08-01, Beatriz confirmou que o app 3.0 continuava usando `/api/v1` sem necessidade de `/api/v2`, validando a divisão por versão na URL como suficiente até aquele momento.
- Revogação simples de acesso (apagar o token do banco), sem necessidade de infraestrutura adicional de blacklist.
- Reuso de uma dependência já oficial do ecossistema Laravel, evitando dependência de terceiro (`tymon/jwt-auth`).

### Negativas

- A identificação da clínica a partir do login/header, combinada com o esquema de schema-por-clínica vigente na época, exigiu lógica extra no fluxo de autenticação (ajuste do `search_path` antes do Sanctum atuar); essa complexidade foi reduzida depois da unificação de schemas em [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md).
- A API segue acoplada ao mesmo monólito/deploy do painel, sem isolamento de escala ou de disponibilidade entre os dois.

## Evidências

- Commit: `4381c6b` — "feat(api): instala sanctum" (2021-03-02).
- Commit: `e75f608` — "feat(api): login do paciente por token" (2021-03-04).
- Commit: `c1f87bc` — "feat(api): horários livres do profissional" (2021-03-09).
- Commit: `5d1b376` — "feat(api): agendamentos do paciente" (2021-03-11).
- Arquivo: `routes/api.php`.
- Arquivo: `config/sanctum.php`.
- Arquivo: `app/Http/Controllers/Api/V1/AuthController.php`.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2021-02-17 a 2021-03-24.
- Rastro: `docs/ARQUITETURA.md`, seção "Próximos passos" (plano de 2019 com API GraphQL, não seguido).
