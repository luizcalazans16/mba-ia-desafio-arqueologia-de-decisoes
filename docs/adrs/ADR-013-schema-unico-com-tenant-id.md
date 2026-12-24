# ADR-013: Schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003: Isolamento por um schema de banco por clínica](ADR-003-isolamento-por-schema-de-clinica.md)
  - depends on [ADR-012: Criptografia por campo de CPF e notas clínicas](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)
  - relates to [ADR-008: Autenticação do app com tokens opacos do Sanctum](ADR-008-autenticacao-do-app-com-sanctum.md)

## Contexto e problema

Em 2022-04-12 uma migration levou cerca de 5h30 para passar por 380 schemas, e clínicas ficaram com erro 500 até a vez delas. O postmortem pediu a revisão do modelo de multi-tenancy. A reunião fixou dois problemas a resolver: o tempo de migration cresce com o número de clínicas, e todo deploy passa por um estado misto.

## Opções consideradas

1. **Manter um schema por clínica e migrar em paralelo.** Num protótipo, o tempo cairia de 5h30 para cerca de 50 minutos. Descartada: só reduz o tempo; ele continua crescendo com o número de clínicas, e o estado misto continua.
2. **Um banco por clínica.** Descartada: piora a migração e complica custo e conexões.
3. **Schema único com Row Level Security do Postgres.** Descartada por dois motivos. Com conexões reaproveitadas, uma requisição poderia herdar a variável de sessão da anterior e ver dados de outra clínica. E ninguém do time dominava RLS.
4. **Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida).

## Decisão

Todas as tabelas de clínica ficam no schema `public`, com `tenant_id`. A trait `BelongsToTenant` aplica um escopo global que filtra por clínica e preenche o campo na criação. Um middleware identifica a clínica pelo usuário logado ou pelo dono do token. O `tenants:migrate` deixa de existir.

A migração só poderia começar com a criptografia por campo em produção ([ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). Os dados foram copiados num sábado, 2022-06-25, com as contagens batendo em todas as tabelas.

## Consequências

### Positivas

- A migration roda uma vez só, qualquer que seja o número de clínicas, e o deploy deixa de ter estado misto.
- Menos conexões e metadados, com a possibilidade de uma instância de RDS menor. A ata registra isso como efeito colateral, e não como motivo.

### Negativas

- A separação física deixou de existir. Uma consulta que fuja do escopo global pode trazer dados de outra clínica. As mitigações combinadas foram testes de isolamento (`f61f605`) e revisão obrigatória de `withoutGlobalScopes` e `DB::table`.
- A reescrita do comando de lembretes introduziu um erro de fuso: por mais de quatro meses os lembretes saíram três horas adiantados, até `81c9949`.
- Os pacientes precisaram entrar de novo no app, porque os tokens não foram copiados (`f60eb60`).

## Divergências entre as fontes

- **O motivo: deploy ou economia.** Em 2023-10-17 a Helena escreveu no #geral que "a unificação do banco foi pra economizar no RDS", e o Thiago respondeu que a conta "caiu bastante depois disso". A ata de 2022-05-20 diz o contrário, de forma explícita: a economia "não foi motivo da escolha", e o Rafael pediu para não vender a mudança como economia. **Adotada a ata:** foi escrita no dia da decisão, por quem participou, e bate com o postmortem que originou a reunião. A Helena não estava na reunião e escreveu 17 meses depois. A resposta do Thiago confirma o efeito, não o motivo.
- **Como os jobs carregam a clínica.** A ata diz que os jobs levariam o `tenant_id` no payload. O código fez o oposto: `827b1b7` retirou o `tenantId` do job, que hoje recebe só o id do agendamento e chega à clínica por ele. **Adotado o código.**

## Needs Input

- Se tirar o `tenant_id` do payload dos jobs foi uma escolha consciente. O commit não explica, e não há conversa sobre isso.

## Evidências

- Commits: `396964c` (escopo global), `e75b0d0` (middleware), `08fab1a` (tabelas com `tenant_id`), `f60eb60` (cópia dos dados), `f61f605` (testes de isolamento), `827b1b7` (remove o modelo antigo), `9356b12` (clínica pelo token), `d7a7363` (remove os comandos de migração), `81c9949` (correção do fuso).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-06-27), `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
