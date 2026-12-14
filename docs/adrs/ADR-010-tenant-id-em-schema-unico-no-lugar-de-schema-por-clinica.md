---
status: Accepted
data: 2022-05-20
relacoes:
  - supersedes: [ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md)
  - depends on: [ADR-009](ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md)
---

# ADR-010: Schema único com coluna `tenant_id`, no lugar de um schema por clínica

## Status

Accepted

## Contexto

Ação direta do postmortem do incidente de 2022-04-12 (`docs/postmortems/2022-04-12-deploy-travado.md`): o comando `tenants:migrate` ([ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md)) levou 5h30 para migrar 380 schemas, deixando clínicas com erro 500 em um estado misto de deploy. Em 2022-05-20, a equipe (Rafael, Juliana, Marcos, Thiago, Beatriz) se reuniu para avaliar o modelo de multi-tenancy, com dois problemas-guia definidos por Rafael: o tempo de migration crescia com o número de clínicas (380 então, previsão de 600+ até fim de 2023), e o deploy sempre produzia um estado misto.

## Opções consideradas

### Opção A — Manter schema por clínica, paralelizar as migrations

Juliana prototipou migração paralela (8 processos), reduzindo o tempo estimado de 5h30 para ~50 minutos.

**Descartada**: não mudava a natureza do problema — o tempo continuaria crescendo com o número de clínicas, o estado misto continuaria existindo (por menos tempo), e o paralelismo seria limitado pela carga que o banco aguenta em horário de uso; Thiago alertou que índices em paralelo em tabelas grandes poderiam degradar o desempenho para todas as clínicas.

### Opção B — Um banco por clínica

Levantada por Thiago, por completude.

**Descartada**: pioraria o problema de migração (380 bancos em vez de 380 schemas) e agravaria o limite de conexões do RDS, já considerado uma preocupação.

### Opção C — Schema único com Row Level Security (RLS) do PostgreSQL

Proposta por Beatriz.

**Descartada** por dois motivos: (1) RLS dependeria de uma variável de sessão com a clínica setada a cada request/transação, o que em um pool de conexões reaproveitadas criava risco de uma requisição herdar a variável da anterior e enxergar dados de outra clínica — justamente o risco que se queria evitar; (2) o time não tinha experiência operacional com RLS em produção. Rafael registrou que a ideia poderia ser revisitada no futuro com mais experiência do time, mas não como base da mudança no momento.

### Opção D — Schema único com coluna `tenant_id` e escopo global na aplicação (escolhida)

Proposta por Rafael e Marcos: todas as tabelas de clínica recebem `tenant_id`; uma trait (`BelongsToTenant`) aplica escopo global de leitura/escrita; um middleware identifica o tenant da requisição (ou do token, na API) e os jobs carregam `tenant_id` no payload; o comando `tenants:migrate` deixa de existir, voltando a ser `php artisan migrate` padrão.

## Decisão

Migrar de schema-por-clínica para schema único com coluna `tenant_id`, escopo global via trait `BelongsToTenant` nos models, e middleware `IdentificarTenant` (substituindo `DefinirSchemaTenant`) para identificar o tenant por sessão web ou por token de API.

A migração ficou condicionada à conclusão em produção da criptografia de CPF e notas clínicas pedida pela DPO ([ADR-009](ADR-009-criptografia-de-campo-para-cpf-e-notas-clinicas.md)) — explicitamente registrado como pré-requisito, não como decisão simultânea.

Riscos discutidos e mitigação definida na própria ata: consultas que fujam do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) podem trazer dados de outra clínica — mitigado por testes de isolamento entre clínicas e revisão obrigatória desses usos; a perda da separação física aumenta o peso dos dados sensíveis em texto claro — mitigado pela condição de depender da ADR-009.

Um efeito colateral citado (redução do número de conexões/metadados, possibilidade de instância RDS menor) foi explicitamente registrado como **não sendo o motivo da decisão** — Rafael pediu que a mudança não fosse vendida internamente como economia, porque "o motivo é o deploy".

## Divergência de fontes sobre o motivo

As fontes divergem explicitamente sobre por que a unificação foi feita, e essa divergência precisa ficar registrada, não resolvida silenciosamente:

- **Ata de 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`), escrita por Marcos Teixeira no dia da própria reunião de decisão: o motivo é o incidente de deploy (tempo de migration crescendo com o número de clínicas e estado misto durante o deploy). A redução de custo de infraestrutura é citada como "efeito colateral bem-vindo", e a ata registra que **Rafael pediu explicitamente para não vender a mudança como economia internamente**, porque "o motivo é o deploy".
- **Slack `#geral`, 2023-10-17** (`contexto/slack/geral.md`): mais de um ano depois, montando uma apresentação para o conselho, Helena Duarte pergunta "a unificação do banco foi pra economizar no RDS, né?", e Thiago Fonseca confirma apenas que "a conta caiu bastante depois disso" — sem contestar a premissa de Helena nem reafirmar o motivo original do deploy.

**Esta ADR adota a ata de 2022-05-20 como fonte do motivo**, pelos seguintes critérios:

1. **Proximidade temporal e autoria.** A ata foi escrita no mesmo dia da reunião em que a decisão foi tomada, por um dos participantes técnicos diretamente envolvidos (Marcos Teixeira), registrando a deliberação enquanto ela acontecia. A fala de Helena é uma lembrança reconstruída 17 meses depois, fora do contexto técnico original.
2. **Papel de quem fala.** Helena (CEO) está preparando uma narrativa para o conselho sobre custo — um contexto que favorece naturalmente uma explicação em termos de economia, mesmo que não tenha sido o motivo técnico. A pergunta dela ("né?") tem tom de confirmação de algo que ela já assumia, não de quem estava na decisão original.
3. **A resposta de Thiago não confirma o motivo, só o efeito.** "A conta caiu bastante depois disso" é consistente com a própria ata (que já previa essa consequência como efeito colateral bem-vindo) e não é uma afirmação de que essa tenha sido a motivação da equipe técnica em maio de 2022.
4. **Registro explícito e deliberado contra essa narrativa.** A ata não é omissa sobre o ponto — ela registra que Rafael **antecipou e rejeitou ativamente** essa mesma leitura ainda em 2022, o que pesa mais do que uma lembrança posterior não contestada.

Fica registrado, portanto, que a explicação de custo circula internamente na empresa (inclusive em material para o conselho) como se fosse o motivo da decisão, mas essa não é a leitura que esta ADR adota como motivo da escolha — apenas como consequência observada depois.

## Consequências

### Positivas

- A migration do schema passou a rodar uma única vez, independente do número de clínicas, eliminando a causa raiz do incidente de 2022-04-12.
- O deploy deixou de ter estado misto: a tabela tem a coluna nova para todo mundo, ou não tem para ninguém.
- Efeito colateral (não motivador — ver "Divergência de fontes sobre o motivo" acima) de redução de custo de infraestrutura, observado por Thiago Fonseca e mencionado por Helena Duarte em 2023-10-17.

### Negativas

- Perda do isolamento físico forte entre clínicas que motivou a [ADR-002](ADR-002-isolamento-multitenant-por-schema-de-clinica.md) originalmente — agora dependente inteiramente da correção do escopo global da aplicação, sem a rede de segurança adicional do `search_path`.
- Qualquer bug ou omissão do escopo global (`withoutGlobalScopes`, SQL cru) é um risco de vazamento de dados entre clínicas, mitigado apenas por disciplina de revisão e testes, não por barreira estrutural do banco.

## Evidências

- Commit: `396964c` — "feat: escopo global de tenant nos models" (2022-06-07).
- Commit: `e75b0d0` — "feat: middleware IdentificarTenant" (2022-06-08).
- Commit: `08fab1a` — "feat: tabelas da clínica no schema public com tenant_id" (2022-06-09).
- Commit: `f60eb60` — "chore: comando para copiar os dados dos schemas" (2022-06-14).
- Commit: `f61f605` — "test: isolamento entre clínicas" (2022-06-21).
- Commit: `827b1b7` — "refactor: remove schema por clínica" (2022-06-28), remove `DefinirSchemaTenant` e `TenantsMigrate`.
- Arquivo: `app/Tenancy/BelongsToTenant.php`.
- Arquivo: `app/Http/Middleware/IdentificarTenant.php`.
- Arquivo: `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md`.
- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md`.
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md`.
