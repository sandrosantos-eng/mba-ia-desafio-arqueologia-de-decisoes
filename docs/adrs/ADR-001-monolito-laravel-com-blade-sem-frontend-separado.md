---
status: Accepted
data: 2019-04-02
relacoes:
  - relates to: [ADR-006](ADR-006-api-rest-versionada-com-laravel-sanctum.md)
---

# ADR-001: Monólito em PHP/Laravel com Blade, sem front-end separado

## Status

Accepted

## Contexto

O Horalis nasceu como MVP com prazo de três meses para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), com a primeira mensalidade das parceiras começando a contar em julho de 2019 — prazo descrito como inegociável. O time disponível para construir o sistema era de duas pessoas: Rafael Lima (CTO) e Juliana Prado (desenvolvedora).

O escopo do MVP era: agenda por profissional com bloqueio de horários, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembrete por e-mail e relatório simples de atendimentos. Eram telas de formulário e listagem, sem necessidade de interface rica ou interativa.

## Opções consideradas

### Opção A — Monólito PHP/Laravel com views Blade (escolhida)

Uma única aplicação Laravel, com as telas renderizadas no servidor via Blade, sem front-end separado nem build de JavaScript.

### Opção B — Back-end em Node.js com SPA em React

Separar a API (Node) do front-end (React/SPA).

**Descartada**: nenhum integrante do time tinha experiência real com essa combinação, e o prazo de três meses não comportava a curva de aprendizado de uma stack nova.

## Decisão

Construir o Horalis como um monólito em PHP com Laravel, com as telas do painel renderizadas no servidor em Blade, sem front-end separado.

Motivos registrados na ata do kickoff:

- o time (Rafael e Juliana) já dominava PHP/Laravel e tinha entregado projetos nesse formato;
- o prazo de três meses não permitia aprender uma stack nova nem manter dois projetos (API + front) em paralelo;
- as telas do MVP eram formulários e listagens, sem necessidade de interatividade rica no cliente.

Rafael registrou que a decisão poderia ser revista no futuro se houvesse necessidade de um app ou de um front mais rico — o que efetivamente ocorreu com o app do paciente (ver [ADR-006](ADR-006-api-rest-versionada-com-laravel-sanctum.md)), mas sem substituir o painel Blade, que permanece como está até o HEAD.

## Consequências

### Positivas

- Entrega do MVP dentro do prazo de três meses, com uma única base de código e um único time full-stack.
- Simplicidade operacional: um só processo de build/deploy, sem necessidade de coordenar versões entre API e front.

### Negativas

- Acoplamento entre lógica de apresentação (Blade) e lógica de aplicação dentro do mesmo monólito, sem camada de API nativa — o que exigiu uma decisão posterior e específica para expor dados ao app do paciente ([ADR-006](ADR-006-api-rest-versionada-com-laravel-sanctum.md)).
- Qualquer evolução para uma interface mais dinâmica no painel da recepção exigiria reconstruir a camada de apresentação, já que não há separação entre back-end e front-end.

## Needs Input

Nenhum ponto relevante sem resposta nas fontes para esta decisão: a ata do kickoff técnico documenta motivo, alternativa e quem decidiu.

## Evidências

- Commit: `c5c258b` — "projeto inicial (laravel 5.8)" (2019-04-01).
- Commit: `92b00f0` — "remove frontend do skeleton, vamos de blade puro" (2019-04-01).
- Arquivo: `composer.json` (dependência `laravel/framework`, sem dependências de SPA/build de front).
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção "2. Stack e forma de construir o sistema".
