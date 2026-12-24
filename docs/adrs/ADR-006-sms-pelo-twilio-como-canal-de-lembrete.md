# ADR-006: SMS pelo Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte
- **Relações:**
  - amended by [ADR-015: WhatsApp como canal principal, com fallback para SMS](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)
  - depends on [ADR-005: Interface CanalLembrete](ADR-005-interface-de-canal-para-lembretes.md)

## Contexto e problema

Os lembretes só saíam por e-mail. Em março de 2020 a Helena conversou com seis clínicas, e todas disseram que o paciente não lê e-mail. A Odonto Vila Mariana mediu 22% de faltas em fevereiro.

## Opções consideradas

1. **Continuar no e-mail e melhorar texto e horário**, com um envio 24h antes e outro 2h antes (proposta do Marcos). Descartada: "o paciente não abre o e-mail, não é questão de horário".
2. **WhatsApp.** Muitas clínicas pediam, mas o acesso oficial era "bem burocrático" na época. Ficou para depois.
3. **SMS por um provedor externo, o Twilio** (escolhida). O Rafael citou a API simples e o número brasileiro.

## Decisão

Enviar os lembretes por SMS, pelo Twilio. Um só canal vale para todas as clínicas, configurado por variável de ambiente. A ideia de cada clínica escolher o seu foi levantada pela Juliana e adiada ("por enquanto simples").

A emenda de 2023 ([ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)) mudou o papel do SMS, de canal único para fallback. O Twilio continua em uso.

## Consequências

### Positivas

- Foi rápido: da conversa à produção nas primeiras clínicas, seis dias (2020-03-10 a 2020-03-16).
- Segue útil como fallback para quem não aceita WhatsApp ou quando ele falha.

### Negativas

- Custo por mensagem: em 2023 o Rafael descreveu o SMS como "caro por mensagem".
- Leitura menor: ainda segundo ele, o "paciente lê muito menos que whatsapp". No piloto de 2023, a taxa de faltas com SMS era de 18%.
- Dependência da disponibilidade do Twilio, que ficou instável em 2024-03-11 e travou jobs de lembrete.
- Telefones cadastrados sem DDD iam incompletos para o provedor, o que exigiu tratamento próprio (`13eb367`).

## Divergências entre as fontes

- **Alcance da entrada em produção.** O Marcos escreveu que o SMS foi ligado "nas 3 parceiras primeiro". No código da época (`8aad430`, `ecca671`) o canal é global, sem escolha por clínica. **Adotado o código** como descrição do mecanismo. Como o recorte por clínica foi feito fica em Needs Input.

## Needs Input

- Se outros provedores de SMS foram comparados. As fontes só citam o Twilio.
- Como o envio foi limitado às três parceiras na primeira semana.
- Por que o canal de e-mail, sem uso padrão desde `ecca671`, só foi removido em 2023-12-05 (`5b4aca3`). A mensagem do commit não explica e não há conversa sobre isso.

## Evidências

- Commits: `8aad430` (canal de SMS), `ecca671` (SMS vira o padrão), `13eb367` (telefone sem DDD), `5b4aca3` (remoção do e-mail).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16 e 2024-03-12), `contexto/slack/geral.md` (2023-09-12).
