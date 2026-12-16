# Arqueologia de Decisões: Horalis

> O enunciado do desafio está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes), no `README.md` do commit `683762f`. Este README descreve o processo de reconstrução das decisões arquiteturais da Horalis.

## Sobre o trabalho

A Horalis é um SaaS de agendamento para clínicas, no ar desde 2019, sem nenhuma decisão arquitetural registrada. O histórico do repositório base vai de abril de 2019 a novembro de 2025: são 163 commits até `683762f`, 162 deles de seis pessoas da Horalis e um que adiciona o enunciado. O trabalho foi reconstruir, a partir do código, do `git log` e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`:

- as decisões que moldaram o sistema, em 11 ADRs;
- o retrato da arquitetura no HEAD, no HLD e nos diagramas C4.

Onde as fontes não dizem por que algo foi feito, que alternativas existiram ou quem decidiu, a ADR marca **Needs Input** em vez de preencher a lacuna.

## Ferramentas de IA utilizadas

- **Cursor, em modo agente**, com acesso ao terminal e aos arquivos do repositório. Foi usado para:
  - ler o `git log` completo, os rastros, o código, as migrations e o `docker-compose.yml`;
  - escrever as ADRs, o índice, o HLD e os diagramas C4;
  - conferir hashes com `git cat-file -e` e caminhos com `git log -- <caminho>`;
  - compilar os `.puml` com `java -jar plantuml.jar -checkonly`.

Os plugins de ADR e C4 do marketplace do curso não foram usados: o agente já tinha terminal e o histórico completo do git, que é o que evita o tropeço do clone raso.

## Como organizei o trabalho

1. **Fontes antes de qualquer documento.**
   - Li `contexto/LEIA-ME.md`, `docs/ARQUITETURA.md`, o postmortem, as duas atas, o e-mail da DPO e os dois canais do Slack.
   - Rodei o `git log --reverse` completo, com hash, data, autor e mensagem.
   - Cruzei cada evento dos rastros com o commit correspondente.
2. **Código no HEAD.** Conferi em `app/`, `routes/`, `config/`, `database/migrations/` e `docker-compose.yml` o que é atual. Muito do que o `docs/ARQUITETURA.md` descreve já não existe: schema por clínica, lembrete síncrono por e-mail e disco local.
3. **Candidatas e regra dos 3 Es.**
   - 11 decisões entraram como ADR.
   - 8 candidatas ficaram na lista de descartadas do índice, cada uma com o critério que não atende.
4. **ADRs em ordem cronológica.**
   - Cada uma cita commit, caminho e rastro quando existe.
   - Relações `supersedes` e `amends` estão declaradas nos dois lados.
   - A ADR-010 registra a divergência entre a ata e a fala posterior da Helena.
5. **Índice.** O índice tem a linha do tempo e um Mermaid com exatamente as seis relações declaradas no frontmatter das ADRs.
6. **HLD, depois as ADRs.** Cada escolha descrita no HLD aponta para a ADR vigente.
7. **C4, depois o HLD.** Os diagramas mostram os mesmos containers e componentes do HLD, e cada nível foi compilado com `-checkonly`.
8. **Revisões.** A entrega passou por três rodadas de correção pedidas na avaliação. Na terceira, além dos dois pontos apontados, auditei todas as ADRs, o índice, o HLD, os diagramas e este README contra as fontes; as correções estão na lista de erros abaixo.

## Prompts usados

O primeiro prompt veio depois de eu colar o enunciado completo na conversa:

```
pode começar a desenvolver o desafio
```

Os de revisão eram o feedback da avaliação colado na íntegra. Este foi o da segunda rodada:

```
verifique se realmente o que foi validado faz sentido — A ADR-010 trata a fala da
Helena no #geral de 2023-10-17 ('a unificação do banco foi pra economizar no RDS')
como 'efeito colateral', mas essa fala contradiz a ata de 2022-05-20, que diz que a
economia não foi o motivo e que o motivo era o deploy. Registre na ADR as duas versões
do motivo e justifique por que a ata, escrita na reunião da decisão, prevalece sobre a
lembrança de 2023. Reveja esse ponto e envie novamente.
```

Este foi o da terceira rodada, que também pedia a auditoria completa:

```
A ADR-008 (anexos no S3 e sessões no Redis) afirma que o armazenamento compartilhado
foi a 'única solução discutida', mas o thread do #arquitetura de 2021-08-10 só traz o
diagnóstico e a decisão, sem alternativa nenhuma, e a ADR não marca Needs Input nas
alternativas. Troque esse trecho por Needs Input, dizendo o que falta saber sobre
outras opções avaliadas. No Mermaid do índice, a seta ADR-004 → ADR-005 (relates to)
não existe nos metadados de nenhuma das duas ADRs: declare a relação ou remova a seta.
preciso que vc revise todo o projeto e corrija o que precisa para concluir de fato
```

## Erros concretos da IA que peguei e corrigi

1. **Arquivo fora das pastas permitidas e POC revertida tratada como ADR.**
   - O que aconteceu: a primeira entrega copiou o enunciado para `docs/ENUNCIADO.md` e registrou como ADR-011 a POC do Meilisearch, revertida em junho de 2023.
   - Correção: removi o arquivo e deixei só o link no topo deste README. A POC virou o candidato descartado nº 6, porque falha o critério de estabilidade, e a ADR do WhatsApp foi renumerada para 011 (commit `1fb9ffa`).
2. **Divergência de fontes tratada como concordância.**
   - O que aconteceu: a ADR-010 chamava de "efeito colateral" a fala da Helena de 2023-10-17, que atribui a unificação à economia no RDS. Essa fala contradiz a ata de 2022-05-20.
   - Correção: a ADR agora tem uma seção com as duas versões do motivo. Ela explica por que a ata prevalece: foi escrita na reunião da decisão, e a Helena não estava presente (commit `2b27a40`).
3. **Alternativa e relação inventadas.**
   - O que aconteceu: a ADR-008 dizia que o armazenamento compartilhado foi a "única solução discutida", sem fonte. O Mermaid do índice tinha uma seta ADR-004 → ADR-005 que não existia nos metadados.
   - Correção: troquei a frase por Needs Input, dizendo o que falta saber, e removi a seta. Hoje o Mermaid tem as mesmas seis relações do frontmatter.
4. **Leitura errada de uma fonte (ADR-011).**
   - O que aconteceu: a ADR dizia que os 18% de faltas eram "o resultado do piloto com WhatsApp já ativo".
   - O que a fonte diz: no `#geral` de 2023-09-12, Rafael escreveu "o SMS é o 18% do piloto", ou seja, 18% era o patamar com SMS e 11% com WhatsApp. A ADR também dizia que em 2020 os lembretes saíam por SMS, quando o canal era único e configurado no `.env`.
   - Correção: reescrevi a ADR.
5. **HLD e C4 descrevendo o que o código não faz.**
   - O que aconteceu:
     - o HLD listava um canal de e-mail que não existe no HEAD e dizia que a lista de espera avisa pacientes, quando o listener só grava `avisado_em` e escreve no log;
     - o C2 tinha uma relação scheduler → app que não existe e não mostrava o nginx;
     - o índice citava `dd800dc` como origem do plano de microsserviço, mas o texto entrou no `docs/ARQUITETURA.md` em `fd9a487`.
   - Correção: conferi tudo no código e no `git log -S` e corrigi.
6. **Afirmações sem fonte em outras ADRs.** A auditoria também encontrou motivo e alternativas preenchidos sem fonte:
   - ADR-003: lembrete síncrono;
   - ADR-006: REST versus GraphQL;
   - ADR-007: ida para a AWS.

   Em cada caso, troquei o trecho pelo que a fonte diz ou por Needs Input.

Os itens 3 a 6 estão no commit da terceira rodada de revisão.

## Como navegar a entrega

1. [`docs/adrs/README.md`](docs/adrs/README.md): linha do tempo das 11 ADRs, grafo de relações e os 8 candidatos descartados.
2. [`docs/adrs/`](docs/adrs/), de `ADR-001` a `ADR-011`: contexto, opções, decisão, consequências, evidências e Needs Input.
3. [`docs/HLD.md`](docs/HLD.md): a Horalis no HEAD, com links para as ADRs vigentes.
4. [`docs/c4/`](docs/c4/): `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes). Para validar, rode `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.
5. [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md), [`docs/postmortems/`](docs/postmortems/) e [`contexto/`](contexto/): as fontes originais, sem alteração.
