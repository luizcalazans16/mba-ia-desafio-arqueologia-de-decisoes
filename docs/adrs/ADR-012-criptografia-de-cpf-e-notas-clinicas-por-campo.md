# ADR-012: Criptografia por campo de CPF e notas clínicas

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO)
- **Relações:**
  - relates to [ADR-013: Schema único com tenant_id e escopo global](ADR-013-schema-unico-com-tenant-id.md), que depende desta

## Contexto e problema

Depois do incidente de 2022-04-12, o time avaliava juntar os dados de todas as clínicas numa base só. A DPO respondeu à consulta em 2022-05-03: a LGPD não proíbe, mas a proteção que vinha da separação se perderia. Uma consulta mal escrita, ou alguém com acesso ao banco, veria CPF e notas clínicas em texto claro.

## Opções consideradas

1. **Contar com a criptografia em repouso do RDS.** Já estava ativa. A DPO a considerou insuficiente: ela protege contra o roubo do disco ou do backup, não contra acesso pela aplicação ou por consultas.
2. **Criptografar junto com a unificação, ou depois dela.** A DPO não recomendou.
3. **Criptografar campo a campo na aplicação, antes de unificar, com um hash com chave para a busca por CPF** (escolhida).

## Decisão

Gravar `cpf` e `notas_clinicas` criptografados pela aplicação, com o cast `encrypted` do Laravel. Guardar ao lado do CPF um `cpf_hash`, calculado com HMAC-SHA256 e chave própria, para que a recepção continue buscando por CPF. Só depois disso mexer na estrutura do banco. O Rafael aceitou a orientação por e-mail em 2022-05-04.

## Consequências

### Positivas

- Quem lê a tabela diretamente vê CPF e notas ilegíveis.
- A busca por CPF continuou funcionando, agora pelo hash (`98ff77d`).
- Cumpriu a condição para a unificação dos schemas ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)).

### Negativas

- O CPF criptografado não pode ser pesquisado diretamente. Toda busca passa pelo hash e exige o número completo.
- Há um segredo a mais para guardar fora do banco: a chave do hash, além da chave de criptografia.
- Os dados existentes precisaram ser convertidos por um comando (`1896d92`).

## Needs Input

- Se a conversão dos dados antigos terminou em todos os schemas. A ata de 2022-05-20 deixou a confirmação para 2022-05-27, e nenhuma fonte a registra. O que se sabe é que a unificação aconteceu em 2022-06-25.
- Como as chaves são guardadas e trocadas em produção. O repositório só mostra que vêm do ambiente.
- Se o relatório de impacto (RIPD) foi atualizado, como a DPO pediu.

## Evidências

- Commits: `1be1d22` (casts), `98ff77d` (hash e busca), `1896d92` (conversão), `0b019de` (testes).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `config/app.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/slack/arquitetura.md` (2022-06-27).
