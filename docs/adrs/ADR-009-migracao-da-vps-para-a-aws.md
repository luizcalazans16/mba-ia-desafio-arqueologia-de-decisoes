# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Rafael Lima (é quem comunica a migração; os demais são Needs Input)
- **Relações:**
  - relates to [ADR-004: Lembretes em fila no Redis, com worker dedicado](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

Desde o MVP, a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, e o deploy era um script via SSH (`48fa4b5`).

Em 2021-06-07 o Rafael registrou a mudança já concluída: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

**Needs Input:** o problema que motivou a migração. A decisão aparece só depois de tomada.

## Opções consideradas

1. **AWS, com banco e Redis gerenciados (RDS e ElastiCache)** (escolhida).
2. **Needs Input:** nenhuma fonte registra alternativas, como outra nuvem ou uma VPS maior.

## Decisão

Rodar a produção na AWS, com PostgreSQL no RDS, Redis no ElastiCache e a aplicação e o worker também lá.

**Sobre a data:** 2021-06-07 é o primeiro registro explícito da decisão nas fontes. A decisão em si é anterior: o código já era preparado para rodar atrás de um load balancer em 2021-05-11 (`69b2887`), e a migração terminou em 2021-06-04. O dia em que se decidiu é Needs Input.

## Consequências

### Positivas

- Em agosto de 2021 a aplicação passou a ter duas instâncias atrás de um balanceador.
- O banco gerenciado tem criptografia de disco ativa, como a DPO registrou em 2022.
- O S3 ficou disponível para os anexos ([ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)).

### Negativas

- A segunda instância expôs o que dependia do disco local: anexos davam 404 e usuários eram deslogados em 2021-08-10 ([ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [ADR-011](ADR-011-sessoes-no-redis.md)).
- O limite de conexões do RDS virou uma preocupação, registrada na ata de 2022-05-20.

## Needs Input

- **O motivo.** Há sintomas anteriores na VPS: Postgres "apertado" à tarde (2020-02-12) e disco em 85% (2020-05-06). Nenhuma fonte os liga à migração, e por isso esta ADR não os adota como causa.
- As alternativas e quem participou da decisão.
- Qual serviço da AWS executa a aplicação e o worker. As fontes só nomeiam RDS e ElastiCache, e a infraestrutura não está neste repositório.

## Evidências

- Commits: `48fa4b5` (deploy na VPS), `69b2887` (preparo para o load balancer), `cad4e26` (remove o script de deploy da VPS).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` e `scripts/crontab` (removidos do HEAD), `docs/ARQUITETURA.md` (seção Infraestrutura, retrato de 2019).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2020-05-06, 2021-06-07 e 2021-08-10), `docs/postmortems/2022-04-12-deploy-travado.md` (contexto da infraestrutura), `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`.
