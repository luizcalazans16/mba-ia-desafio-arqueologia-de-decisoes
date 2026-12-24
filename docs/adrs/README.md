# Decisões arquiteturais da Horalis

Este índice é a porta de entrada das decisões que moldaram a Horalis entre 2019 e 2025. Elas foram reconstruídas a partir do código, do histórico do git e dos rastros em `contexto/` e `docs/`. O que as fontes não respondem está marcado como **Needs Input** dentro de cada ADR.

Para saber como o sistema é hoje, veja o [HLD](../HLD.md) e os [diagramas C4](../c4/).

## Linha do tempo

| Nº | Decisão | Status | Data |
|---|---|---|---|
| 001 | [PostgreSQL como banco relacional](ADR-001-postgresql-como-banco-relacional.md) | Accepted | 2019-04-01 |
| 002 | [Monólito Laravel com telas em Blade](ADR-002-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 003 | [Isolamento por um schema de banco por clínica](ADR-003-isolamento-por-schema-de-clinica.md) | Superseded | 2019-04-02 |
| 004 | [Lembretes em fila no Redis, com worker dedicado](ADR-004-fila-no-redis-com-worker-dedicado.md) | Accepted | 2020-02-12 |
| 005 | [Interface CanalLembrete entre o job e os provedores de mensagem](ADR-005-interface-de-canal-para-lembretes.md) | Accepted | 2020-03-10 |
| 006 | [SMS pelo Twilio como canal de lembrete](ADR-006-sms-pelo-twilio-como-canal-de-lembrete.md) | Accepted | 2020-03-10 |
| 007 | [API REST para o app, com a versão na URL](ADR-007-api-rest-com-versao-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Autenticação do app com tokens opacos do Sanctum](ADR-008-autenticacao-do-app-com-sanctum.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3, com download por URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 011 | [Sessões do painel no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia por campo de CPF e notas clínicas](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | Accepted | 2022-05-04 |
| 013 | [Schema único com tenant_id e escopo global na aplicação](ADR-013-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 |
| 014 | [Evento de domínio para a mudança de status do agendamento](ADR-014-evento-de-mudanca-de-status-do-agendamento.md) | Accepted | 2022-10-04 |
| 015 | [WhatsApp como canal principal de lembrete, com fallback para SMS](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) | Accepted | 2023-09-12 |

Só a ADR-003 deixou de valer. A ADR-006 continua vigente com a emenda da ADR-015: o SMS deixou de ser o canal único e virou fallback. As fontes não mostram decisão arquitetural nova em 2024 e 2025: os commits desse período são funcionalidades pontuais, correções, ajustes de ambiente e uma refatoração interna.

## Relações entre as decisões

A seta parte da ADR que declara a relação. Linha cheia é substituição ou emenda, tracejada é dependência, e sem ponta é relação simples (`relates to`). A ADR-014 não tem relação sustentada pelas fontes.

```mermaid
flowchart TD
    A001["001 PostgreSQL"]
    A002["002 Monólito Laravel e Blade"]
    A003["003 Schema por clínica"]
    A004["004 Fila no Redis com worker"]
    A005["005 Interface CanalLembrete"]
    A006["006 SMS pelo Twilio"]
    A007["007 API REST com versão na URL"]
    A008["008 Sanctum no app"]
    A009["009 Migração para a AWS"]
    A010["010 Anexos no S3"]
    A011["011 Sessões no Redis"]
    A012["012 Criptografia por campo"]
    A013["013 Schema único com tenant_id"]
    A014["014 Evento de mudança de status"]
    A015["015 WhatsApp com fallback SMS"]

    A013 -->|supersedes| A003
    A015 -->|amends| A006

    A003 -.->|depends on| A001
    A006 -.->|depends on| A005
    A007 -.->|depends on| A002
    A008 -.->|depends on| A007
    A010 -.->|depends on| A009
    A011 -.->|depends on| A004
    A011 -.->|depends on| A009
    A013 -.->|depends on| A012
    A015 -.->|depends on| A005

    A004 ---|relates to| A005
    A004 ---|relates to| A009
    A008 ---|relates to| A013
    A010 ---|relates to| A011

    classDef substituida fill:#eeeeee,stroke:#999999,color:#666666,stroke-dasharray:4 3
    class A003 substituida
```

## Candidatos avaliados que não viraram ADR

O critério é a regra dos 3 Es. Uma decisão pede ADR quando é **estrutural** (muda a forma do sistema e custa caro reverter), **evidente** (outras pessoas do time vão precisar entender o porquê) e **estável** (foi feita para durar, e durou). Basta falhar em um dos três para ficar de fora.

| Candidato | Evidência | Es que faltam | Por que ficou de fora |
|---|---|---|---|
| Busca de pacientes com Laravel Scout e Meilisearch | `a08461f`, `0494bd3` e `8629f57`, revertidos em `a9de541`, `307e564` e `c99efbb`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Estável | Foi combinada como teste ("é teste. duas semanas e a gente decide") e desfeita em três semanas. Nada dela existe no HEAD. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Estrutural | É ferramenta de formatação. Mexeu em muitos arquivos, mas não mudou nenhum comportamento. |
| Lembretes saindo 3h adiantados | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Estrutural | É correção de bug: a janela passou a ser calculada no fuso da clínica, como sempre deveria ter sido. A origem do erro está citada na [ADR-013](ADR-013-schema-unico-com-tenant-id.md). |
| Ajuste de timeout, tentativas e backoff dos jobs | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Estrutural | É calibragem de parâmetros da fila que já existia. Muda em uma linha e está citada na [ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md). |
| Upgrades de Laravel e PHP (5.8 até 10, 7.3 até 8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | Estrutural | Manutenção de versão da stack já decidida na [ADR-002](ADR-002-monolito-laravel-com-blade.md): "só dependência". |
| Versões de Postgres e Redis e troca do MinIO pelo s3mock no compose | `ea99585`, `3962b4f`, `c83bd4a`, `23ac85a` | Estrutural | Manutenção do ambiente de desenvolvimento, sem trocar a tecnologia usada. |
| Extração do serviço de disponibilidade | `e3b2252`, `8cd4f7d`; `app/Agenda/Disponibilidade.php` | Estrutural | Refatoração interna: reúne numa classe uma regra que estava repetida nos controllers. Não muda contrato, dado nem fronteira. |
| Horário ocupado responde 409, com trava no profissional | `7be0a67` | Estrutural | Correção localizada num endpoint. |
| Remoção do canal de e-mail | `5b4aca3` | Estrutural | Apagou um arquivo que já não estava na cadeia de canais, sem efeito no sistema. A falta de motivo está registrada na [ADR-006](ADR-006-sms-pelo-twilio-como-canal-de-lembrete.md). |
| Scheduler em contêiner próprio | `d93c79b` | Evidente | Levou para o compose o papel que o cron tinha na VPS. O próprio arquivo explica o que ele faz, e ninguém precisa de um porquê para trabalhar com ele. O contêiner aparece no HLD e no C2. |
| Sentry para erros | `2bc64ae` | Estrutural | Integração de um ponto só, no `app/Exceptions/Handler.php`, que pode ser trocada sem tocar no domínio. O uso está no HLD. |
| Hospedagem na VPS, anexos em disco, sessão em arquivo e lembrete síncrono | `48fa4b5`, `33e9bfb`, `2187466`; `contexto/slack/arquitetura.md` (2019-06-03) | Estável | Pontos de partida do MVP, sem alternativa discutida ("por enquanto síncrono mesmo, são 3 clínicas"). Cada um é o contexto da ADR que o encerrou: [009](ADR-009-migracao-da-vps-para-a-aws.md), [010](ADR-010-anexos-no-s3-com-url-pre-assinada.md), [011](ADR-011-sessoes-no-redis.md) e [004](ADR-004-fila-no-redis-com-worker-dedicado.md). |
| API GraphQL e microsserviço de agenda | `fd9a487`; `docs/ARQUITETURA.md` (Próximos passos) | Estável | Eram planos de 2019, e nenhum commit os implementa: não chegaram a valer. As lacunas estão na [ADR-007](ADR-007-api-rest-com-versao-na-url.md) e na [ADR-002](ADR-002-monolito-laravel-com-blade.md). |

## Convenções

- Status: Proposed, Accepted, Rejected, Deprecated ou Superseded.
- Relações: supersedes, superseded by, amends, amended by, depends on e relates to. Substituição e emenda aparecem nas duas ADRs do par. Dependência aparece em quem depende.
- A data é a da decisão, sustentada por um commit ou rastro citado na própria ADR. Quando a decisão só aparece depois de tomada, a ADR explica qual data usou.
