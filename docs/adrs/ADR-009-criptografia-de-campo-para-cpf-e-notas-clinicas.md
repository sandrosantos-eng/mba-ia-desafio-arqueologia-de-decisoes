---
status: Accepted
data: 2022-05-04
relacoes: []
---

# ADR-009: Criptografia em nível de campo para CPF e notas clínicas, com hash para busca

## Status

Accepted

## Contexto

A equipe avaliava unificar os dados de todas as clínicas em uma base única, abandonando o isolamento por schema (ver [ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md) e [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md)). Em 2022-05-03, a equipe consultou Paula Mendes, DPO (consultoria externa), sobre o impacto dessa mudança do ponto de vista da LGPD. No e-mail de resposta, Paula apontou que a separação física por schema hoje fornecia, "de graça", um nível de proteção que se perderia com a unificação, e recomendou criptografia em nível de campo para dados sensíveis antes de qualquer unificação.

## Opções consideradas

### Opção A — Confiar apenas na criptografia em repouso do RDS (já ativa)

**Descartada pela DPO**: a criptografia de disco protege contra acesso físico ao disco/backup, mas não contra leitura pela aplicação ou por uma consulta mal escrita que traga registros de outra clínica em texto claro — exatamente o risco que a unificação de base aumentaria.

### Opção B — Criptografia de campo para CPF e notas clínicas + hash para busca (escolhida, recomendada pela DPO)

Criptografar o conteúdo de `cpf` e `notas_clinicas` na aplicação, campo a campo, e manter um hash com chave (HMAC) do CPF ao lado, para permitir busca sem expor o valor original.

## Decisão

Adotar criptografia de campo via o cast `encrypted` do Laravel para `cpf` e `notas_clinicas`, e criar uma coluna `cpf_hash` (HMAC-SHA256 com chave própria, separada da chave de criptografia) para suportar a busca de paciente por CPF, já que o valor criptografado não é pesquisável diretamente. Um comando converte os dados já existentes em todos os schemas vigentes na época. A migração para base única (ADR-010) ficaria condicionada à conclusão desta criptografia em produção — condição explicitamente registrada na ata de 2022-05-20.

## Consequências

### Positivas

- Reduziu a exposição de dados sensíveis (CPF, notas clínicas) em texto claro mesmo para quem tivesse acesso direto ao banco, mitigando o aumento de risco identificado pela DPO antes da unificação de base.
- Manteve a usabilidade da busca por CPF pela recepção, via hash determinístico.
- Tornou-se pré-requisito explícito e bloqueador para [ADR-010](ADR-010-tenant-id-em-schema-unico-no-lugar-de-schema-por-clinica.md).

### Negativas

- Exige gestão de duas chaves segregadas do banco (criptografia e HMAC), aumentando a superfície operacional (rotação, custódia).
- Qualquer busca ou relatório que precisasse olhar o CPF em texto claro fora da aplicação (ex.: consulta direta ao banco para suporte) deixou de ser trivial — trade-off aceito e recomendado explicitamente pela DPO.

## Evidências

- Commit: `1be1d22` — "feat: criptografia de cpf e notas clínicas" (2022-05-10).
- Commit: `98ff77d` — "feat: busca de paciente por cpf com hash" (2022-05-12).
- Commit: `1896d92` — "chore: comando para criptografar dados existentes" (2022-05-17).
- Commit: `0b019de` — "test: criptografia de campos e busca por cpf" (2022-05-24).
- Arquivo: `app/Models/Paciente.php` (casts `cpf` => `encrypted`, geração de `cpf_hash`).
- Arquivo: `app/Criptografia/HashCpf.php`.
- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md`.
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md`, seção "Condição para a migração".
