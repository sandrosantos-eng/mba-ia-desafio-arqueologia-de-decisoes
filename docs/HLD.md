# HLD — Horalis (estado atual, HEAD)

Este documento descreve a Horalis **como ela está no HEAD do repositório**, conferida no código, no `docker-compose.yml` e nas configurações. Não descreve a arquitetura de 2019 do `docs/ARQUITETURA.md`, que está defasada em vários pontos (schema por clínica, lembrete síncrono por e-mail, disco local, sessão em arquivo, VPS única). As mudanças estão nas ADRs linkadas ao longo do texto.

## Objetivo técnico

Atender clínicas de pequeno e médio porte (900 clínicas ativas em fevereiro de 2025, segundo o `#geral`) com:

- um painel web para a recepção e os profissionais gerenciarem agenda, pacientes, anexos e lista de espera;
- uma API REST para o app mobile do paciente consultar horários livres, marcar, listar e cancelar consultas;
- lembretes automáticos de consulta por WhatsApp, com SMS como fallback;
- isolamento entre clínicas e proteção de dados de saúde exigida pela LGPD.

## Arquitetura geral

A Horalis é um **monólito Laravel 10 em PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade-sem-frontend-separado.md)). O mesmo código-base roda em três papéis: a aplicação web (PHP-FPM atrás do nginx), o worker de filas e o scheduler.

- Painel renderizado no servidor em **Blade**, sem SPA nem build de JavaScript ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade-sem-frontend-separado.md)).
- API REST versionada na URL (`/api/v1`), no mesmo monólito, autenticada com **Laravel Sanctum** ([ADR-006](adrs/ADR-006-api-rest-versionada-com-laravel-sanctum.md)).
- **PostgreSQL** com schema único e isolamento por coluna `tenant_id` ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)).
- **Redis** para a fila de jobs, os locks de cache e as sessões ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), [ADR-008](adrs/ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).
- **S3** para os anexos, com download por URL pré-assinada ([ADR-008](adrs/ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).
- Em produção, **AWS**: RDS, ElastiCache e instâncias da aplicação atrás de um balanceador de carga ([ADR-007](adrs/ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md)).

Containers definidos no `docker-compose.yml`:

| Container | Imagem / comando | Papel |
|---|---|---|
| `nginx` | `nginx:1.27.5-alpine` | Servidor web; serve `public/` e repassa PHP para `app:9000` por FastCGI |
| `app` | `horalis-app`, construída de `docker/Dockerfile` sobre `php:8.2.34-fpm-bookworm` | Painel Blade e API `/api/v1` |
| `worker` | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Processa os jobs de lembrete |
| `scheduler` | mesma imagem, `php artisan schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | `postgres:16.15-alpine` | Banco de dados (RDS em produção) |
| `redis` | `redis:7.2.16-alpine` | Fila, cache e sessão (ElastiCache em produção) |
| `s3` | `adobe/s3mock:4.7.0` | S3 local, bucket `horalis-anexos` (S3 da AWS em produção) |

```
Paciente -> App mobile --HTTPS/JSON--+
                                     v
Recepção -> Navegador --HTTPS--> [balanceador em produção] -> nginx --FastCGI--> app (PHP-FPM)
                                                                                  |  |  |
                                                     PostgreSQL <-----------------+  |  +----> S3 (anexos)
                                                         ^                           v
                                                         |                     Redis (fila, cache, sessão)
                                                         |                       ^            ^
                                                         +------- worker --------+            |
                                                         |          |                         |
                                                         |          +--> WhatsApp Cloud API   |
                                                         |          +--> Twilio (SMS)         |
                                                         +------- scheduler ------------------+

app, worker e scheduler --> Sentry
```

## Componentes

| Componente | Responsabilidade | Local no código |
|---|---|---|
| Controllers do painel | Agenda, agendamentos, pacientes, profissionais, anexos, lista de espera | `app/Http/Controllers/*Controller.php`, `resources/views` |
| Controllers da API v1 | Login do paciente, horários livres, agendamentos e cancelamento | `app/Http/Controllers/Api/V1/*`, `routes/api.php` |
| Login do painel | E-mail e senha da equipe, sessão do Laravel guardada no Redis | `app/Http/Controllers/Auth/LoginController.php`, `config/session.php` |
| Login da API | Token Sanctum por dispositivo, emitido com e-mail, senha e slug da clínica | `app/Http/Controllers/Api/V1/AuthController.php`, `config/sanctum.php` |
| Multi-tenancy | Middleware `tenant` define a clínica a partir do usuário ou paciente autenticado; trait aplica escopo global e preenche `tenant_id` | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` |
| Disponibilidade | Calcula horários livres a partir de disponibilidades, bloqueios e agendamentos; usada pelo painel e pela API | `app/Agenda/Disponibilidade.php` |
| Enfileiramento de lembretes | Para cada clínica, no fuso dela, seleciona agendamentos agendados ou confirmados nas próximas 24 horas sem lembrete e despacha um job por agendamento, com lock no cache | `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php` |
| Job de lembrete | Monta a mensagem e envia pelo canal; grava `lembrete_enviado_em` | `app/Jobs/EnviarLembreteAgendamento.php` |
| Canais de lembrete | Interface `CanalLembrete`, implementações WhatsApp e SMS, cadeia com fallback e `LogCanal` para quando o driver é `log` | `app/Lembretes/CanalLembrete.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/LogCanal.php`, `config/lembretes.php` |
| Anexos | Grava no S3 e gera URL temporária para download | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php` |
| Criptografia | Cast `encrypted` em `cpf` e `notas_clinicas`; HMAC do CPF em `cpf_hash` para busca | `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php` |
| Eventos de status | `AgendamentoStatusAlterado` é tratado por dois listeners síncronos: um grava a mudança no log, outro marca como avisadas as entradas da lista de espera quando um agendamento é cancelado | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php` |
| Relatório de faltas | Comando Artisan com faltas por profissional | `app/Console/Commands/RelatorioFaltas.php` |

## Fluxo de requisição

### Painel: recepção marca um agendamento

1. O navegador chega ao nginx, que repassa para o PHP-FPM do container `app`.
2. Login em `POST /login`; a sessão fica no Redis.
3. As rotas autenticadas passam pelos middlewares `auth` e `tenant`. O `IdentificarTenant` busca a clínica do usuário logado e a guarda no `TenantContext`.
4. `AgendamentoController::store` usa `Disponibilidade` para validar o horário e cria o agendamento. O escopo global filtra e preenche `tenant_id` em todas as consultas Eloquent.
5. Mudanças de status disparam `AgendamentoStatusAlterado`, tratado na mesma requisição pelos listeners.

### App do paciente: login e marcação pela API

1. `POST /api/v1/auth/token` com e-mail, senha e slug da clínica devolve um token Sanctum.
2. As demais rotas passam por `auth:sanctum` e `tenant`; a clínica vem do paciente dono do token.
3. `GET /api/v1/horarios` consulta `Disponibilidade`. `POST /api/v1/agendamentos` confere o horário de novo e responde `409` se ele acabou de ser ocupado.

### Lembrete de consulta

1. O container `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`.
2. O comando percorre as clínicas, calcula "agora" no fuso de cada uma e despacha `EnviarLembreteAgendamento` na fila `notificacoes` do Redis para cada agendamento elegível.
3. O `worker` processa o job. A `FabricaDeCanais` monta a cadeia `['whatsapp', 'sms']` de `config/lembretes.php`: o WhatsApp só é tentado se o paciente tiver `aceita_whatsapp`; se não tiver, ou se o envio falhar, vai SMS.
4. Se nenhum canal conseguir enviar, o job lança `FalhaNoEnvioDoLembrete` e é retentado (3 tentativas, backoff de 30, 120 e 300 segundos); esgotadas as tentativas, vai para `failed_jobs`.

## Modelo de dados

Um único banco PostgreSQL, sem schemas por clínica. As tabelas de clínica têm `tenant_id` ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)). Migrations em `database/migrations/`.

- **tenants**: clínicas (`nome`, `slug`, `timezone`).
- **users**: equipe da clínica, com `tenant_id`.
- **pacientes**: com `cpf` criptografado, `cpf_hash` para busca ([ADR-009](adrs/ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md)), `senha` para o app e `aceita_whatsapp` ([ADR-011](adrs/ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)).
- **profissionais**, **servicos**.
- **disponibilidades** e **bloqueios**: faixas de atendimento e ausências.
- **agendamentos**: paciente, profissional, serviço, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `link_teleconsulta`, `convenio`, `notas_clinicas` criptografadas e `lembrete_enviado_em`.
- **anexos**: arquivos de um agendamento, com o caminho no S3.
- **lista_espera**: pacientes esperando vaga, com `avisado_em`.
- **personal_access_tokens**: tokens Sanctum dos pacientes.
- **failed_jobs**: jobs que esgotaram as tentativas.

## Interfaces públicas

- **Painel web** (`routes/web.php`), sessão autenticada, HTML: `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `/agendamentos`, `/agendamentos/{id}/status`, `/agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `/profissionais`, `/lista-espera`.
- **API REST** (`routes/api.php`), JSON, consumida pelo app do paciente ([ADR-006](adrs/ADR-006-api-rest-versionada-com-laravel-sanctum.md)):
  - `POST /api/v1/auth/token`
  - `GET /api/v1/horarios`
  - `GET /api/v1/agendamentos`
  - `POST /api/v1/agendamentos`
  - `DELETE /api/v1/agendamentos/{id}`
- **`GET /health`**: health check usado pelo balanceador ([ADR-007](adrs/ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md)).
- **Integrações de saída**, pelo worker, via HTTPS: WhatsApp Cloud API da Meta e Twilio ([ADR-005](adrs/ADR-005-abstracao-de-canal-de-lembrete-com-sms-via-twilio.md), [ADR-011](adrs/ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)); Sentry, pela aplicação e pelo worker.

## Escalabilidade

- A aplicação web roda em várias instâncias atrás do balanceador porque sessão e anexos não ficam mais no disco da instância ([ADR-007](adrs/ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md), [ADR-008](adrs/ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).
- O envio de lembretes acontece no worker, fora da requisição web e fora do comando agendado ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).
- Migrations rodam uma vez só, qualquer que seja o número de clínicas ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)).
- A busca de pacientes é feita no PostgreSQL. Um piloto com Meilisearch foi revertido em 2023 (candidato descartado nº 6 em [docs/adrs/README.md](adrs/README.md)).

## Segurança

- Isolamento entre clínicas pelo escopo global de `tenant_id` e pelo middleware `tenant` ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)), coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- `cpf` e `notas_clinicas` criptografados pela aplicação, e busca por CPF pelo HMAC em `cpf_hash` ([ADR-009](adrs/ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md)). A criptografia de disco do RDS continua ativa, como camada separada.
- Painel com sessão do Laravel; app com token Sanctum opaco, revogável apagando a linha em `personal_access_tokens` ([ADR-006](adrs/ADR-006-api-rest-versionada-com-laravel-sanctum.md)).
- Anexos em bucket com bloqueio de acesso público e criptografia, entregues por URL pré-assinada de poucos minutos ([ADR-008](adrs/ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).
- Cancelamento pela API de agendamento de outro paciente responde `404` (commit `c982411`).

## Observabilidade

- Erros da aplicação, do worker e do scheduler vão para o **Sentry** (`config/sentry.php`, `sentry/sentry-laravel` 4).
- Logs do Laravel (`config/logging.php`), incluindo mudanças de status de agendamento, avisos da lista de espera e falhas de envio por canal.
- `GET /health` para o balanceador.
- O comando `lembretes:enfileirar` informa quantos lembretes enfileirou em cada execução.

## Riscos

- **Isolamento depende da aplicação.** Sem schemas separados, uma consulta fora do escopo global (`DB::table`, SQL cru, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação registrada na ata de 2022-05-20 é revisão obrigatória desses usos e testes de isolamento, não uma barreira no banco ([ADR-010](adrs/ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)).
- **Lembrete depende de dois provedores.** A cadeia tem só WhatsApp e SMS (`config/lembretes.php`). Se Meta e Twilio falharem juntos, nenhum lembrete sai; o e-mail não é canal desde 2023-09-12 ([ADR-011](adrs/ADR-011-whatsapp-cloud-api-como-canal-principal-de-lembretes.md)).
- **Driver padrão dos canais é `log`.** Em `config/lembretes.php`, `LEMBRETES_WHATSAPP_DRIVER` e `LEMBRETES_SMS_DRIVER` têm `log` como padrão; um ambiente de produção sem essas variáveis grava os lembretes no log sem enviá-los.
- **Sem métrica de entrega de lembretes.** O 18% → 11% de faltas foi medido no piloto; o código não registra taxa de entrega ou de falha por canal além dos logs.
- **Pausa do worker em deploy com migration.** O postmortem de 2022-04-12 pediu pausar o worker automaticamente nesses deploys; não há evidência no repositório de que isso foi implementado.
- **Busca de pacientes tolerante a erro de digitação continua sem solução.** O problema que motivou o piloto do Meilisearch não tem correção registrada depois da reversão.
- **Documento de arquitetura de 2019 desatualizado.** O `docs/ARQUITETURA.md` ainda descreve schema por clínica, lembrete síncrono por e-mail, disco local e VPS; um agente ou pessoa nova que o leia como vigente vai partir de premissas erradas.
