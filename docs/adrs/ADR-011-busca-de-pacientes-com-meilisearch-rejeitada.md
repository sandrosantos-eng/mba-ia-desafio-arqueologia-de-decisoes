---
status: Rejected
data: 2023-06-06
relacoes: []
---

# ADR-011: Busca de pacientes com Laravel Scout + Meilisearch (rejeitada após piloto)

## Status

Rejected

## Contexto

Em 2023-05-09, Marcos Teixeira relatou que clínicas grandes reclamavam da busca de pacientes: a recepção digitando nome com erro de grafia ou sem acento não encontrava o paciente. Marcos e Thiago propuseram testar Laravel Scout com Meilisearch como motor de busca tolerante a erros de digitação, por um período de avaliação de duas semanas, decidido explicitamente por Rafael como experimento, não como adoção definitiva ("é teste. duas semanas e a gente decide").

## Opções consideradas

### Opção A — Laravel Scout + Meilisearch (implementada como piloto, depois revertida)

Indexar pacientes em um motor de busca full-text tolerante a erros de digitação, rodando em container próprio.

### Opção B — Manter a busca no PostgreSQL, com melhoria no filtro por nome

Levantada por Thiago ao final do piloto, como alternativa ao Meilisearch.

## Decisão

**Rejeitada a adoção do Meilisearch.** Após o piloto, Marcos reportou em 2023-06-06 que "não compensou": o Meilisearch exigia um serviço adicional para manter (índice, reindexação em caso de falha, backup, alerta), e a diferença de qualidade de busca para o volume então existente (maior clínica com ~30 mil pacientes) foi pequena. O risco operacional do serviço extra já havia se manifestado durante o próprio piloto: em 2023-05-24, o índice da clínica Serra Azul ficou desatualizado após uma reinicialização do Meilisearch de madrugada, fazendo um paciente novo não aparecer na busca. A decisão final foi reverter a indexação, o pacote Scout e o serviço do `docker-compose.yml`, mantendo a busca padrão no PostgreSQL com espaço para melhorar o filtro por nome caso necessário.

## Consequências

### Positivas (de não adotar)

- Evitou manter permanentemente um serviço adicional (Meilisearch) cujo retorno, medido no piloto, não superou o custo operacional de reindexação, backup e alerta para o volume de dados da época.
- A decisão de tratar a mudança como piloto com prazo e critério de avaliação definidos (Rafael, 2023-05-09) permitiu reverter de forma limpa, sem deixar código morto em produção — os três commits de implementação foram revertidos via `git revert` na mesma data da decisão.

### Negativas

- O problema original (busca não tolerante a erro de digitação/acentuação para clínicas grandes) permaneceu sem solução definitiva registrada nas fontes após a reversão — ver Needs Input.

## Needs Input

As fontes não registram se, após a reversão, uma melhoria alternativa de busca no PostgreSQL (ex.: `unaccent`, índice trigram) foi efetivamente implementada. Thiago mencionou a possibilidade ("dá pra melhorar o filtro por nome") como algo factível, não como compromisso assumido com responsável e prazo.

## Evidências

- Commit: `a08461f` — "feat: busca de pacientes com scout (poc)" (2023-05-16).
- Commit: `0494bd3` — "chore: meilisearch no compose" (2023-05-16).
- Commit: `8629f57` — "feat: indexa pacientes no meilisearch" (2023-05-18).
- Commit: `a9de541`, `307e564`, `c99efbb` — reverts dos três commits anteriores (2023-06-06).
- Rastro: `contexto/slack/geral.md`, thread de 2023-05-09 a 2023-06-07.
