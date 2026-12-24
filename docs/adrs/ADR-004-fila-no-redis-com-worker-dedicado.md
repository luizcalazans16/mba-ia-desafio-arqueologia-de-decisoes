# ADR-004: Lembretes em fila no Redis, com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:**
  - relates to [ADR-005: Interface CanalLembrete](ADR-005-interface-de-canal-para-lembretes.md)
  - relates to [ADR-009: Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto e problema

Desde o MVP, o comando `lembretes:enviar` rodava pelo cron a cada 10 minutos e mandava os e-mails de forma síncrona (`2187466`). Em 2020-02-10 uma execução levou 14 minutos. A seguinte começou antes de a anterior acabar, as duas pegaram os mesmos agendamentos, e pacientes receberam o lembrete duas ou três vezes.

## Opções consideradas

1. **Só `withoutOverlapping` no agendamento.** Resolve a duplicação, mas não o tempo: a execução seguinte é pulada e os lembretes atrasam. Entrou junto com a fila, não no lugar dela.
2. **Fila com o driver `database`.** Mais fácil, sem serviço novo. Descartada porque o polling e o lock na tabela de jobs pesariam no Postgres, já apertado na VPS, e porque não estava claro em qual schema a tabela ficaria.
3. **Amazon SQS.** Descartada porque a empresa não estava na AWS. O Rafael não quis abrir conta "só pra ter fila" e registrou: "se um dia a gente for pra lá a gente revê".
4. **Redis com worker dedicado** (escolhida).

## Decisão

Separar a seleção do envio. O comando vira `lembretes:enfileirar`, que só seleciona o que deve sair e despacha um job por lembrete. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes`, no Redis, e um worker próprio o processa. Uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes.

## Consequências

### Positivas

- O comando passou de 14 minutos para 3 segundos, e no dia seguinte ao deploy não havia nova reclamação de duplicidade.
- No incidente de 2022-04-12, os jobs ficaram no Redis e puderam ser reprocessados.
- O Redis já existente serviu depois para as sessões ([ADR-011](ADR-011-sessoes-no-redis.md)).

### Negativas

- A operação ganhou duas peças: o Redis e o worker (`e4cf1d5`).
- A fila trouxe os próprios modos de falha. Em 2024-03-11, com o Twilio instável, o worker matava o job antes do timeout dele, o job voltava para a fila e alguns SMS saíram repetidos. Os tempos foram ajustados em `83763e2`.

## Divergências entre as fontes

- **Como o worker rodava na VPS.** O Slack fala em "container `worker`, com supervisor". O repositório tinha uma configuração do supervisor que executava o `queue:work` direto na VPS (`e4cf1d5`), e o contêiner aparece só no compose de desenvolvimento. **Adotado o repositório** para o detalhe de implantação. A decisão de ter um worker dedicado é a mesma nas duas fontes.
- **Quando a trava entrou.** A trava por agendamento foi combinada em 2020-02-12, junto com a fila. No código ela só aparece em 2020-02-27 (`8142e75`), dez dias depois de a fila entrar no ar. **Adotado o código** para a data. O fim das reclamações foi relatado em 2020-02-18, antes desse commit, e nenhuma fonte diz se a trava já rodava em produção.

## Needs Input

- A empresa foi para a AWS em 2021, e a condição para rever o SQS se cumpriu. O HEAD continua com Redis. Nenhuma fonte diz se a revisão aconteceu.

## Evidências

- Commits: `2187466` (envio síncrono original), `e4cf1d5` (Redis e worker), `2fb26b9` (job), `d79772d` (comando novo e `withoutOverlapping`), `6252025` (tabela de jobs falhos), `8142e75` (trava no cache), `83763e2` (tempos dos jobs).
- Arquivos: `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf` (removido do HEAD).
- Rastros: `contexto/slack/arquitetura.md` (2019-06-03, 2020-02-11 a 2020-02-18, 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`.
