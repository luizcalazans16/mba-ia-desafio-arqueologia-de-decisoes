# Arqueologia de decisões: Horalis

Reconstrução das decisões arquiteturais da Horalis, um SaaS de agendamento para clínicas no ar desde 2019, e retrato da arquitetura de hoje. Tudo foi tirado do código, do histórico do git e de rastros incompletos. O que as fontes não respondem está marcado como **Needs Input**, e não preenchido.

O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/adrs/README.md`](docs/adrs/README.md): linha do tempo das 15 ADRs, grafo de relações e candidatos descartados.
2. [ADR-003](docs/adrs/ADR-003-isolamento-por-schema-de-clinica.md), [ADR-012](docs/adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md) e [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md): a maior virada do sistema, com substituição, dependência e fontes que divergem.
3. [ADR-001](docs/adrs/ADR-001-postgresql-como-banco-relacional.md), [ADR-009](docs/adrs/ADR-009-migracao-da-vps-para-a-aws.md) e [ADR-014](docs/adrs/ADR-014-evento-de-mudanca-de-status-do-agendamento.md): decisões cujo motivo se perdeu.
4. [`docs/HLD.md`](docs/HLD.md): o sistema como está hoje. Os riscos ficam na seção 10.
5. [`docs/c4/`](docs/c4/): [contexto](docs/c4/horalis-c1.puml), [containers](docs/c4/horalis-c2.puml) e [componentes](docs/c4/horalis-c3.puml), em PlantUML.

O `docs/ARQUITETURA.md` é de 2019. Vale como fonte histórica, não como descrição do sistema atual.

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Claude Code (modelo Claude Opus 5.6) | Leu as fontes, cruzou rastros com diffs, redigiu os documentos e escreveu os scripts de conferência. |
| git | Fonte de prova: `git log`, `git show` e `git log -S` para datar o que mudou. |
| Script de conferência em Python, escrito pela IA | Testou hashes, caminhos, datas, links, relações e citações contra as fontes. Não faz parte da entrega. |
| PlantUML 1.2026.10 | Compilou e renderizou os três níveis do C4. |
| Parser do Mermaid | Validou os diagramas do índice e do HLD. |

Os plugins do curso não foram usados. O formato pedido aqui difere do que o gerador de ADRs produz, e o gerador de C4 parte de um FDD, que este repositório não tem.

## Como o trabalho foi organizado

1. **Rastros primeiro.** O `contexto/LEIA-ME.md`, as atas, o e-mail, os dois canais do Slack, o documento de 2019 e o postmortem foram lidos por inteiro. Eles dão os porquês.
2. **Histórico completo.** Os 163 commits foram listados em ordem, e os diffs dos commits candidatos a decisão foram abertos. Eles dão o que mudou e quando.
3. **Código no HEAD.** Models, controllers, comandos, jobs, configuração, migrations e compose. É a única fonte aceita para dizer como o sistema está hoje.
4. **Cruzamento.** Cada afirmação dos rastros sobre uma decisão foi comparada com o código da época. Daqui saíram as seções de divergência.
5. **Triagem pelos 3 Es.** O que não era estrutural, evidente e estável foi para a lista de descartados do índice, com o motivo.
6. **Escrita**, nesta ordem: ADRs, índice, HLD, C4 e este README. A conferência rodou depois de cada etapa.

## Prompts

A sessão começou com o enunciado do desafio colado por inteiro. Os prompts abaixo não foram mensagens separadas: eles condensam, para reuso, as regras seguidas nas fases em que a IA mais tende a inventar, e foram redigidos com a própria IA.

**Reconstruir uma decisão**

```text
Reconstrua a decisão <X> como ADR no formato MADR.
Regras:
- Todo motivo, alternativa ou consequência precisa de uma fonte: mensagem com data,
  ata, e-mail, postmortem ou diff de commit. Diga qual.
- Se nenhuma fonte responde, escreva "Needs Input" e diga o que falta saber.
  Não ofereça o motivo mais provável, nem como hipótese.
- Sintoma anterior não é causa. Só ligue os dois se uma fonte ligar.
- Consequência vista só no código deve ser apresentada como observação.
- A data é a da decisão, e tem de coincidir com um commit ou rastro citado.
- Se duas fontes discordam, registre as duas, diga qual adotou e por quê.
```

**Procurar contradições entre o que se disse e o que se fez**

```text
Para cada decisão, compare o que os rastros dizem com o código no commit da época,
não com o HEAD. Procure:
- detalhe combinado em reunião que o código fez de outro jeito;
- datas em que o rastro anuncia algo que ainda não existia na main;
- motivo repetido depois, de memória, por quem não participou da decisão;
- configuração que um commit criou e outro, sem relação, desfez.
Liste cada caso com o hash e o arquivo que o provam.
```

**Conferir a redação**

```text
Extraia dos documentos todo hash, caminho, data, link e trecho entre aspas.
Reprove: hash que não seja ancestral do último commit do base; caminho que nunca
existiu no histórico; data sem commit ou rastro citado na mesma ADR; citação que não
apareça literalmente nas fontes; relação sem par; seta do grafo sem metadado.
Depois releia cada frase que afirma causa e pergunte de onde ela saiu.
```

## Erros da IA e como foram pegos

| O que a IA escreveu | O que denunciou | Correção |
|---|---|---|
| **ADR-009:** com a ida para a AWS, o banco "ganhou" criptografia de disco e "passou a ser possível" ter várias instâncias. | O e-mail da DPO (`contexto/emails/2022-05-03-dpo-criptografia.md`) só diz que a criptografia está ativa em 2022. Nenhuma fonte diz como era na VPS nem que antes não era possível. | O texto passou a relatar só o que se sabe: a criptografia está ativa, e a segunda instância entrou em agosto de 2021. |
| **ADR-006:** telefones sem DDD "falhavam" no SMS. | O diff de `13eb367` mostra que o número era montado com `+55` e sem o DDD. Nenhuma fonte descreve o resultado do envio. | O texto agora diz que o número ia incompleto para o provedor. |
| **C3:** scheduler e worker numa fronteira só, chamando os models de dentro da aplicação web. O arquivo compilava sem erro. | O diagrama renderizado, comparado com o `docker-compose.yml`: são três processos separados, e nenhum chama o outro. | Uma fronteira para cada processo, com acesso direto ao PostgreSQL. |
| **HLD:** o painel e o app falariam HTTPS com o nginx. | O `docker/nginx/default.conf` só escuta na porta 80, e nenhuma fonte diz onde o TLS termina em produção. | O protocolo desse trecho passou a HTTP, no HLD e no C4. |

O padrão se repete: a IA raramente inventou um fato inteiro. Ela completou uma frase verdadeira com uma causa ou um detalhe plausível.

## Achados que os rastros não contam

- O upgrade para o Laravel 10 (`40d1dc9`) apagou, sem aviso, a configuração de proxy confiável criada para o balanceador em `69b2887`. Está nos riscos do HLD.
- A ata de 2022 diz que os jobs levariam o `tenant_id`. O código fez o contrário (`827b1b7`). Está na ADR-013.
- O piloto do WhatsApp é de julho e agosto de 2023, mas o canal só aparece na `main` em setembro (`174d1ba`). Está na ADR-015.

## Limites conhecidos

- A aplicação não foi executada. As afirmações sobre o comportamento vêm da leitura do código.
- O `.env.example` não foi lido: as regras da ferramenta bloqueiam arquivos `.env*`. Onde um valor depende do ambiente, o HLD diz isso.
- A infraestrutura de produção só é conhecida pelos rastros.
