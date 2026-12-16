---
status: Accepted
data: 2021-06-07
relacoes: []
---

# ADR-007: Migração da infraestrutura de uma VPS única para a AWS (RDS, ElastiCache, balanceador)

## Status

Accepted

## Contexto

A infraestrutura original do Horalis, descrita em `docs/ARQUITETURA.md` (2019), rodava tudo numa única VPS: nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, com o deploy feito por `scripts/deploy.sh`. Em 2021-06-07, no dia em que Thiago Fonseca começou na equipe para cuidar de infraestrutura, Rafael Lima registrou no `#arquitetura` que a migração da VPS para a AWS tinha terminado na sexta-feira anterior: RDS, ElastiCache, aplicação e worker rodando na AWS, e a VPS seria desligada no dia 30.

A migração aparece nas fontes já concluída. Não há ata, e-mail ou thread com a discussão que levou a ela, o que o `contexto/LEIA-ME.md` descreve como comum no material ("há decisões que aparecem só depois de tomadas, sem a discussão que levou até elas").

## Opções consideradas

### Opção escolhida — AWS com serviços gerenciados (RDS e ElastiCache) e aplicação atrás de balanceador

Descrita na seção Decisão.

### Needs Input — motivo e alternativas

As fontes não respondem:

- **por que** a empresa saiu da VPS naquele momento. O único sinal anterior é de 2020-02-12, quando Rafael Lima recusou o SQS dizendo "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" ([ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)), o que mostra que a AWS já era cogitada, mas não diz o que motivou a ida;
- **quais alternativas** foram avaliadas, por exemplo continuar na VPS com uma máquina maior ou usar outro provedor de nuvem, e por que foram descartadas;
- **quem decidiu** e quando a decisão foi tomada, já que o primeiro commit ligado à mudança (`69b2887`, configuração para rodar atrás de balanceador) é de 2021-05-11, quase um mês antes do anúncio.

## Decisão

Migrar a produção de uma VPS única para a AWS: PostgreSQL no RDS, Redis no ElastiCache, aplicação atrás de um balanceador de carga e worker de filas rodando na AWS.

Mudanças no repositório ligadas à migração: a aplicação passou a confiar nos cabeçalhos do proxy do balanceador (`TrustProxies`), o script de deploy da VPS foi removido, o scheduler ganhou container próprio e foi criada uma rota de health check.

## Consequências

### Positivas

- A aplicação passou a poder rodar em mais de uma instância atrás do balanceador. Thiago Fonseca subiu a segunda instância em agosto de 2021 (ver [ADR-008](ADR-008-anexos-no-s3-e-sessoes-no-redis.md)), e o postmortem de 2022-04-12 descreve duas instâncias da aplicação atrás de um balanceador.
- A fila continuou em Redis, agora gerenciado no ElastiCache. O SQS, que Rafael tinha condicionado a uma ida para a AWS, não aparece em nenhum commit nem rastro posterior.

### Negativas

- A primeira tentativa de rodar duas instâncias, em 2021-08-09, quebrou anexos e sessões, que ainda dependiam do disco local de cada servidor. A correção está em [ADR-008](ADR-008-anexos-no-s3-e-sessoes-no-redis.md).

## Evidências

- Commit: `69b2887` — "chore: configuração para rodar atrás do load balancer" (2021-05-11).
- Commit: `cad4e26` — "chore: remove script de deploy da vps" (2021-06-08).
- Commit: `d93c79b` — "feat(infra): scheduler em contêiner próprio" (2021-06-15).
- Commit: `3f8c39d` — "feat: rota de health check" (2021-06-22).
- Arquivo: `app/Http/Middleware/TrustProxies.php`.
- Arquivo: `scripts/deploy.sh` (removido em `cad4e26`).
- Arquivo: `routes/web.php` (rota `/health`) e `tests/Feature/HealthTest.php`.
- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2020-02-12 (SQS adiado) e de 2021-06-07 (migração concluída).
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md`, seção "Contexto da infraestrutura".
