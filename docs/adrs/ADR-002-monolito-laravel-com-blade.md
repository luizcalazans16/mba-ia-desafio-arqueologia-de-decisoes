# ADR-002: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Juliana Prado, Helena Duarte
- **Relações:** nenhuma substituição ou emenda

## Contexto e problema

A Horalis precisava pôr um MVP em produção para três clínicas parceiras em três meses, prazo que a CEO tratou como inegociável porque a primeira mensalidade começava em julho. O time técnico eram duas pessoas. As telas do MVP eram formulários e listagens, e um app para o paciente ficou fora do escopo.

## Opções consideradas

1. **Monólito em PHP com Laravel, com telas renderizadas no servidor em Blade** (escolhida).
2. **Back-end em Node com uma SPA em React.** Descartada na ata: ninguém do time tinha experiência real com a combinação, e o prazo não comportava a curva de aprendizado nem a manutenção de dois projetos (API e front).

## Decisão

Construir um monólito Laravel, com as telas em Blade e sem front-end separado. Os motivos registrados na ata são o domínio do time em PHP e Laravel, o prazo de três meses e a simplicidade das telas.

O repositório já apontava para isso um dia antes da reunião: `c5c258b` cria o projeto Laravel e `92b00f0` remove o front-end do esqueleto com a mensagem "vamos de blade puro", ambos de 2019-04-01. Esta ADR usa a data da ata, que é onde a alternativa e os motivos foram registrados.

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo.
- Quando o app do paciente surgiu, em 2021, a API foi construída no mesmo monólito, em `routes/api.php` ([ADR-007](ADR-007-api-rest-com-versao-na-url.md)).

### Negativas

- Não havia API: ao começar o app, em 2021, a Beatriz registrou que "hoje tudo é Blade", e a API precisou ser criada do zero.
- A ata já previa a limitação: o Rafael comentou que poderia fazer sentido rever a escolha se houvesse app ou um front mais rico.

## Needs Input

- O `docs/ARQUITETURA.md` previa "separar a agenda num microsserviço em 2020, quando o número de clínicas justificar". Isso não aconteceu: no HEAD a agenda continua no monólito. Nenhuma fonte diz se a ideia foi reavaliada e descartada ou apenas esquecida.

## Evidências

- Commits: `c5c258b` (projeto Laravel), `92b00f0` (remove o front-end do esqueleto), `5a498bb` (layout base do painel em Blade).
- Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `routes/web.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2), `contexto/slack/arquitetura.md` (2019-07-01 e 2021-02-17).
