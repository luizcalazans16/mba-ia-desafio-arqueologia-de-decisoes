# ADR-001: PostgreSQL como banco relacional

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO)
- **Relações:** nenhuma substituição ou emenda

## Contexto e problema

O MVP precisava guardar agenda, pacientes e agendamentos de várias clínicas. O banco já veio escolhido no primeiro commit do repositório: o `config/database.php` usa `pgsql` como conexão padrão e o `docker-compose.yml` sobe um `postgres:11` (`c5c258b`, 2019-04-01).

No dia seguinte, a ata do kickoff registra o banco como fato consumado, e não como item discutido: "Banco: Postgres (o Rafael já deixou configurado)".

## Opções consideradas

1. **PostgreSQL** (escolhida).
2. **Needs Input:** nenhuma fonte diz se outro banco foi avaliado. A ata compara alternativas para a stack e para o isolamento entre clínicas, mas não para o banco.

## Decisão

Usar PostgreSQL como único banco relacional da aplicação.

**Needs Input:** o motivo. Nenhum commit, ata, e-mail ou mensagem explica por que Postgres. O recurso de schemas foi usado logo depois pela [ADR-003](ADR-003-isolamento-por-schema-de-clinica.md), mas nenhuma fonte diz que ele pesou na escolha.

## Consequências

### Positivas

- O recurso de schemas do Postgres viabilizou o primeiro modelo de isolamento, com troca de `search_path` por requisição (`7a4da6a`).
- O banco atravessou a troca de modelo de multi-tenancy ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)) e a ida para a AWS, onde virou RDS ([ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)), sem ser substituído. No compose, passou da versão 11 para a 13 (`ea99585`), a 15 (`3962b4f`) e a 16 (`c83bd4a`).

### Negativas

- Na VPS, o banco disputava recursos: em 2020-02-12 o Rafael escreveu que ele "já fica apertado na VPS de tarde", e isso pesou contra a fila em banco ([ADR-004](ADR-004-fila-no-redis-com-worker-dedicado.md)).
- Há SQL específico do Postgres no código, como o `ilike` da busca de pacientes e o `ALTER COLUMN ... TYPE` de uma migration. Trocar de banco exigiria reescrever esses pontos.

## Needs Input

- Por que Postgres, e que outros bancos foram considerados, se algum foi. Quem poderia responder: Rafael Lima, que saiu em 2024-06-28.

## Evidências

- Commits: `c5c258b` (projeto inicial, já com Postgres), `7a4da6a`, `ea99585`, `3962b4f`, `c83bd4a`.
- Arquivos: `config/database.php`, `docker-compose.yml`, `app/Http/Controllers/PacienteController.php`, `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `contexto/slack/arquitetura.md` (2020-02-12).
