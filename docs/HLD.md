# HLD — Horalis (estado atual, HEAD)

Este documento descreve a arquitetura da Horalis **como ela está hoje**, conferida no código no HEAD do repositório. Não descreve a arquitetura original de 2019 (`docs/ARQUITETURA.md`), que está em boa parte defasada — as diferenças relevantes estão nas ADRs linkadas ao longo deste documento.

## Objetivo técnico

Suportar o agendamento de consultas para clínicas de pequeno e médio porte (hoje ~900 clínicas ativas), com:

- um painel web para a recepção e os profissionais administrarem agenda, pacientes e lembretes;
- uma API REST para o app mobile do paciente consultar horários, agendar e cancelar atendimentos;
- envio automático de lembretes de consulta por WhatsApp (principal) e SMS (fallback);
- isolamento de dados entre clínicas e proteção de dados sensíveis de saúde, dentro dos requisitos da LGPD.

## Arquitetura geral

O Horalis é um **monólito Laravel 10 / PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade-sem-frontend-separado.md)), com:

- painel administrativo renderizado no servidor via **Blade** (sem build de front-end/SPA);
- API REST versionada por URL (`/api/v1`), dentro do mesmo código-base, autenticada via **Laravel Sanctum** ([ADR-006](adrs/ADR-006-api-rest-versionada-com-laravel-sanctum.md));
- persistência em **PostgreSQL** (schema único, multi-tenant por coluna `tenant_id`, [ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md));
- fila assíncrona em **Redis**, com um worker dedicado processando a fila `notificacoes` ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md));
- armazenamento de anexos em **S3** e sessões em **Redis**, compartilhados entre instâncias ([ADR-008](adrs/ADR-008-anexos-no-s3-e-sessoes-no-redis.md));
- infraestrutura gerenciada na **AWS** (RDS, ElastiCache), atrás de balanceador de carga ([ADR-007](adrs/ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md)).

```
paciente (app)          navegador (recepção/profissional)
      |                            |
      v                            v
            Load Balancer
                  |
   +--------------+--------------+
   |      Aplicação Laravel      |   (N instâncias, nginx + PHP-FPM)
   |  Painel (Blade) + /api/v1   |
   +---+------------+------------+
       |            |           |
       v            v           v
   PostgreSQL     Redis       S3 (anexos)
   (RDS)       (ElastiCache: (bucket privado,
                fila+sessão)  URL pré-assinada)
       ^
       |
   Worker (container dedicado) --- fila `notificacoes`
       |
       +--> WhatsApp Cloud API (Meta) [principal]
       +--> SMS (Twilio) [fallback]

Scheduler (container dedicado) --- cron interno do Laravel
       --> a cada 10 min: lembretes:enfileirar

Sentry <-- erros da aplicação e do worker
```

## Componentes

| Componente | Responsabilidade | Local no código |
|---|---|---|
| Painel (Blade) | Telas de agenda, pacientes, profissionais, lista de espera, anexos | `app/Http/Controllers/*Controller.php`, `resources/views` |
| API `/api/v1` | Login do paciente, horários livres, agendamentos, cancelamento | `app/Http/Controllers/Api/V1/*`, `routes/api.php` |
| Autenticação do painel | Login por e-mail/senha, sessão padrão do Laravel | `app/Http/Controllers/Auth/LoginController.php` |
| Autenticação da API | Token por dispositivo via Sanctum | `app/Http/Controllers/Api/V1/AuthController.php`, `config/sanctum.php` |
| Multi-tenancy | Identifica o tenant da requisição (sessão ou token) e aplica escopo global nos models | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php` |
| Agenda / Disponibilidade | Calcula horários livres do profissional, considerando bloqueios e agendamentos existentes | `app/Agenda/Disponibilidade.php` |
| Lembretes (enfileiramento) | Seleciona agendamentos elegíveis e despacha jobs | `app/Console/Commands/EnfileirarLembretes.php` |
| Lembretes (envio) | Job assíncrono que envia a mensagem pelo canal disponível | `app/Jobs/EnviarLembreteAgendamento.php` |
| Canais de lembrete | Abstração de canal de entrega (WhatsApp, SMS, e-mail, log) com fallback | `app/Lembretes/CanalLembrete.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/Canais/*` |
| Anexos | Upload/download de anexos de agendamento via S3, com URL temporária | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php` |
| Criptografia de dados sensíveis | CPF e notas clínicas criptografados; hash de CPF para busca | `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php` |
| Lista de espera | Fila de pacientes avisados quando um horário é liberado | `app/Http/Controllers/ListaEsperaController.php`, `app/Listeners/AvisarListaEspera.php` |
| Relatório de faltas | Relatório de faltas por profissional via linha de comando | `app/Console/Commands/RelatorioFaltas.php` |
| Eventos de domínio | Notifica mudança de status de agendamento para listeners (log, lista de espera) | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php` |

## Fluxo de requisição

### Painel (recepção marca um agendamento)

1. Navegador faz login (`POST /login`), sessão padrão do Laravel é criada e armazenada no Redis.
2. Requisições autenticadas passam pelo middleware `tenant` (`IdentificarTenant`), que resolve o tenant do usuário logado e o disponibiliza via `TenantContext` para o restante da requisição.
3. `AgendamentoController::store` cria o agendamento, aplicando o escopo global de tenant (`BelongsToTenant`/`TenantScope`) em todas as consultas Eloquent envolvidas.
4. Mudança de status dispara `AgendamentoStatusAlterado`, processado por listeners síncronos (log e aviso à lista de espera).

### App do paciente (consulta e agendamento via API)

1. App autentica em `POST /api/v1/auth/token`, recebendo um token Sanctum.
2. Requisições a `/api/v1/horarios` e `/api/v1/agendamentos` passam pelos middlewares `auth:sanctum` e `tenant`, que resolvem o tenant a partir do dono do token.
3. `HorarioController` consulta `app/Agenda/Disponibilidade.php` para calcular horários livres, considerando bloqueios e agendamentos existentes do profissional.

### Lembrete de consulta

1. `schedule:work` (container `scheduler`) dispara `lembretes:enfileirar` a cada 10 minutos.
2. O comando seleciona agendamentos ativos nas próximas 24h sem lembrete enviado e despacha um job `EnviarLembreteAgendamento` por agendamento, na fila `notificacoes`.
3. O worker (container dedicado) processa o job; `FabricaDeCanais` monta a cadeia `CanalComFallback` (WhatsApp → SMS), conforme `aceita_whatsapp` do paciente e configuração em `config/lembretes.php`.
4. Falhas de envio são registradas em log e, se todos os canais falharem, uma `FalhaNoEnvioDoLembrete` é lançada (job falho vai para `failed_jobs`, sujeito a retry conforme `tries`/`backoff` do job).

## Modelo de dados

Banco único no PostgreSQL. Multi-tenancy por coluna `tenant_id` (desde [ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)), com escopo global aplicado via trait `BelongsToTenant`.

Entidades principais (`database/migrations/`):

- **tenants** — clínicas (`nome`, `slug`, `timezone`).
- **users** — login da equipe da clínica (painel).
- **pacientes** — autenticação do app (Sanctum), com `cpf` (`encrypted`) e `cpf_hash` (HMAC, para busca), `aceita_whatsapp` ([ADR-009](adrs/ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md), [ADR-011](adrs/ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)).
- **profissionais**, **servicos** — cadastro de oferta da clínica.
- **disponibilidades**, **bloqueios** — regras de horário por profissional/clínica.
- **agendamentos** — paciente, profissional, serviço, `inicio`/`fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `link_teleconsulta`, `convenio`, `notas_clinicas` (`encrypted`), `lembrete_enviado_em`.
- **anexos** — arquivos vinculados a um agendamento, path apontando para o S3.
- **lista_espera** — pacientes avisados quando um horário se libera.
- **personal_access_tokens** — tokens Sanctum do app do paciente.
- **failed_jobs** — jobs de fila que falharam após as tentativas configuradas.

## Interfaces públicas

- **Painel web** (`routes/web.php`): `/login`, `/agenda`, `/agendamentos/*`, `/anexos/{id}`, `/pacientes/*`, `/profissionais`, `/lista-espera` — sessão autenticada, HTML/Blade.
- **API REST `/api/v1`** (`routes/api.php`), consumida pelo app do paciente:
  - `POST /api/v1/auth/token` — autenticação, emite token Sanctum ([ADR-006](adrs/ADR-006-api-rest-versionada-com-laravel-sanctum.md)).
  - `GET /api/v1/horarios` — horários livres do profissional.
  - `GET /api/v1/agendamentos` — agendamentos do paciente autenticado.
  - `POST /api/v1/agendamentos` — criação de agendamento.
  - `DELETE /api/v1/agendamentos/{id}` — cancelamento.
- **`GET /health`** — health check consumido pelo balanceador de carga ([ADR-007](adrs/ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md)).
- **Integrações de saída**: WhatsApp Cloud API (Meta) e SMS (Twilio), ambas via HTTP, chamadas pelo worker ([ADR-005](adrs/ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md), [ADR-011](adrs/ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)).

## Escalabilidade

- A aplicação roda em múltiplas instâncias atrás de um balanceador de carga, possível porque estado de sessão e anexos foram externalizados para Redis e S3 ([ADR-007](adrs/ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md), [ADR-008](adrs/ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).
- O envio de lembretes é assíncrono via fila dedicada (`notificacoes`), processado por um worker separado da aplicação web, evitando que o volume de lembretes afete o tempo de resposta do painel/API ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).
- A unificação em schema único com `tenant_id` ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)) eliminou a migration por schema como gargalo de deploy, que antes crescia linearmente com o número de clínicas.
- Busca de pacientes permanece resolvida diretamente no PostgreSQL; um piloto com motor de busca dedicado (Laravel Scout + Meilisearch) foi avaliado e revertido por não compensar o custo operacional no volume então existente (ver candidato descartado nº 6 em [docs/adrs/README.md](adrs/README.md)).

## Segurança

- Isolamento entre clínicas garantido por escopo global de Eloquent (`tenant_id`) aplicado por middleware/trait, e não mais por barreira física de schema ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)) — qualquer consulta que use `DB::table` ou `withoutGlobalScopes` precisa de revisão manual, risco mitigado por testes de isolamento, não por barreira estrutural do banco.
- Dados sensíveis (CPF e notas clínicas) são criptografados em nível de campo (cast `encrypted`), com hash (HMAC-SHA256) do CPF para permitir busca sem expor o valor original ([ADR-009](adrs/ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).
- Autenticação do app do paciente via Sanctum (token opaco, revogável apagando o registro em `personal_access_tokens`); autenticação do painel via sessão padrão do Laravel ([ADR-006](adrs/ADR-006-api-rest-versionada-com-laravel-sanctum.md)).
- Anexos nunca são públicos: ficam em bucket S3 com bloqueio de acesso público e criptografia, servidos por URL pré-assinada de curta duração ([ADR-008](adrs/ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).
- Criptografia em repouso do banco (RDS) ativa como camada adicional, mas não substitui a criptografia de campo — ambas coexistem por recomendação da DPO ([ADR-009](adrs/ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md)).

## Observabilidade

- Erros da aplicação e do worker são reportados ao **Sentry** (`config/sentry.php`, dependência `sentry/sentry-laravel`).
- Logs padrão do Laravel (`config/logging.php`), canal configurável via `LOG_CHANNEL`.
- Health check HTTP (`GET /health`) consumido pelo balanceador de carga para decidir se uma instância está saudável.
- Não há, no HEAD, métricas de negócio instrumentadas (ex.: taxa de entrega de lembretes por canal) fora do que é reportado manualmente (como no piloto do WhatsApp, [ADR-011](adrs/ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)) — ver riscos.

## Riscos

- **Isolamento por escopo de aplicação, não por estrutura de banco.** Desde a unificação de schema ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)), uma consulta que contorne o escopo global (`DB::table`, SQL cru, `withoutGlobalScopes`) pode expor dados de uma clínica para outra. A mitigação registrada nas fontes é revisão de código e testes de isolamento — não há proteção estrutural equivalente à antiga separação por schema.
- **Dependência de dois provedores externos para lembretes** (WhatsApp Cloud API da Meta e Twilio para SMS), sem canal de fallback além desses dois desde a remoção do canal de e-mail dos lembretes (commit `5b4aca3`, 2023-12-05, fora do escopo de uma ADR própria mas relevante como risco atual). Uma indisponibilidade simultânea dos dois provedores interrompe o lembrete automático de consulta.
- **Falta de observabilidade de negócio sobre entrega de lembretes.** O ganho de 18% → 11% de faltas citado na introdução do WhatsApp ([ADR-011](adrs/ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)) foi medido manualmente num piloto; não há evidência, no código do HEAD, de métricas automatizadas e contínuas de taxa de entrega/falha por canal.
- **Ausência de um procedimento formal de pausa de worker durante deploys com migration**, ação que o postmortem de 2022-04-12 recomendou implementar (`docs/postmortems/2022-04-12-deploy-travado.md`) — não há evidência no código ou nos rastros de que esse mecanismo tenha sido automatizado além da disciplina operacional.
- **Busca de pacientes sem melhoria registrada após o experimento com Meilisearch.** O problema original de busca tolerante a erro de digitação para clínicas grandes permanece sem solução confirmada nas fontes após a reversão do piloto (ver candidato descartado nº 6 em [docs/adrs/README.md](adrs/README.md)).
