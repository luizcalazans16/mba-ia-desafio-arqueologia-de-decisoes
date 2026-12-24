# ADR-007: API REST para o app, com a versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Beatriz Nogueira, Rafael Lima, Marcos Teixeira
- **Relações:**
  - depends on [ADR-002: Monólito Laravel com telas em Blade](ADR-002-monolito-laravel-com-blade.md)

## Contexto e problema

A primeira versão do app do paciente precisava ver horários livres, marcar, listar e cancelar agendamentos. Até então tudo era Blade. Um app publicado em loja não pode ser forçado a atualizar: haveria pacientes com a versão antiga instalada por meses, e o contrato não poderia quebrar.

## Opções consideradas

1. **REST com a versão na URL, `/api/v1`** (escolhida). Aparece no log, é fácil de rotear e, no app, é só a URL base.
2. **REST com a versão no header.** Levantada pelo Marcos como mais "correta". Preterida pela simplicidade da URL.
3. **GraphQL.** O `docs/ARQUITETURA.md` de 2019 previa um app "consumindo uma API GraphQL". A opção não aparece na conversa de 2021 (ver Divergências).

## Decisão

Criar uma API REST em `routes/api.php`, no mesmo monólito, com o prefixo `/api/v1`. Mudança que quebre o contrato vira `/api/v2`, e a v1 continua viva até as pessoas atualizarem.

A autenticação foi decidida na mesma conversa e está na [ADR-008](ADR-008-autenticacao-do-app-com-sanctum.md).

## Consequências

### Positivas

- O contrato se manteve: em 2023 o app 3.0 continuava na `/api/v1`, sem precisar de v2.
- A API foi ampliada sem mudar de versão, com paginação (`1cd87ff`), convênio (`bc6e413`) e reagendamento (`09c6423`).

### Negativas

- O time assume manter a versão antiga no ar enquanto houver app desatualizado. Esse custo foi aceito na própria proposta.

## Divergências entre as fontes

- **GraphQL ou REST.** O documento de 2019 anunciava GraphQL como próximo passo. A conversa de 2021 e o código são REST. **Adotados o Slack e o código:** o documento descrevia um plano, e não algo decidido ou feito.

## Needs Input

- Por que o GraphQL planejado em 2019 foi abandonado, e se chegou a ser reavaliado em 2021.

## Evidências

- Commits: `e75f608` (prefixo `v1` e login), `c1f87bc` (horários), `5d1b376` (agendamentos), `b267361` (cancelamento), `1cd87ff`, `bc6e413`, `09c6423`.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01).
