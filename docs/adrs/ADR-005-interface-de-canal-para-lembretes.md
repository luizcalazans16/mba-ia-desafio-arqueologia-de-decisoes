# ADR-005: Interface CanalLembrete entre o job e os provedores de mensagem

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima
- **Relações:**
  - relates to [ADR-004: Lembretes em fila no Redis, com worker dedicado](ADR-004-fila-no-redis-com-worker-dedicado.md)

## Contexto e problema

O job de lembrete mandava e-mail diretamente. Na conversa que decidiu adotar SMS ([ADR-006](ADR-006-sms-pelo-twilio-como-canal-de-lembrete.md)), a Helena avisou que um dia haveria WhatsApp e pediu: "deixa preparado". Era preciso trocar ou somar canais sem reescrever o job.

## Opções consideradas

1. **O job chama o Twilio diretamente.** Descartada pelo Rafael na mesma conversa.
2. **Uma interface `CanalLembrete`, com uma implementação por canal** (escolhida). "Quando vier whatsapp é só mais uma."

## Decisão

O job depende só da interface `CanalLembrete`, com o método `enviar($paciente, $mensagem)`. Cada canal é uma implementação, e o contêiner de dependências do Laravel escolhe qual entregar ao job. O e-mail virou a primeira implementação (`850b301`), e o SMS a segunda (`8aad430`).

## Consequências

### Positivas

- O WhatsApp entrou em 2023 "como mais uma implementação do `CanalLembrete`", e "quase não mexemos no job" ([ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)). A Juliana resumiu: "a interface de 2020 se pagou".
- Um canal de log, usado em desenvolvimento, entrou pela mesma interface (`8e6ba6a`).
- O canal de e-mail foi removido em 2023 apagando um único arquivo (`5b4aca3`).

### Negativas

- A interface de 2020 não bastou para o fallback: em `16d93d2` ela ganhou o método `aceita()`, e todas as implementações precisaram mudar.
- Todos os canais recebem o mesmo texto pronto. No WhatsApp, a mensagem inteira vai como um único parâmetro do template (`app/Lembretes/Canais/WhatsAppCloud.php`).

As duas consequências negativas foram observadas no código. As conversas da época não registram nenhuma.

## Evidências

- Commits: `850b301` (interface e canal de e-mail), `8aad430` (SMS), `8e6ba6a` (canal de log), `174d1ba` (WhatsApp), `16d93d2` (`aceita()` e cadeia de canais), `5b4aca3` (remoção do e-mail).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Providers/AppServiceProvider.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
