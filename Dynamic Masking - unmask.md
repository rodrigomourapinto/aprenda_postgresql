# Mascaramento dinâmico no PostgreSQL

O mascaramento dinâmico oculta dados sensíveis para papéis de banco de dados marcados como `MASKED`. As consultas feitas por esses papéis recebem valores mascarados; outros papéis continuam vendo os dados originais.

## Diagrama


```mermaid
flowchart LR
    owner["Proprietário do banco"]
    normal["Usuário normal"]
    db[("Banco PostgreSQL")]
    masked["Usuário mascarado"]

    owner -->|Define as regras de mascaramento| db
    normal -->|Leitura e escrita| db
    masked -->|Consulta e leitura mascarada| db
```

## Exemplo

Considere uma tabela com dados de uma pessoa:

```sql
CREATE TABLE people (
    id        TEXT,
    firstname TEXT,
    lastname  TEXT,
    phone     TEXT
);

INSERT INTO people VALUES ('T1', 'Sarah', 'Conor', '0609110911');
```

Uma consulta feita por um papel comum retorna os valores originais:

```text
 id | firstname | lastname | phone
----+-----------+----------+------------
 T1 | Sarah     | Conor    | 0609110911
```

### 1. Ative o mecanismo de mascaramento dinâmico

```sql
CREATE EXTENSION IF NOT EXISTS anon CASCADE;
ALTER DATABASE foo SET anon.transparent_dynamic_masking TO true;
```

### 2. Defina as regras de mascaramento

Neste exemplo, o sobrenome é substituído por um sobrenome fictício e o telefone é exibido parcialmente:

```sql
SECURITY LABEL FOR anon ON COLUMN people.lastname
IS 'MASKED WITH FUNCTION anon.dummy_last_name()';

SECURITY LABEL FOR anon ON COLUMN people.phone
IS 'MASKED WITH FUNCTION anon.partial(phone, 2, $$******$$, 2)';
```

### 3. Crie um usuário mascarado com acesso de leitura

```sql
CREATE ROLE skynet LOGIN;
SECURITY LABEL FOR anon ON ROLE skynet IS 'MASKED';
GRANT pg_read_all_data TO skynet;
```

Para uma política de acesso mais restrita, conceda permissões diretamente ao esquema e às tabelas necessárias. Por exemplo:

```sql
GRANT USAGE ON SCHEMA public TO skynet;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO skynet;
```

Papéis mascarados devem receber apenas as permissões necessárias para leitura; não devem poder inserir, atualizar ou excluir dados.

### 4. Consulte os dados como o usuário mascarado

```text
=# \c - skynet
=> SELECT * FROM people;
 id | firstname | lastname  | phone
----+-----------+-----------+------------
 T1 | Sarah     | Stranahan | 06******11
```

O resultado exato depende das funções de mascaramento configuradas.

## Princípios e observações

- Papéis mascarados não devem ter permissão para inserir, atualizar ou excluir dados.
- As regras podem ser aplicadas a tabelas em vários esquemas.
- Colunas geradas são respeitadas.
- Políticas de segurança por linha (*Row-Level Security*, ou `RLS`) também podem ser aplicadas a um papel mascarado.
- Uma regra de mascaramento pode afetar a integridade dos dados. Por exemplo, mascarar com `NULL` uma coluna que tem uma restrição `UNIQUE` pode gerar resultados que não atendem às expectativas da aplicação. Cabe a você decidir quais garantias de integridade os usuários mascarados precisam.

## Colunas geradas

Por padrão, colunas geradas são recalculadas usando os valores já mascarados de suas colunas de origem. Para retornar o valor original armazenado de uma coluna gerada, marque-a como `NOT MASKED` na política ativa:

```sql
SECURITY LABEL FOR anon ON COLUMN users.email_hash IS 'NOT MASKED';
```

Assim, `email_hash` permanece inalterado enquanto `email` continua sendo mascarado dinamicamente. Remover o rótulo restaura o recálculo a partir dos valores mascarados.

## Limitações

Papéis mascarados não podem:

- usar `EXPLAIN`;
- definir `SECURITY LABEL`;
- usar planos em cache preparados por outro papel;
- ler views definidas como `SECURITY INVOKER`.

## Como remover o mascaramento de um papel

Remova o rótulo de segurança do papel:

```sql
SECURITY LABEL FOR anon ON ROLE bob IS NULL;
```

## Mascaramento dinâmico transparente e instruções preparadas

O mascaramento dinâmico transparente reescreve uma consulta durante a análise feita pelo PostgreSQL. Instruções preparadas (`PREPARE`), funções PL/pgSQL e outros planos em cache são analisados uma vez e reutilizados; por isso, a decisão de mascaramento precisa ser reavaliada quando o contexto puder mudar.

Para garantir isso, a extensão marca cada consulta analisada para o papel atual, de forma semelhante ao mecanismo de segurança por linha do PostgreSQL. Um plano em cache é analisado novamente quando:

- o papel atual muda, por exemplo com `SET ROLE`; assim, um plano preparado por um papel sem mascaramento não é reutilizado por um papel mascarado;
- uma regra de mascaramento é criada, alterada ou removida;
- um papel é marcado como mascarado ou deixa de ser mascarado por meio de `SECURITY LABEL`.

Dessa forma, instruções preparadas e funções PL/pgSQL se comportam como consultas comuns quando executadas por um usuário mascarado. A contrapartida é que o plano de execução pode precisar ser gerado novamente quando o papel muda na sessão ou quando as regras são alteradas. O impacto costuma ser pequeno, mas aplicações que alternam de papel com frequência e dependem muito de instruções preparadas podem perceber uma redução de desempenho.

## Fonte

- [Documentação oficial: Dynamic Masking](https://postgresql-anonymizer.readthedocs.io/en/latest/dynamic_masking/)
- [Imagem original do diagrama](https://postgresql-anonymizer.readthedocs.io/en/latest/images/anon-Dynamic.drawio.png)
