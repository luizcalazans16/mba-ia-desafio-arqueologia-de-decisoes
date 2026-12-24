# HLD: Horalis

Retrato do sistema no commit `989d7cc` (2025-11-18), o último que altera código ou configuração. Tudo aqui foi conferido no código. O que vem só dos rastros, sobretudo a infraestrutura de produção, está indicado como tal.

O `docs/ARQUITETURA.md` descreve o sistema de 2019 e **não** serve como referência do estado atual. As decisões por trás deste desenho estão no [índice de ADRs](adrs/README.md), e os diagramas em [`docs/c4/`](c4/).

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. O sistema precisa:

- dar à recepção um painel web para agenda, pacientes, anexos e lista de espera;
- oferecer ao app do paciente uma API para ver horários, marcar, reagendar e cancelar;
- lembrar o paciente da consulta com até 24 horas de antecedência;
- atender centenas de clínicas na mesma instalação sem que uma veja os dados da outra. O Slack registra 900 clínicas ativas em fevereiro de 2025.

## 2. Arquitetura geral

A Horalis é um **monólito Laravel 10 em PHP 8.2**, com telas renderizadas no servidor em Blade ([ADR-002](adrs/ADR-002-monolito-laravel-com-blade.md)). Não há front-end separado nem build de JavaScript.

O mesmo código, na mesma imagem Docker, roda em três processos: a aplicação web, o worker de filas e o scheduler.

```mermaid
flowchart LR
    painel["Navegador da equipe"] -->|HTTP| nginx
    appmovel["App do paciente"] -->|HTTP, JSON| nginx
    nginx -->|FastCGI| app["app (PHP-FPM)"]
    app -->|SQL| pg[(PostgreSQL)]
    app -->|sessão, cache| redis[(Redis)]
    app -->|S3 API| s3[(Bucket S3)]
    painel -.->|URL pré-assinada| s3
    scheduler["scheduler"] -->|SQL| pg
    scheduler -->|enfileira jobs| redis
    worker["worker"] -->|consome jobs| redis
    worker -->|SQL| pg
    worker -->|HTTPS| meta["WhatsApp Cloud API"]
    worker -->|HTTPS| twilio["Twilio"]
```

**Produção, segundo os rastros:** AWS, com PostgreSQL no RDS, Redis no ElastiCache, anexos no S3 e duas instâncias da aplicação atrás de um balanceador ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)). A infraestrutura de produção não está neste repositório. O que ele traz é o `docker-compose.yml` do ambiente de desenvolvimento, que tem os mesmos papéis, com um simulador (`adobe/s3mock`) no lugar do S3.

## 3. Componentes

### Containers

| Container | Tecnologia | Papel |
|---|---|---|
| nginx | nginx 1.27 | Serve os arquivos de `public/` e repassa o resto ao PHP-FPM. Limita o corpo da requisição a 20 MB e usa gzip. |
| app | PHP 8.2 FPM, Laravel 10 | Painel em Blade e API `/api/v1`. |
| worker | o mesmo código, com `queue:work` | Processa as filas `notificacoes` e `default`, com 3 tentativas e timeout de 60 s ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md)). |
| scheduler | o mesmo código, com `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos, sem sobreposição. |
| postgres | PostgreSQL 16 | Banco único da aplicação ([ADR-001](adrs/ADR-001-postgresql-como-banco-relacional.md)). |
| redis | Redis 7 | Filas, cache e sessões ([ADR-004](adrs/ADR-004-fila-no-redis-com-worker-dedicado.md) e [ADR-011](adrs/ADR-011-sessoes-no-redis.md)). |
| s3 | Amazon S3 (`adobe/s3mock` em desenvolvimento) | Anexos dos agendamentos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)). |

### Módulos da aplicação

| Módulo | Onde | Responsabilidade |
|---|---|---|
| Painel | `app/Http/Controllers`, `resources/views` | Login, agenda, agendamentos, pacientes, anexos. Profissionais e lista de espera são só consulta. |
| API do app | `app/Http/Controllers/Api/V1` | Token, horários livres e agendamentos do paciente. |
| Multi-tenancy | `app/Tenancy`, `app/Http/Middleware/IdentificarTenant.php` | Define a clínica da requisição e filtra os models por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)). |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | Regra única de horários livres, conflitos, bloqueios e feriados, usada pelo painel e pela API. |
| Lembretes | `app/Lembretes`, `app/Jobs`, `app/Console/Commands/EnfileirarLembretes.php` | Seleção, enfileiramento e envio, com um canal por implementação ([ADR-005](adrs/ADR-005-interface-de-canal-para-lembretes.md)). |
| Eventos | `app/Events`, `app/Listeners` | Reações à mudança de status do agendamento ([ADR-014](adrs/ADR-014-evento-de-mudanca-de-status-do-agendamento.md)). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Gravação no S3 e URL temporária. |
| Criptografia | `app/Criptografia/HashCpf.php` e casts dos models | CPF e notas clínicas ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). |
| Comandos manuais | `app/Console/Commands` | `relatorios:faltas` (taxa de faltas por profissional) e `pacientes:criptografar` (converte dados anteriores à criptografia). |

## 4. Fluxo de requisição

### Painel

1. O navegador chama o nginx, que repassa ao PHP-FPM.
2. O grupo `web` recupera a sessão no Redis e valida o token CSRF. O middleware `auth` exige login.
3. O middleware `tenant` (`IdentificarTenant`) lê o `tenant_id` do usuário e define a clínica no `TenantContext`.
4. O controller usa os models. O `TenantScope` acrescenta o filtro por `tenant_id` a cada consulta.
5. A resposta é uma página Blade ou um redirecionamento.

### API do app

1. `POST /api/v1/auth/token` recebe e-mail, senha e o slug da clínica, e devolve um token.
2. Nas demais rotas, `auth:sanctum` encontra o paciente pelo token e o `tenant` define a clínica pelo dono dele.
3. Ao marcar, a API abre uma transação e trava a linha do profissional. Se o horário já foi ocupado, responde 409. Se está fora da agenda, 422.
4. Para reagendar, o app envia `reagendar_de`: o novo agendamento é criado e o anterior é cancelado na mesma transação.

### Lembrete

1. O scheduler roda `lembretes:enfileirar`. Para cada clínica, o comando calcula as próximas 24 horas **no fuso dela** e seleciona agendamentos `agendado` ou `confirmado` sem lembrete enviado.
2. Uma trava de uma hora no cache, por agendamento, evita enfileirar duas vezes. O job leva só o id do agendamento.
3. O worker reconfere o agendamento e chama a cadeia de canais: WhatsApp se o paciente aceitou; SMS se não aceitou ou se o envio falhou ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) e [ADR-006](adrs/ADR-006-sms-pelo-twilio-como-canal-de-lembrete.md)).
4. Com o envio aceito, grava `lembrete_enviado_em`. Se todos os canais falham, o job tenta de novo após 30 e 120 segundos.

### Anexo

O upload passa pela aplicação (até 10 MB; PDF, JPG, PNG ou TXT) e vai para o S3 em `tenants/<clínica>/agendamentos/<id>/`. No download, a aplicação confere a clínica e redireciona para uma URL válida por 10 minutos.

### Cancelamento

`Agendamento::alterarStatus()` grava o status e dispara `AgendamentoStatusAlterado`. Um listener registra a mudança no log. O outro marca como avisadas as entradas da lista de espera daquele dia, mas **não envia mensagem ao paciente**: só grava `avisado_em` e um registro de log.

## 5. Modelo de dados

Um único schema (`public`) para todas as clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "equipe"
    tenants ||--o{ profissionais : ""
    tenants ||--o{ servicos : ""
    tenants ||--o{ pacientes : ""
    profissionais ||--o{ disponibilidades : "faixas por dia da semana"
    profissionais |o--o{ bloqueios : "vazio = clínica inteira"
    pacientes ||--o{ agendamentos : ""
    profissionais ||--o{ agendamentos : ""
    servicos ||--o{ agendamentos : ""
    agendamentos ||--o{ anexos : ""
    pacientes ||--o{ lista_espera : ""
    pacientes ||--o{ personal_access_tokens : "tokens do app"
```

| Tabela | O que guarda | Observações |
|---|---|---|
| `tenants` | Clínicas | `slug` único e `timezone`. |
| `users` | Equipe da clínica | E-mail único no sistema todo. Papel admin, recepção ou profissional. |
| `profissionais`, `servicos` | Quem atende e o quê | A duração do serviço define o fim do agendamento. |
| `disponibilidades`, `bloqueios` | Quando se atende | Bloqueio sem profissional vale para a clínica inteira. |
| `pacientes` | Cadastro e acesso ao app | `cpf` criptografado, `cpf_hash` para busca, `aceita_whatsapp`. E-mail único por clínica. |
| `agendamentos` | Consultas | Status agendado, confirmado, cancelado, faltou ou realizado. `notas_clinicas` criptografado. |
| `anexos` | Metadados dos arquivos | O conteúdo fica no S3. |
| `lista_espera` | Quem quer encaixe | Por data desejada, com profissional e serviço opcionais. |
| `personal_access_tokens` | Tokens do Sanctum | Só o hash do token. |
| `failed_jobs` | Jobs que esgotaram as tentativas | |

`agendamentos.inicio` e `fim` são gravados sem fuso, no horário local da clínica. Comparações com "agora" precisam usar `Tenant::agora()`. A tabela `password_resets` existe no banco, mas nenhum fluxo a usa.

## 6. Interfaces públicas

### API do app, `/api/v1`

Contrato versionado na URL ([ADR-007](adrs/ADR-007-api-rest-com-versao-na-url.md)). Exceto a emissão do token, todas as rotas exigem `Authorization: Bearer <token>`. O limite é de 60 requisições por minuto.

| Método e rota | O que faz |
|---|---|
| `POST /api/v1/auth/token` | Recebe `email`, `senha`, `clinica` e `dispositivo` opcional. Devolve o token. |
| `GET /api/v1/horarios` | Horários livres, por `profissional_id`, `servico_id` e `data`. |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página. |
| `POST /api/v1/agendamentos` | Marca. Aceita `convenio` e `reagendar_de`. Responde 201, 409 ou 422. |
| `DELETE /api/v1/agendamentos/{id}` | Cancela. Responde 204. |

### Painel e operação

- Painel, com sessão: `/login`, `/agenda`, `/agendamentos/novo`, `/pacientes`, `/pacientes/busca`, `/profissionais`, `/lista-espera` e `/anexos/{id}` (`routes/web.php`).
- `GET /health`: responde `{"status":"ok"}`, sem autenticação.

### Sistemas externos

| Sistema | Uso | Protocolo |
|---|---|---|
| WhatsApp Cloud API (Meta) | Canal principal de lembrete | HTTPS, JSON com token |
| Twilio | SMS de fallback | HTTPS, formulário com autenticação básica |
| Sentry | Captura de erros | HTTPS, pelo SDK |

Não há envio de e-mail no sistema atual.

## 7. Escalabilidade

- **Aplicação sem estado local.** Sessão e cache ficam no Redis e anexos no S3, o que permite várias instâncias atrás do balanceador ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md) e [ADR-011](adrs/ADR-011-sessoes-no-redis.md)).
- **Envio fora da requisição.** Os lembretes vão para fila, e o número de workers pode crescer sem mexer na aplicação web.
- **Uma migration para todas as clínicas.** O tempo de deploy deixou de crescer com o número de clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).
- **Índices** em `tenant_id`, em `(profissional_id, inicio)`, em `cpf_hash` e em `(tenant_id, data_desejada)` da lista de espera.
- **Pontos que crescem com o volume:** o comando de lembretes percorre as clínicas uma a uma, e o formulário de novo agendamento carrega todos os pacientes da clínica (ver Riscos).

## 8. Segurança

- **Isolamento entre clínicas** na aplicação, por escopo global nos models ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)), com testes em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Dados sensíveis:** CPF e notas clínicas são criptografados na aplicação, e a busca por CPF usa HMAC-SHA256 com chave própria ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). Nome, telefone, e-mail, nascimento e convênio ficam em texto claro no banco.
- **Autenticação:** a equipe usa sessão, com e-mail e senha. O paciente usa token opaco do Sanctum ([ADR-008](adrs/ADR-008-autenticacao-do-app-com-sanctum.md)). As senhas são guardadas com hash.
- **Anexos:** o bucket é privado, segundo os rastros, e o acesso é por URL temporária ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)).
- **Proteções do framework:** CSRF no painel, validação de entrada nos controllers e limite de requisições na API.
- **Autorização por papel:** não existe. O papel do usuário é gravado e exibido, mas nenhuma rota o verifica.

## 9. Observabilidade

- **Erros:** exceções não tratadas vão para o Sentry (`app/Exceptions/Handler.php`). O rastreamento de desempenho vem desligado por padrão.
- **Logs:** por padrão, um arquivo local por instância (`config/logging.php`). O canal pode mudar por variável de ambiente, e o valor de produção não está nas fontes. Há registros próprios para mudança de status, lista de espera e falha de canal de lembrete.
- **Saúde:** `/health` confirma que o PHP responde, mas não testa banco, Redis nem S3.
- **Filas:** jobs que esgotam as tentativas ficam em `failed_jobs`. Não há painel, métrica nem alerta de fila no repositório.

## 10. Riscos

Problemas observados no estado atual. Nenhum foi corrigido, porque isso está fora do escopo deste trabalho.

### Segurança e privacidade

| Risco | Evidência | Efeito |
|---|---|---|
| O escopo de clínica falha aberto: sem clínica no contexto, não filtra nada. | `app/Tenancy/TenantScope.php` | Em comandos e jobs, o filtro depende de cada consulta. Uma consulta nova sem ele lê todas as clínicas. |
| `tenant_id` aceita nulo nas sete tabelas migradas em 2022. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` | Um registro criado sem contexto fica sem dono, e o banco não impede. |
| A aplicação deixou de confiar no balanceador. A `69b2887` definiu `$proxies = '*'`, e o upgrade para o Laravel 10 (`40d1dc9`) apagou o valor. | `app/Http/Middleware/TrustProxies.php` | Atrás de um balanceador, o IP visto é o dele. O limite da rota de token, que é por IP, passa a ser dividido por todos, e URLs podem sair como `http`. O efeito em produção depende da configuração de lá. |
| Tokens do app não expiram, cada login cria mais um sem apagar o anterior, e não há rota, tela ou comando para revogá-los. | `config/sanctum.php`, `routes/api.php`, `app/Http/Controllers/Api/V1/AuthController.php` | Um celular perdido mantém o acesso até alguém apagar a linha no banco. |
| Os papéis não são verificados. | `app/Models/User.php`, `routes/web.php` | Qualquer usuário da clínica lê notas clínicas e muda a agenda. |
| O login do painel não tem limite de tentativas. | `routes/web.php`, `app/Http/Controllers/Auth/LoginController.php` | Facilita força bruta de senha. |
| O canal de log grava telefone e texto do lembrete, e é o driver padrão. | `config/lembretes.php`, `app/Lembretes/Canais/LogCanal.php` | Se a variável de driver faltar em produção, o lembrete não sai, é marcado como enviado, e dados do paciente vão para o log. |

### Consistência

| Risco | Evidência | Efeito |
|---|---|---|
| O painel verifica conflito sem transação nem trava, ao contrário da API. | `app/Http/Controllers/AgendamentoController.php` | Dois agendamentos simultâneos podem ocupar o mesmo horário. |
| A unicidade do CPF na clínica só é verificada na aplicação. | `app/Http/Controllers/PacienteController.php` | Cadastros simultâneos podem duplicar um paciente. |
| O lembrete é marcado depois do envio, e qualquer erro no WhatsApp aciona o SMS. | `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/CanalComFallback.php` | Um timeout após o envio gera mensagem repetida. |
| Os feriados móveis cadastrados param em 2020. | `config/feriados.php` | A agenda oferece horários em feriados móveis dos anos seguintes. |

### Operação e escala

| Risco | Evidência | Efeito |
|---|---|---|
| Fila, cache e sessão dependem do mesmo Redis. | `config/queue.php`, `config/cache.php`, `config/session.php` | Uma queda derruba o login do painel e os lembretes juntos. |
| O formulário de agendamento carrega todos os pacientes da clínica. | `app/Http/Controllers/AgendamentoController.php` | A maior clínica tinha cerca de 30 mil pacientes em 2023, segundo o Slack. |
| Não há meio, no repositório, de criar clínica, profissional, serviço, disponibilidade, bloqueio ou entrada na lista de espera, fora do seed. O comando `tenants:criar` saiu na `827b1b7`. | `routes/web.php`, `app/Console/Commands` | O processo real é desconhecido. **Needs Input.** |
| O entrypoint roda migrations e seed a cada subida do PHP-FPM. | `docker/entrypoint.sh` | Se a mesma imagem for usada em produção com mais de uma instância, elas competem no deploy. |
| O `docs/ARQUITETURA.md` descreve schema por clínica, disco local, e-mail e VPS como atuais. | `docs/ARQUITETURA.md` | Pessoas e agentes de IA podem tomá-lo como vigente. |

### Lacunas entre rastros e código

- O Slack cita um PR de push notification para o app (2021-11-03). Não há código nem commit sobre isso.
- O aceite de WhatsApp pelo app foi prometido em 2023-09-12. A API não tem rota para isso.
