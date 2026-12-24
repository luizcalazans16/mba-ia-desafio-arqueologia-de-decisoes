# ADR-008: Autenticação do app com tokens opacos do Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-007: API REST para o app, com a versão na URL](ADR-007-api-rest-com-versao-na-url.md)
  - relates to [ADR-013: Schema único com tenant_id e escopo global](ADR-013-schema-unico-com-tenant-id.md)

## Contexto e problema

A API do app precisava autenticar pacientes, que até então não acessavam o sistema. A Juliana levantou o requisito que pesou na escolha: se o paciente perde o celular ou a clínica o bloqueia, é preciso conseguir derrubar o acesso.

## Opções consideradas

1. **JWT com `tymon/jwt-auth`** (proposta inicial da Beatriz, que já o tinha usado). Um token sem estado é difícil de revogar. Exigiria uma blacklist no cache ou tokens curtos com refresh, e o Rafael objetou: "aí a gente reinventa sessão em cima de jwt".
2. **Laravel Sanctum, com token opaco guardado no banco** (escolhida). Revogar é apagar a linha. É oficial do Laravel, uma dependência de terceiro a menos.

## Decisão

Usar o Sanctum, com um token por dispositivo.

No dia seguinte definiu-se como isso conviveria com os schemas por clínica: a tabela de tokens ficaria no schema da clínica, e o app mandaria o slug no login e no header `X-Clinica`. Esse arranjo acabou com a unificação dos schemas ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)). Desde `9356b12`, a clínica vem do dono do token, e o header deixou de ser usado.

## Consequências

### Positivas

- A revogação é possível apagando o token no banco, sem mecanismo extra.
- O pacote é mantido pelo próprio Laravel: uma dependência de terceiro a menos em relação ao JWT.

### Negativas

- O token no schema da clínica obrigou o app a informar a clínica em toda requisição, até 2022.
- Na unificação dos schemas os tokens não foram copiados: o comando avisava que os pacientes precisariam entrar de novo (`f60eb60`).

## Divergências entre as fontes

- **Um token por dispositivo.** O Slack fecha a decisão com "Sanctum com um token por dispositivo". O código, desde a primeira versão (`e75f608`), cria um token a cada login e não apaga o anterior. O nome do dispositivo é opcional e serve só de rótulo. **Adotado o Slack** para o que foi decidido, e o código para o que existe: um mesmo aparelho pode acumular tokens válidos.

## Needs Input

- Quem revoga um token na prática. O motivo da escolha foi a revogação, mas o repositório não tem rota, tela nem comando que apague tokens. As fontes não dizem se isso é feito direto no banco.

## Evidências

- Commits: `4381c6b` (instala o Sanctum), `e75f608` (login por token e `X-Clinica`), `f60eb60` (aviso sobre os tokens), `9356b12` (clínica pelo dono do token).
- Arquivos: `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `config/sanctum.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (removido do HEAD).
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
