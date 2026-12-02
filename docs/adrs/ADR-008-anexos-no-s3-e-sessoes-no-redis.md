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

Em 2021-08-10, Thiago Fonseca subiu uma segunda instância da aplicação atrás do balanceador (ver [ADR-007](ADR-007-migracao-de-infraestrutura-da-vps-para-aws.md)). No mesmo dia, duas falhas foram relatadas: anexos enviados pela recepção retornando 404 de forma intermitente, e usuários sendo deslogados sem motivo aparente. O diagnóstico de Juliana Prado identificou a causa raiz: anexos ficavam em `storage/app/anexos`, disco local do servidor (ver `docs/ARQUITETURA.md`), então um upload numa instância não era visível pela outra; sessões ficavam em arquivo local (`storage/framework/sessions`), então uma troca de instância entre requisições perdia a sessão do usuário. A segunda instância foi retirada imediatamente como mitigação.

## Opções consideradas

As fontes não registram alternativas explicitamente descartadas — a causa raiz (armazenamento local de estado em ambiente multi-instância) aponta diretamente para armazenamento compartilhado como única solução discutida.

## Decisão

- Anexos passam a ser armazenados em um bucket S3, com download por URL pré-assinada (`temporaryUrl`) de curta duração, nunca tornando o arquivo público. Thiago criou o bucket com bloqueio de acesso público e criptografia, e uma role para a aplicação restrita a `put`/`get`.
- Sessões passam a usar o Redis já disponível via ElastiCache (`SESSION_DRIVER=redis`), reaproveitando a conexão já existente para a fila ([ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).
- Um comando (`anexos:migrar-para-s3`) foi criado para copiar os arquivos existentes em disco local para o S3, atualizando o caminho no banco; cerca de 41 mil arquivos foram migrados, e os arquivos locais foram apagados somente após conferência de contagens.

## Consequências

### Positivas

- Duas instâncias da aplicação voltaram a operar simultaneamente atrás do balanceador sem inconsistência de anexos ou de sessão (confirmado por teste manual alternando instâncias em 2021-08-18).
- Estado da aplicação (sessão, arquivos) passou a ser externo ao processo/instância, pré-requisito para escalar horizontalmente.

### Negativas

- Introduziu dependência de disponibilidade do S3 e do Redis (ElastiCache) para funcionalidades antes resolvidas localmente (download de anexo, login).
- Exigiu uma janela de migração de dados (cópia de ~41 mil arquivos) com checagem manual antes de apagar os originais — um processo que não se repetiria automaticamente em caso de nova mudança de armazenamento.

## Evidências

- Commit: `72295a3` — "feat: disco s3 e serviço s3 local no compose" (2021-08-10).
- Commit: `1eec607` — "feat: anexos no s3 com url temporária" (2021-08-11).
- Commit: `220dd2e` — "chore: comando para migrar anexos locais para o s3" (2021-08-12).
- Commit: `4e96d46` — "feat: sessões no redis" (2021-08-17).
- Arquivo: `app/Anexos/ArmazenamentoAnexos.php`.
- Arquivo: `config/filesystems.php`.
- Arquivo: `config/session.php`.
- Rastro: `contexto/slack/arquitetura.md`, thread de 2021-08-10 a 2021-08-19.
