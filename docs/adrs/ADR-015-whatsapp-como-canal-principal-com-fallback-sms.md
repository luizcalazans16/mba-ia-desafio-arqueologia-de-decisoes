# ADR-015: WhatsApp como canal principal de lembrete, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:**
  - amends [ADR-006: SMS pelo Twilio como canal de lembrete](ADR-006-sms-pelo-twilio-como-canal-de-lembrete.md)
  - depends on [ADR-005: Interface CanalLembrete](ADR-005-interface-de-canal-para-lembretes.md)

## Contexto e problema

As clínicas pediam lembrete por WhatsApp desde 2020. Naquele ano o acesso oficial foi considerado burocrático, e o SMS foi adotado ([ADR-006](ADR-006-sms-pelo-twilio-como-canal-de-lembrete.md)). Em 2023 o SMS funcionava, mas era caro por mensagem e pouco lido.

## Opções consideradas

1. **Ficar só no SMS**, já que funcionava (pergunta do Thiago). Descartada: "o SMS é o 18% do piloto", caro por mensagem e menos lido.
2. **WhatsApp por um BSP (intermediário).** Dois foram avaliados e descartados: cobram por mensagem além do que a Meta já cobra, e seriam "mais um intermediário guardando dado de paciente".
3. **WhatsApp direto na Cloud API da Meta, com SMS de fallback** (escolhida). Ficou simples: um template aprovado e uma chamada HTTP por lembrete.

## Decisão

O lembrete tenta primeiro o WhatsApp, pela Cloud API da Meta. Sem aceite do paciente (`aceita_whatsapp`), ou se o envio falhar, sai por SMS. A cadeia vale para todas as clínicas.

Isto emenda a [ADR-006](ADR-006-sms-pelo-twilio-como-canal-de-lembrete.md): o SMS pelo Twilio continua, mas deixa de ser o canal único.

## Consequências

### Positivas

- No piloto com 40 clínicas, as faltas caíram de 18% para 11%.
- Entrou como mais uma implementação da interface de 2020 ([ADR-005](ADR-005-interface-de-canal-para-lembretes.md)), quase sem mudar o job.

### Negativas

- Depende do aceite de cada paciente, que nasce desligado (`e1dc55f`). Quem não aceitou continua no SMS.
- A mensagem depende de um template aprovado pela Meta.
- São dois provedores externos para manter, Meta e Twilio.

## Divergências entre as fontes

- **Quando o WhatsApp começou a funcionar.** O anúncio cita um piloto em julho e agosto de 2023. No repositório, o canal só aparece em 2023-09-05 (`174d1ba`), o aceite em 2023-09-06 (`e1dc55f`) e a cadeia às 16h de 2023-09-12 (`16d93d2`), seis horas depois do anúncio. **Adotada a data do anúncio** para a decisão, que o código do mesmo dia confirma. Os números do piloto só existem no Slack.

## Needs Input

- Como o piloto rodou antes de o canal existir na `main`, e como foi limitado a 40 clínicas, já que o código não tem escolha de canal por clínica.
- Quais BSPs foram avaliados.
- Se o aceite pelo app, prometido "na próxima versão", foi feito. A API no HEAD não tem rota para isso.

## Evidências

- Commits: `174d1ba` (canal), `e1dc55f` (aceite do paciente), `16d93d2` (cadeia com fallback), `0e38e8f` (testes).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
