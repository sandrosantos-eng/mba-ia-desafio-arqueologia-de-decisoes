---
status: Accepted
data: 2021-08-10
relacoes:
  - depends on: [ADR-007](ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md)
---

# ADR-008: Anexos no S3 (com URL pré-assinada) e sessões no Redis

## Status

Accepted

## Contexto

Em 2021-08-10, Thiago Fonseca avisou no `#arquitetura` que tinha subido, no fim do dia anterior, uma segunda instância da aplicação atrás do balanceador (ver [ADR-007](ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md)). Na mesma manhã, duas falhas foram relatadas: anexos enviados pela recepção retornando 404 de forma intermitente, e usuários sendo deslogados sem motivo aparente. Juliana Prado diagnosticou a causa: anexos ficavam em `storage/app/anexos`, disco local do servidor (ver `docs/ARQUITETURA.md`), então um upload numa instância não era visível pela outra; sessões ficavam em arquivo local (`storage/framework/sessions`), então uma troca de instância entre requisições perdia a sessão. Rafael Lima mandou retirar a segunda instância como mitigação imediata.

## Opções consideradas

### Opção escolhida — anexos no S3 com URL pré-assinada e sessões no Redis

Descrita na seção Decisão.

### Needs Input — outras opções avaliadas

O thread de 2021-08-10 no `#arquitetura` vai direto do diagnóstico (10h45–10h47) à decisão de Rafael Lima (11h05–11h06), sem registrar nenhuma alternativa discutida nem descartada. Falta saber:

- se outras formas de compartilhar o estado entre instâncias foram consideradas antes de escolher S3 e Redis (por exemplo, afinidade de sessão no balanceador, um sistema de arquivos compartilhado entre instâncias ou sessões no banco de dados) e, se foram, por que foram descartadas;
- se manter uma única instância, sem escala horizontal, chegou a ser avaliado como solução permanente;
- se houve discussão em call, DM ou ferramenta fora do material exportado (o `contexto/LEIA-ME.md` avisa que parte das conversas não foi recuperada).

## Decisão

- Anexos passam a ser armazenados em um bucket S3, com download por URL pré-assinada (`temporaryUrl`) de curta duração, nunca tornando o arquivo público. Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role para a aplicação restrita a `put`/`get`.
- Sessões passam a usar o Redis já disponível via ElastiCache (`SESSION_DRIVER=redis`), reaproveitando a conexão já existente para a fila ([ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).
- Um comando (`anexos:migrar-para-s3`) foi criado para copiar os arquivos existentes em disco local para o S3, atualizando o caminho no banco; cerca de 41 mil arquivos foram migrados, e os arquivos locais foram apagados somente após conferência de contagens.

## Consequências

### Positivas

- Duas instâncias da aplicação voltaram a operar simultaneamente atrás do balanceador sem inconsistência de anexos ou de sessão (confirmado por teste manual alternando instâncias em 2021-08-18).
- O arquivo de anexo nunca fica público: o download passa por URL pré-assinada que expira em poucos minutos, e o bucket tem bloqueio de acesso público e criptografia.

### Negativas

- Download de anexo e login passaram a depender da disponibilidade do S3 e do Redis (ElastiCache), em vez do disco local da instância.
- Foi preciso migrar os cerca de 41 mil arquivos existentes com o comando `anexos:migrar-para-s3` e conferir as contagens manualmente antes de apagar os originais do disco local (Juliana Prado, 2021-08-19).

## Evidências

- Commit: `72295a3` — "feat: disco s3 e serviço s3 local no compose" (2021-08-10).
- Commit: `1eec607` — "feat: anexos no s3 com url temporária" (2021-08-11).
- Commit: `220dd2e` — "chore: comando para migrar anexos locais para o s3" (2021-08-12).
- Commit: `4e96d46` — "feat: sessões no redis" (2021-08-17).
- Arquivo: `app/Anexos/ArmazenamentoAnexos.php`.
- Arquivo: `config/filesystems.php`.
- Arquivo: `config/session.php`.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2021-08-10 a 2021-08-19.
