# ADR-003: Isolamento por um schema de banco por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Juliana Prado, Helena Duarte
- **Relações:**
  - superseded by [ADR-013: Schema único com tenant_id e escopo global](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-001: PostgreSQL como banco relacional](ADR-001-postgresql-como-banco-relacional.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema por clínica no mesmo banco** (escolhida). Uma consulta esquecida não enxerga outra clínica.
2. **Banco único com uma coluna `clinica_id` em cada tabela.** Descartada pelo risco de vazamento: basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Cada clínica ganha o schema `clinica_<slug>`, com as mesmas tabelas. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão a cada requisição. O schema `public` guarda só o que é comum: `tenants` e `users`.

A implementação veio em `3b304c1` (tabela `tenants`), `7a4da6a` (middleware e migrations separadas), `797ec44` (comando `tenants:migrate`) e `47031f4` (comando `tenants:criar`).

## Consequências

### Positivas

- O isolamento não dependia de lembrar do filtro: a separação era do banco. A DPO descreveu isso em 2022 como uma proteção que vinha "de graça" pela separação.

### Negativas

- As migrations precisavam rodar em cada schema, em sequência. Em 2022-04-12, com 380 clínicas, uma migration levou cerca de 5h30.
- Durante o deploy havia um estado misto: clínicas com o schema ainda não migrado receberam erro 500 no painel e no app, e cerca de 300 lembretes não saíram.
- Toda peça nova precisava responder em qual schema ficaria. A dúvida apareceu com a tabela da fila (2020-02-12) e com a de tokens do app (2021-02-18).

## Divergências entre as fontes

- **De quem veio a escolha por schemas.** O `docs/ARQUITETURA.md` diz que o isolamento por schema "foi a orientação do advogado". A ata diz que o advogado pediu o isolamento mais forte que fosse viável e registra o schema por clínica como decisão da reunião, com alternativa avaliada. **Adotada a ata:** foi escrita no dia por quem participou, enquanto o documento é um resumo escrito mais de dois meses depois.
- **Ordem da migration no incidente de 2022.** O postmortem diz que os schemas eram percorridos em ordem alfabética do slug. No código em vigor naquele dia (`bc6e413`), o comando ordena por `id`. **Adotado o código.** Isso não muda a causa do incidente.

## Evidências

- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4`, `bc6e413` (migration do incidente), `827b1b7` (remoção do modelo).
- Arquivos (removidos do HEAD, presentes no histórico): `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2020-02-12 e 2021-02-18).
