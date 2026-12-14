# Arqueologia de Decisões: Horalis

> O enunciado original deste desafio pode ser lido no [`README.md` do commit `683762f`](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md), o commit do repositório base que o introduziu. Este README conta o processo de reconstrução das decisões arquiteturais da Horalis, não o enunciado em si.

## Sobre o trabalho

A Horalis é um SaaS de agendamento para clínicas no ar desde 2019, sem nenhuma decisão arquitetural registrada em seis anos e meio de histórico. O trabalho aqui foi reconstruir, a partir do código, do `git log` completo (abril/2019 a novembro/2025, 172 commits de 7 pessoas) e dos rastros incompletos em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`, as decisões que moldaram o sistema e o retrato da arquitetura como ela está hoje — sem inventar motivo, alternativa ou consequência que as fontes não sustentassem.

## Ferramentas de IA utilizadas

- **Cursor (agente com acesso a shell e ao filesystem do repositório)** — usado como condutor único de todo o trabalho: leitura do `git log`, dos rastros em `contexto/`, do código em `app/`, `routes/`, `database/migrations/` e `docker-compose.yml`; redação de todas as ADRs, do índice, do HLD e dos diagramas C4; validação da compilação dos `.puml` com `plantuml.jar` via shell.

Não foram usados os plugins de ADR/C4 do marketplace do curso (`claude-mkt-place`) nesta sessão — o agente de IA usado já tinha acesso direto a terminal e ao git, o que a própria dica do enunciado identifica como suficiente para evitar o tropeço do clone raso.

## Como organizei o trabalho

Segui a ordem sugerida pelo próprio enunciado, que é também a ordem de dependência dos artefatos entre si:

1. **Levantamento de fontes primeiro, sem gerar nenhum documento.** Li `contexto/LEIA-ME.md` (que explica o que entrou e o que se perdeu no material exportado), depois `docs/ARQUITETURA.md` (2019), `docs/postmortems/2022-04-12-deploy-travado.md`, as duas atas (`contexto/atas/`), o e-mail da DPO (`contexto/emails/`) e os dois canais do Slack exportados (`contexto/slack/`) por completo.
2. **`git log` completo, em ordem cronológica, com hash + data + autor + mensagem**, levado para dentro do próprio contexto da sessão (evitando o tropeço do clone raso citado no enunciado). Cruzei essa linha do tempo com os rastros para identificar que eventos no Slack/atas correspondiam a que commits.
3. **Exploração do código no HEAD** (`app/`, `routes/`, `database/migrations/`, `docker-compose.yml`, `composer.json`) para confirmar o que é atual e descartar o que os rastros descreviam mas o código já não sustenta (ex.: `docs/ARQUITETURA.md` descreve schema-por-clínica e lembrete síncrono, ambos superados no HEAD).
4. **Lista de decisões candidatas**, cruzando fontes: identifiquei 11 decisões que atendiam à regra dos 3 Es (estrutural, evidente, estável) e 6 candidatas que não atendiam — essas ficaram na lista de descartados do índice, não nas ADRs.
5. **ADRs**, uma por decisão, em ordem cronológica — cada uma escrita só depois de eu confirmar pelo menos um commit (hash) e um rastro (quando existia) que sustentasse contexto, alternativas e motivo.
6. **Índice (`docs/adrs/README.md`)**, com a linha do tempo, o grafo Mermaid das relações (supersedes/amends/depends on extraídas dos metadados de cada ADR) e a lista de descartados.
7. **HLD**, escrito depois das ADRs, para poder linkar cada escolha descrita à ADR vigente (nunca à superseded).
8. **C4**, escrito depois do HLD, descrevendo exatamente os mesmos containers/componentes — e validado com `plantuml.jar -checkonly` a cada nível concluído, não só no final (seguindo a terceira dica do enunciado).
9. **Este README**, por último, para poder descrever com precisão as iterações reais.

## Prompts usados ou adaptados

Dois exemplos representativos do fluxo real de investigação:

```
Leia contexto/LEIA-ME.md, docs/ARQUITETURA.md, docs/postmortems/2022-04-12-deploy-travado.md,
as duas atas em contexto/atas/, o e-mail em contexto/emails/ e os dois arquivos em
contexto/slack/ por completo. Depois rode `git log --all --reverse --date=short
--pretty=format:'%h|%ad|%an|%s'` e me devolva a saída completa. Não gere nenhuma ADR
ainda — eu preciso primeiro cruzar cada evento dos rastros com o commit correspondente,
e marcar o que as fontes dizem claramente por que foi feito versus o que é só a
implementação sem explicação registrada.
```

```
Para a decisão de unificar os schemas em um schema único com tenant_id: cite na ADR
pelo menos um commit de cada responsável da tabela de "próximos passos" da ata de
2022-05-20, não só o commit mais visível. E separe claramente, na seção de
consequências, o efeito colateral de custo de infraestrutura — que a própria ata diz
explicitamente que NÃO foi o motivo da decisão — da causa real (o incidente de
deploy). Se eu não citar isso como "não foi motivo", um leitor desavisado da ADR pode
achar que foi economia.
```

## Erros concretos da IA que peguei e corrigi

1. **Confundir "efeito colateral mencionado" com "motivo da decisão" na unificação de tenant (ADR-010).** Na primeira passada de redação, a seção de consequências positivas da ADR sobre a migração de schema-por-clínica para `tenant_id` único citava a redução de custo de infraestrutura como uma das razões da escolha. Ao reler a ata (`contexto/atas/2022-05-20-reuniao-tenancy.md`), ela registra explicitamente o contrário: *"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."* Corrigi a ADR para citar a economia apenas como consequência observada depois (com a fonte do Slack de 2023-10-17), nunca como motivo da decisão.
2. **Tratar a extração do serviço de disponibilidade (commit `e3b2252`, 2025-01-21) como uma ADR própria.** A primeira lista de candidatos incluía essa extração como uma decisão arquitetural isolada, pelo peso que "introduzir um serviço" pode parecer ter. Ao aplicar a regra dos 3 Es, percebi que não havia alternativa registrada nem mudança de comportamento/contrato externo — é um refactor interno de organização de código, não uma decisão estrutural. Movi para a lista de descartados do índice, com a justificativa explícita de por que falha o critério "estrutural".
3. **Citar o caminho `database/migrations/tenant/...` como se existisse no HEAD.** Numa primeira versão da ADR-002 (schema por clínica), citei esse diretório sem registrar que ele foi removido no commit `827b1b7` ("refactor: remove schema por clínica"). O critério de evidência do desafio exige que o caminho exista no HEAD *ou* em algum commit da `main` — confirmei com `git log --oneline -- 'database/migrations/tenant/*'` que o histórico sustenta a citação, e ajustei o texto da ADR para deixar explícito que é um caminho histórico, hoje removido, não um caminho vigente.
4. **Registrar como ADR uma POC revertida, e criar um arquivo fora das pastas permitidas.** Na primeira entrega, tratei a POC de busca com Laravel Scout + Meilisearch como uma ADR própria (status Rejected) e copiei o enunciado original para `docs/ENUNCIADO.md`. Duas revisões apontaram o problema: a POC foi tratada pela própria equipe como experimento com prazo e critério de decisão definidos de antemão, revertida por completo (três commits de `revert` na mesma data), sem se fixar como parte da arquitetura — falha o critério de **estabilidade** da regra dos 3 Es, então não é matéria de ADR; e `docs/ENUNCIADO.md` ficava fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`, as únicas pastas/arquivos em que o trabalho pode ficar. Corrigi removendo `docs/ENUNCIADO.md` (o enunciado passa a ser referenciado só por link, no topo deste README) e `docs/adrs/ADR-011-busca-de-pacientes-com-meilisearch-rejeitada.md`, renumerando a ADR do WhatsApp de 012 para 011 para manter a numeração sem buracos, e movendo o Meilisearch para a lista de candidatos descartados em `docs/adrs/README.md`.
5. **Tratar uma fala tardia como se não contradissesse a fonte primária da decisão, em vez de registrar a divergência.** A ADR-010 (unificação de schema para `tenant_id`) já citava a ata de 2022-05-20 dizendo que a economia de infraestrutura "não foi o motivo da escolha", mas só depois de uma revisão percebi que a fala de Helena Duarte no Slack em 2023-10-17 ("a unificação do banco foi pra economizar no RDS, né?") contradiz diretamente essa ata, e eu tinha tratado as duas como se concordassem, só com um "efeito colateral" mencionado por ambas sem registrar que uma delas inverte o motivo. Corrigi criando uma seção própria ("Divergência de fontes sobre o motivo") na ADR-010, com as duas versões lado a lado e a justificativa de por que a ata — escrita no dia da decisão, pelo participante técnico que a redigiu — prevalece sobre uma lembrança reconstruída 17 meses depois, num contexto (apresentação para o conselho) que favorece a narrativa de economia independentemente do motivo técnico original.

## Como navegar a entrega

Ordem de leitura sugerida:

1. [`docs/adrs/README.md`](docs/adrs/README.md) — índice: linha do tempo das 11 ADRs, grafo de relações (Mermaid) e os candidatos avaliados e descartados.
2. [`docs/adrs/`](docs/adrs/) (`ADR-001` a `ADR-011`) — cada decisão isolada, com contexto, opções consideradas, decisão, consequências e evidências (commit + arquivo + rastro).
3. [`docs/HLD.md`](docs/HLD.md) — retrato da Horalis como está hoje (HEAD), linkando cada escolha à ADR vigente.
4. [`docs/c4/`](docs/c4/) — `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes da aplicação), todos validados com `plantuml.jar -checkonly`.
5. [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) e [`docs/postmortems/`](docs/postmortems/) — fontes originais do repositório base, não alteradas.
6. [`contexto/`](contexto/) — rastros exportados por Camila Rocha (atas, e-mail, Slack), não alterados.
