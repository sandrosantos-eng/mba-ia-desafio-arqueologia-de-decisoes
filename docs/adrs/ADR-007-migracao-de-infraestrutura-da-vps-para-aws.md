---
status: Accepted
data: 2021-06-07
relacoes: []
---

# ADR-007: Migração da infraestrutura de uma VPS única para AWS (RDS, ElastiCache, balanceador)

## Status

Accepted

## Contexto

A infraestrutura original do Horalis, descrita em `docs/ARQUITETURA.md` (2019), rodava tudo em uma única VPS: nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor. Em 2021-06-07, Thiago Fonseca entrou na equipe para cuidar de infraestrutura, e Rafael Lima anunciou no canal `#arquitetura` que a migração da VPS para a AWS havia terminado na sexta-feira anterior: RDS (PostgreSQL gerenciado), ElastiCache (Redis gerenciado), aplicação e worker rodando na AWS, com desligamento da VPS previsto para o fim do mês.

As fontes não registram a reunião ou discussão que precedeu essa migração — ela aparece já concluída no Slack, um exemplo do próprio material de `contexto/` descrever decisões "que aparecem só depois de tomadas, sem a discussão que levou até elas" (ver `contexto/LEIA-ME.md`).

## Opções consideradas

### Needs Input

As fontes não registram alternativas de provedor ou de modelo de infraestrutura avaliadas antes dessa migração (por exemplo, permanecer na VPS com escala vertical, ou outro provedor cloud). A decisão aparece anunciada como fato consumado no Slack, sem ata ou discussão prévia disponível no material exportado.

## Decisão

Migrar a infraestrutura de produção de uma VPS única para a AWS: banco de dados em RDS, cache/fila em ElastiCache (Redis), aplicação atrás de um balanceador de carga, e um worker em container dedicado para a fila (consistente com o desenho de fila introduzido em [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).

Decisões técnicas correlatas registradas nos commits do período: a aplicação passou a confiar no cabeçalho de proxy do balanceador (`TrustProxies`), o scheduler (cron) passou a rodar em container próprio, e foi adicionada uma rota de health check para o balanceador monitorar as instâncias.

## Consequências

### Positivas

- Infraestrutura gerenciada (RDS, ElastiCache) reduz a operação manual de banco e cache antes mantida manualmente na VPS (ex.: limpeza de disco, mencionada no Slack em 2020-05-06).
- Abriu caminho para múltiplas instâncias da aplicação atrás de um balanceador, usada já em agosto de 2021 (ver [ADR-008](ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).
- Em 2023-10-17, Helena Duarte e Thiago Fonseca confirmaram que o custo de infraestrutura havia caído desde então, atribuído à posterior unificação de banco ([ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)), e não a esta migração em si — essa migração por si só não é registrada como tendo objetivo de redução de custo.
- Pré-condição para a adoção do S3 e do ElastiCache como mecanismos de armazenamento compartilhado entre instâncias ([ADR-008](ADR-008-anexos-no-s3-e-sessoes-no-redis.md)).

### Negativas

- Rodar múltiplas instâncias sem ajustar os mecanismos de estado local (sessão em arquivo, anexos em disco) expôs um problema de inconsistência entre instâncias logo na primeira tentativa de subir uma segunda instância, em agosto de 2021 — ver [ADR-008](ADR-008-anexos-no-s3-e-sessoes-no-redis.md) para a correção.

## Evidências

- Commit: `69b2887` — "chore: configuração para rodar atrás do load balancer" (2021-05-11).
- Commit: `d93c79b` — "feat(infra): scheduler em contêiner próprio" (2021-06-15).
- Commit: `3f8c39d` — "feat: rota de health check" (2021-06-22).
- Arquivo: `app/Http/Middleware/TrustProxies.php`.
- Arquivo: `routes/web.php` (rota de health check) e `tests/Feature/HealthTest.php`.
- Rastro: `contexto/slack/arquitetura.md`, mensagem de Rafael Lima em 2021-06-07.
