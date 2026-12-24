# ADR-011: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca
- **Relações:**
  - depends on [ADR-004: Lembretes em fila no Redis, com worker dedicado](ADR-004-fila-no-redis-com-worker-dedicado.md)
  - depends on [ADR-009: Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-010: Anexos no S3, com download por URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel era a padrão do Laravel, em arquivo no servidor. Com a segunda instância atrás do balanceador, havia "gente sendo deslogada do nada": quem trocava de instância perdia a sessão. O problema apareceu no mesmo dia e pela mesma causa dos anexos ([ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)), mas é outra decisão: outro dado, outro destino.

## Opções consideradas

1. **Voltar a uma só instância, com a sessão em arquivo.** Contenção de 2021-08-10, desfeita em 2021-08-18.
2. **Sessão no Redis** (escolhida), "que a gente já tem no ElastiCache".
3. **Needs Input:** as fontes não registram outras alternativas, como sessão no banco ou afinidade de sessão no balanceador.

## Decisão

Usar o Redis como driver de sessão, na conexão que já existia para as filas. O mesmo commit passou também o cache padrão de arquivo para Redis (`4e96d46`).

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18, sem dependência do disco local.
- Nenhum serviço novo: "é só `SESSION_DRIVER=redis`".

### Negativas

- O Redis passou a sustentar fila, cache e sessão. Pela configuração no HEAD, os três usam o mesmo servidor, então uma queda dele afeta os três ao mesmo tempo. Isso foi observado em `config/session.php`, `config/cache.php` e `config/queue.php`; nenhuma conversa da época trata do ponto.

## Evidências

- Commits: `4e96d46` (sessão e cache no Redis), `e4cf1d5` (origem do Redis no projeto).
- Arquivos: `config/session.php`, `config/cache.php`, `config/queue.php`, `config/database.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-18), `docs/ARQUITETURA.md` (sessão em arquivo, retrato de 2019).
