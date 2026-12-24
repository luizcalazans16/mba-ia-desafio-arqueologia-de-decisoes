# ADR-014: Evento de domínio para a mudança de status do agendamento

- **Status:** Accepted
- **Data:** 2022-10-04
- **Decisores:** Needs Input (o commit é do Marcos Teixeira)
- **Relações:** nenhuma sustentada pelas fontes

## Contexto e problema

Até outubro de 2022, o painel e a API mudavam o status do agendamento cada um por si, gravando o campo diretamente no model. O commit `8aad4ed` substituiu os dois pontos por um método único, `Agendamento::alterarStatus()`, que grava e dispara o evento `AgendamentoStatusAlterado`.

**Needs Input:** o problema que levou a isso. Nenhuma ata, e-mail ou conversa menciona o evento, nem antes nem depois.

## Opções consideradas

1. **Evento com listeners** (escolhida).
2. **Needs Input:** as fontes não registram alternativas. O que existia antes era a gravação direta do status em cada controller.

## Decisão

Toda mudança de status passa por `Agendamento::alterarStatus()`, que dispara `AgendamentoStatusAlterado`. O que precisa reagir à mudança é um listener registrado no `EventServiceProvider`.

O primeiro listener, dois dias depois, registra a mudança no log (`9c5c3ab`). O segundo veio em 2023-11-14 e marca como avisados os registros da lista de espera quando um agendamento é cancelado (`3f24942`).

## Consequências

Observadas no código; nenhuma fonte comenta os efeitos.

### Positivas

- O segundo listener entrou sem alterar nenhum controller: `3f24942` cria o listener e o registra no provider.
- O painel, o cancelamento e o reagendamento pelo app reagem da mesma forma, porque usam o mesmo método.

### Negativas

- Os listeners são síncronos (nenhum implementa `ShouldQueue`), então rodam dentro da requisição. No reagendamento pelo app, rodam também dentro da transação do banco.
- O evento só dispara por `alterarStatus()`. Gravar o status por outro caminho não avisa ninguém.

## Needs Input

- O motivo da mudança e as alternativas avaliadas.
- Se o registro em log tinha um objetivo específico, como auditoria.

## Evidências

- Commits: `8aad4ed` (evento e método), `9c5c3ab` (listener de log), `3f24942` (listener da lista de espera).
- Arquivos: `app/Events/AgendamentoStatusAlterado.php`, `app/Models/Agendamento.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`, `app/Providers/EventServiceProvider.php`.
- Rastros: nenhum. Procurados em `contexto/slack/arquitetura.md`, `contexto/slack/geral.md` e nas atas.
