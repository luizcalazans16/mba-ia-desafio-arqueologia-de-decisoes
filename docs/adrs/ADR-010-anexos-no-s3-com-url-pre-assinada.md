# ADR-010: Anexos no S3, com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-009: Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-011: Sessões no Redis](ADR-011-sessoes-no-redis.md)

## Contexto e problema

Exames e documentos enviados pela recepção ficavam no disco local do servidor (`33e9bfb`). Na véspera, a segunda instância da aplicação tinha entrado atrás do balanceador. Na manhã de 2021-08-10 uma clínica relatou que "o anexo sumiu": o upload caía numa instância e o download, na outra, que respondia 404.

## Opções consideradas

1. **Voltar a uma só instância, com o disco local.** Foi feito na hora, como contenção "até resolver", e desfeito em 2021-08-18.
2. **S3, com download por URL pré-assinada** (escolhida).
3. **Needs Input:** as fontes não registram outras alternativas de armazenamento compartilhado.

## Decisão

Guardar os anexos num bucket S3 privado. O download confere o login na aplicação e redireciona para uma URL temporária, que expira em poucos minutos (10 no código). O arquivo nunca fica público. O bucket tem bloqueio de acesso público e criptografia, e a aplicação usa uma role só com leitura e escrita nele.

## Consequências

### Positivas

- Upload e download passaram a funcionar alternando de instância, e a segunda instância voltou em 2021-08-18.
- O arquivo não passa mais pela aplicação no download, só o redirecionamento (`app/Http/Controllers/AnexoController.php`).

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos com um comando próprio (`220dd2e`), depois removido (`d7a7363`).
- O tipo do arquivo se perdeu no começo e exigiu correção (`6ac7756`).
- O ambiente de desenvolvimento ganhou mais um serviço para simular o S3 (`72295a3`).

## Divergências entre as fontes

- **O que veio primeiro.** O commit `72295a3`, com o disco S3, é das 10h40 de 2021-08-10, minutos antes da mensagem em que o Rafael define a solução (11h05). As duas fontes são do mesmo dia e concordam sobre o que foi feito. **Adotado o Slack** para o porquê. A ordem exata não muda a decisão.

## Evidências

- Commits: `33e9bfb` (anexos no disco local), `72295a3` (disco S3), `1eec607` (upload e URL temporária), `220dd2e` (cópia dos arquivos), `6ac7756`, `d7a7363`.
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido do HEAD).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
