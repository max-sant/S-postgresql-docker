
# Configurando Docker

## 1. Estrutura da pasta do projeto

Crie um diretório dedicado para o ambiente de banco de dados e acesse-o pelo terminal:

```bash
mkdir -p ~/projetos/pg-docker
cd ~/projetos/pg-docker

```

---

## 2. Criar o arquivo `docker-compose.yml`

Crie o arquivo `docker-compose.yml` dentro da pasta do projeto com a configuração do serviço `postgres`, persistência em volume e verificação de saúde (*healthcheck*):

```yaml
services:
  postgres:
    image: postgres:16
    container_name: pg-estudos
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: troque_esta_senha
      POSTGRES_DB: estudos_db
      TZ: America/Sao_Paulo
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d estudos_db"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  pgdata:

```

> **Atenção:** o volume nomeado `pgdata` guarda os arquivos físicos do banco em `/var/lib/postgresql/data`. Enquanto você não rodar `docker compose down -v`, seus bancos, tabelas e dados permanecem salvos mesmo se o contêiner for parado ou recriado.

### Configurando variável de ambiente

É possível e altamente recomendado utilizar variáveis de ambiente no `docker-compose.yml`. Isso evita deixar senhas, portas ou nomes de bancos fixos no arquivo de configuração e facilita reutilizar o mesmo projeto em diferentes máquinas ou ambientes.

Por padrão, o **Docker Compose** lê automaticamente um arquivo chamado `.env` localizado na mesma pasta do `docker-compose.yml` e substitui expressões como `${NOME_DA_VARIAVEL}` durante a execução.

---

#### 1. Estrutura recomendada de pastas e arquivos

Organize o diretório do projeto separando a configuração do Compose, os valores locais (`.env`), o modelo de exemplo (`.env.example`) e o `.gitignore`:

```text
pg-docker/
├── .env              # Valores reais locais (NÃO versionar no Git)
├── .env.example      # Modelo com nomes das variáveis (versionar no Git)
├── .gitignore        # Garante que o .env não vá para o repositório
└── docker-compose.yml

```

---

#### 2. Criar o `.env.example` e o `.env`

##### Arquivo `.env.example` (seguro para ir ao GitHub como referência)

```env
POSTGRES_IMAGE=postgres:16
POSTGRES_CONTAINER_NAME=pg-estudos
POSTGRES_USER=postgres
POSTGRES_PASSWORD=altere_para_uma_senha_segura
POSTGRES_DB=estudos_db
POSTGRES_PORT=5432
TZ=America/Sao_Paulo
PG_VOLUME_NAME=pgdata

```

##### Arquivo `.env` (copie o exemplo e preencha os valores locais)

```bash
cp .env.example .env

```

Em seguida, edite o `.env` com seus valores reais (ex.: senha local e porta desejada).

---

#### 3. Configurar o `.gitignore`

Para não expor senhas ou configurações locais no GitHub, adicione `.env` ao `.gitignore`:

```gitignore
.env

```

---

#### 4. Usar as variáveis no `docker-compose.yml`

No `docker-compose.yml`, referencie as variáveis com `${VARIAVEL}` e, se quiser, defina valores padrão com `${VARIAVEL:-padrao}` caso alguma variável não esteja definida:

```yaml
services:
  postgres:
    image: ${POSTGRES_IMAGE:-postgres:16}
    container_name: ${POSTGRES_CONTAINER_NAME:-pg-estudos}
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      TZ: ${TZ:-America/Sao_Paulo}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - ${PG_VOLUME_NAME:-pgdata}:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  pgdata:
    name: ${PG_VOLUME_NAME:-pgdata}

```

---

#### 5. Validar e subir o ambiente com `.env`

Antes de subir os contêineres, você pode conferir como o Compose resolveu todas as variáveis:

```bash
# Mostra o YAML final com as variáveis já substituídas
docker compose config

# Sobe o ambiente usando o .env da pasta atual
docker compose up -d

```

> **Observação importante:** o PostgreSQL só aplica `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB` na **primeira inicialização** de um volume vazio. Se você alterar esses valores no `.env` depois de já ter criado o volume, será preciso recriar o volume (ou alterar usuário/senha diretamente via `psql`) para que surtam efeito.

---

## 3. Subir o serviço e verificar o status

Na mesma pasta do `docker-compose.yml`, inicie o contêiner em segundo plano e acompanhe a inicialização:

```bash
# Sobe o contêiner em background
docker compose up -d

# Verifica status e saúde (healthy)
docker compose ps

# Acompanha os logs do PostgreSQL
docker compose logs -f postgres

```

*Verificação:* nos logs, o PostgreSQL deve indicar que o sistema de banco de dados está pronto para aceitar conexões (*database system is ready to accept connections*). Pressione `Ctrl + C` para sair do acompanhamento de logs.

---

## 4. Conectar ao PostgreSQL

### Via terminal dentro do contêiner (`psql`)

```bash
docker compose exec postgres psql -U postgres -d estudos_db

```

Dentro do `psql`, você pode testar comandos básicos e sair com `\q`:

```sql
\l
SELECT version();
\q

```

### Via cliente externo ou aplicação (ex.: DBeaver, pgAdmin, Python/SQLAlchemy)

* **Host:** `localhost` (ou `127.0.0.1`)
* **Porta:** `5432`
* **Banco (`Database`):** `estudos_db`
* **Usuário (`Username`):** `postgres`
* **Senha (`Password`):** a senha definida em `POSTGRES_PASSWORD`

---

## 5. Alternativa rápida com `docker run` (sem Compose)

Caso queira subir um contêiner avulso rapidamente sem criar arquivo `docker-compose.yml`:

```bash
docker volume create pgdata_avulso

docker run -d \
  --name pg-rapido \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=troque_esta_senha \
  -e POSTGRES_DB=estudos_db \
  -p 5432:5432 \
  -v pgdata_avulso:/var/lib/postgresql/data \
  postgres:16

```

---

## 6. Parar, reiniciar e remover o ambiente

```bash
# Para os contêineres mantendo os dados no volume
docker compose stop

# Inicia novamente os contêineres existentes
docker compose start

# Remove contêiner e rede, mantendo o volume 'pgdata'
docker compose down

# CUIDADO: remove contêiner, rede E o volume 'pgdata' (apaga todos os dados do banco)
docker compose down -v

```

# Sequência de Estudos

A sequência mais prática e didática para aprender esses subconjuntos do SQL é: DQL → DML → DDL → TCL → DCL (ou DDL → DML → DQL se você quiser criar sua própria base antes de consultar, mas começar consultando dados prontos costuma acelerar o entendimento inicial).


1. DQL (*Data Query Language*) — Consultas

- Comandos: `SELECT` (com `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`).
- Por que começar aqui: É o que você mais usará no dia a dia (em sistemas, relatórios e análise de dados) e dá feedback imediato sem risco de estragar dados.

2. DML (*Data Manipulation Language*) — Manipulação de dados

- Comandos: `INSERT`, `UPDATE`, `DELETE`.
- Por que vem em seguida: Após saber ler os dados, você aprende a inserir novos registros, atualizar informações e apagar linhas.

3. DDL (Data Definition Language) — Estrutura do banco

- Comandos: `CREATE`, `ALTER`, `DROP`, `TRUNCATE` (e restrições como `PRIMARY KEY`, `FOREIGN KEY`).
- Por que vem depois: Com a lógica de dados clara, você cria e modela bancos, tabelas, colunas e relacionamentos.

4. TCL (*Transaction Control Language*) — Controle de transações

- Comandos: `BEGIN/START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`.
- Por que vem agora: Essencial para entender atomicidade e segurança em operações críticas (como `UPDATE` e `DELETE`), permitindo desfazer erros (`ROLLBACK`) ou confirmar alterações (`COMMIT`).

5. DCL (*Data Control Language*) — Controle de acesso

- Comandos: `GRANT`, `REVOKE`, `DENY`.
- Por que fica por último: É mais voltado para administração de banco de dados (DBA) e segurança de usuários/perfis em ambientes multiusuário ou de produção.

# Laboratório Prático Exaustivo: Consulta a Dados (DQL) no PostgreSQL

Este guia prático permite exercitar e comprovar manualmente no terminal (`psql`) do contêiner Docker do PostgreSQL todos os conceitos de **DQL (`SELECT`)** abordados no estudo teórico.

---

## 1. Uso de Ferramentas Visuais (Referência Rápida)

O foco deste laboratório é a execução e conferência manual no terminal `psql` do Docker, mas você também pode reproduzir e inspecionar as consultas em ferramentas visuais como **DBeaver**, **pgAdmin** ou extensões de banco no **VS Code**:

* **Conexão:** Conecte-se ao PostgreSQL rodando no Docker (`localhost`, porta `5432` ou a configurada no seu `.env`, usuário, senha e banco de estudos).
* **Replicação de consultas:** Abra um novo *SQL Editor* / *Query Tool*, cole os blocos de `SELECT` deste roteiro e execute (`Ctrl + Enter` no DBeaver ou `F5` no pgAdmin) para comparar o plano/resultado visual com a saída tabular do `psql`.
* **Inspeção de estrutura:** Use o navegador de objetos (*Schemas > Tables / Views*) para conferir nomes de colunas, tipos de dados e constraints antes de montar junções ou filtros.

---

## 2. Preparação do Ambiente no Terminal (`psql` via Docker)

### 2.1. Entrar no terminal `psql` do contêiner PostgreSQL

```bash
# Substitua <servico_postgres>, <usuario> e <banco> conforme seu docker-compose.yml
docker compose exec postgres psql -U postgres -d estudos_db
```

### 2.2. Comandos úteis do `psql` durante os testes

| Comando `psql` | Finalidade durante o laboratório |
| :--- | :--- |
| `\dt dql_lab.*` | Lista as tabelas criadas no schema `dql_lab` |
| `\d dql_lab.professor` | Mostra colunas, tipos e restrições da tabela `professor` |
| `\pset pager off` | Desativa a paginação automática para saídas longas no terminal |
| `\timing` | Mostra o tempo de execução de cada consulta SQL |
| `\q` | Encerra a sessão do `psql` |

---

## 3. Carga de Dados de Teste (DDL + DML para o Laboratório)

Execute o script abaixo no `psql` para criar o schema `dql_lab` e popular as tabelas `professor`, `auxiliar` e `venda` com cenários reais: valores `NULL`, duplicidades, empates de idade, departamentos sem auxiliares, auxiliares sem professores e vendas por mês/vendedor.

```sql
CREATE SCHEMA IF NOT EXISTS dql_lab;
SET search_path TO dql_lab, public;

DROP TABLE IF EXISTS venda;
DROP TABLE IF EXISTS auxiliar;
DROP TABLE IF EXISTS professor;

CREATE TABLE professor (
    cpf VARCHAR(14) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60),
    idade INT,
    salario NUMERIC(10, 2)
);

CREATE TABLE auxiliar (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    departamento VARCHAR(60),
    turno VARCHAR(20)
);

CREATE TABLE venda (
    id INT PRIMARY KEY,
    mes VARCHAR(20) NOT NULL,
    vendedor VARCHAR(80) NOT NULL,
    valor_venda NUMERIC(10, 2) NOT NULL
);

INSERT INTO professor (cpf, nome, departamento, idade, salario) VALUES
    ('111.111.111-11', 'Ana Paula', 'Matemática', 42, 8500.00),
    ('222.222.222-22', 'Alex Souza', 'Matemática', 29, 6200.00),
    ('333.333.333-33', 'Bruno Lima', 'História', 51, 9100.00),
    ('444.444.444-44', 'Carla Dias', 'Computação', 35, 7800.00),
    ('555.555.555-55', 'Diego Reis', 'Matemática', 51, 8900.00),
    ('666.666.666-66', 'Elena Rocha', NULL, 27, 5400.00),
    ('777.777.777-77', 'Fábio Melo', 'Física', NULL, 7000.00);

INSERT INTO auxiliar (id, nome, departamento, turno) VALUES
    (1, 'Lucas Alves', 'Matemática', 'Manhã'),
    (2, 'Marina Costa', 'Matemática', 'Tarde'),
    (3, 'Pedro Nunes', 'Computação', 'Noite'),
    (4, 'Sofia Pires', 'Letras', 'Manhã'),
    (5, 'Tiago Vaz', NULL, 'Tarde');

INSERT INTO venda (id, mes, vendedor, valor_venda) VALUES
    (1, 'Janeiro', 'Ana Paula', 1200.00),
    (2, 'Janeiro', 'Ana Paula', 1800.00),
    (3, 'Janeiro', 'Bruno Lima', 900.00),
    (4, 'Fevereiro', 'Ana Paula', 2500.00),
    (5, 'Fevereiro', 'Bruno Lima', 1500.00),
    (6, 'Fevereiro', 'Bruno Lima', 2100.00);
```

**Verificação da carga inicial:**

```sql
SELECT 'professor' AS tabela, COUNT(*) AS total_linhas FROM professor
UNION ALL
SELECT 'auxiliar', COUNT(*) FROM auxiliar
UNION ALL
SELECT 'venda', COUNT(*) FROM venda;
```
*Comprovação manual:* Deve retornar `professor = 7`, `auxiliar = 5` e `venda = 6`.

---

## 4. Ordem Lógica de Execução de uma Consulta SQL

Antes de testar cada cláusula, lembre-se de como o SGBD avalia logicamente um `SELECT`:

1. **`FROM` / `JOIN`** — Define as tabelas de origem e executa junções/produtos cartesianos.
2. **`WHERE`** — Filtra linhas individuais antes de agrupar (`NULL` ou `FALSE` são descartados; apenas `TRUE` passa).
3. **`GROUP BY` + Funções de Agregação** — Agrupa os registros e calcula `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, etc.
4. **`HAVING`** — Filtra os grupos já agregados.
5. **`SELECT` / `DISTINCT`** — Projeta colunas/expressões, aplica aliases e remove duplicatas se houver `DISTINCT`.
6. **`ORDER BY`** — Ordena o resultado final.
7. **`LIMIT` / `OFFSET` / `FETCH`** — Restringe a quantidade de linhas retornadas.

---

## 5. Passo a Passo Prático e Verificações Manuais

### Etapa 1: Projeção (`SELECT`), Curinga (`*`) e Operadores de Comparação

```sql
-- 1.1. Todas as colunas e todas as linhas
SELECT * FROM professor;

-- 1.2. Projeção de colunas específicas com filtro de igualdade
SELECT cpf, nome FROM professor WHERE departamento = 'Matemática';

-- 1.3. Operadores de comparação sobre idade (<, >, <=, >=, =, <>)
SELECT cpf, nome, idade FROM professor WHERE idade < 35;
SELECT cpf, nome, idade FROM professor WHERE idade > 35;
SELECT cpf, nome, idade FROM professor WHERE idade <= 35;
SELECT cpf, nome, idade FROM professor WHERE idade >= 35;
SELECT cpf, nome, idade FROM professor WHERE idade = 51;
SELECT cpf, nome, idade FROM professor WHERE idade <> 51;
```

**Verificação manual:**
* Confira na consulta `idade = 51` que retornam **dois** professores (`Bruno Lima` e `Diego Reis`).
* Confira na consulta `idade <> 51` que `Fábio Melo` (`idade` igual a `NULL`) **não** aparece, pois `NULL <> 51` resulta em `UNKNOWN`.

---

### Etapa 2: Multiconjuntos (`Bags`), `DISTINCT` e `UNION` vs. `UNION ALL`

```sql
-- 2.1. Comportamento de multiconjunto (bag): repetição de valores de departamento
SELECT departamento FROM professor;

-- 2.2. Eliminando duplicatas com DISTINCT
SELECT DISTINCT departamento FROM professor;

-- 2.3. Contagem total vs. contagem de valores distintos
SELECT
    COUNT(*) AS total_linhas,
    COUNT(departamento) AS departamentos_nao_nulos,
    COUNT(DISTINCT departamento) AS departamentos_distintos_nao_nulos
FROM professor;

-- 2.4. UNION / UNION DISTINCT (remove duplicatas entre conjuntos)
SELECT departamento FROM professor WHERE departamento IS NOT NULL
UNION
SELECT departamento FROM auxiliar WHERE departamento IS NOT NULL;

-- 2.5. UNION ALL (mantém todas as linhas, incluindo duplicatas — mais rápido)
SELECT departamento FROM professor WHERE departamento IS NOT NULL
UNION ALL
SELECT departamento FROM auxiliar WHERE departamento IS NOT NULL;
```

**Verificação manual:**
* Compare a quantidade de linhas de `UNION` vs. `UNION ALL`: `UNION ALL` retorna mais linhas porque preserva repetições dentro de cada consulta e entre as duas tabelas.

---

### Etapa 3: Lógica de 3 Valores (`TRUE`, `FALSE`, `UNKNOWN`) e `NULL`

```sql
-- 3.1. Armadilha clássica: comparar com = NULL não retorna linhas (resultado é UNKNOWN)
SELECT cpf, nome, departamento FROM professor WHERE departamento = NULL;

-- 3.2. Forma correta de buscar ausências de valor: IS NULL e IS NOT NULL
SELECT cpf, nome, departamento FROM professor WHERE departamento IS NULL;
SELECT cpf, nome, departamento FROM professor WHERE departamento IS NOT NULL;

-- 3.3. Comparação segura de nulidade com IS NOT DISTINCT FROM (PostgreSQL / SQL padrão)
SELECT cpf, nome, departamento
FROM professor
WHERE departamento IS NOT DISTINCT FROM NULL;

-- 3.4. Armadilha do NOT IN quando a lista contém NULL
-- Em SQL, x NOT IN (a, NULL) equivale a (x <> a) AND (x <> NULL) -> nunca resulta em TRUE!
SELECT nome, departamento
FROM professor
WHERE departamento NOT IN ('Matemática', NULL);

-- 3.5. Forma segura com NOT IN filtrando NULL explicitamente
SELECT nome, departamento
FROM professor
WHERE departamento IS NOT NULL
  AND departamento NOT IN ('Matemática', 'História');
```

**Verificação manual:**
* Na consulta `3.1` (`WHERE departamento = NULL`), o resultado vem vazio (0 linhas).
* Na consulta `3.2` (`WHERE departamento IS NULL`), retorna `Elena Rocha`.
* Na consulta `3.4` (`NOT IN ('Matemática', NULL)`), o resultado vem vazio mesmo existindo professores em `História` e `Computação` — comprove isso comparando com a consulta `3.5`.

---

### Etapa 4: Predicados Compostos (`AND`, `OR`), `BETWEEN` e `LIKE` / `ILIKE`

```sql
-- 4.1. Conectivos AND e OR
SELECT nome, departamento, idade
FROM professor
WHERE departamento = 'Matemática' AND idade >= 40;

SELECT nome, departamento, idade
FROM professor
WHERE departamento = 'História' OR departamento = 'Computação';

-- 4.2. Precedência: AND é avaliado antes de OR (use parênteses para deixar explícito)
SELECT nome, departamento, idade
FROM professor
WHERE departamento = 'Matemática' AND (idade < 35 OR idade >= 50);

-- 4.3. BETWEEN (limites inclusivos para números, datas e textos)
SELECT nome, idade
FROM professor
WHERE idade BETWEEN 30 AND 50;

SELECT nome
FROM professor
WHERE nome BETWEEN 'A' AND 'D';

-- 4.4. LIKE (% = zero ou mais caracteres; _ = exatamente um caractere)
SELECT nome FROM professor WHERE nome LIKE 'A%';       -- começa com A
SELECT nome FROM professor WHERE nome LIKE '%a';       -- termina com a
SELECT nome FROM professor WHERE nome LIKE '%i%';      -- contém 'i' em qualquer posição
SELECT nome FROM professor WHERE nome LIKE '___';      -- exatamente 3 caracteres (ex.: 'Ana')
SELECT nome FROM professor WHERE nome NOT LIKE 'A%';   -- não começa com A

-- 4.5. ILIKE no PostgreSQL (busca textual ignorando maiúsculas/minúsculas)
SELECT nome FROM professor WHERE nome ILIKE 'ana%';
```

**Verificação manual:**
* Confira em `idade BETWEEN 30 AND 50` que os limites `30` e `50` são inclusivos (`35` entra; `29` e `51` não entram).
* Confira que `nome LIKE '___'` retorna apenas `Ana Paula`? Não: `nome LIKE '___'` testa a string inteira `'Ana Paula'` (9 caracteres), então não retorna `'Ana Paula'` — comprove o resultado vazio para strings com mais de 3 caracteres.

---

### Etapa 5: Múltiplas Tabelas no `FROM`, Ambiguidade, `ALIAS` e `CROSS JOIN`

```sql
-- 5.1. Produto cartesiano explícito com CROSS JOIN (7 professores x 5 auxiliares = 35 linhas)
SELECT COUNT(*) AS total_combinacoes
FROM professor
CROSS JOIN auxiliar;

-- 5.2. Qualificação de colunas e aliases (AS) para evitar ambiguidade de nomes ('nome', 'departamento')
SELECT
    p.nome AS nome_professor,
    p.departamento AS dept_professor,
    a.nome AS nome_auxiliar,
    a.departamento AS dept_auxiliar
FROM professor AS p
CROSS JOIN auxiliar AS a;

-- 5.3. Junção implícita (WHERE) equivalente a INNER JOIN (pares no mesmo departamento)
SELECT
    p.nome AS nome_professor,
    a.nome AS nome_auxiliar,
    p.departamento
FROM professor AS p
CROSS JOIN auxiliar AS a
WHERE p.departamento = a.departamento;
```

**Verificação manual:**
* A consulta `5.1` deve retornar `35` combinações (`7 * 5`).
* A consulta `5.3` deve retornar apenas os pares onde `p.departamento` e `a.departamento` coincidem (e não são `NULL`), como `Ana Paula` / `Alex Souza` / `Diego Reis` com `Lucas Alves` / `Marina Costa` em `Matemática`, e `Carla Dias` com `Pedro Nunes` em `Computação`.

---

### Etapa 6: Ordenação (`ORDER BY`) e Limitação/Paginação (`LIMIT`, `OFFSET`, `FETCH`)

```sql
-- 6.1. Ordenação padrão (ASC implícito) e explícita (DESC)
SELECT nome, idade FROM professor ORDER BY nome;
SELECT nome, idade FROM professor ORDER BY nome ASC;
SELECT nome, idade FROM professor ORDER BY nome DESC;

-- 6.2. Ordenação composta (múltiplas colunas e desempate)
-- Atenção: DESC se aplica apenas à coluna imediatamente anterior
SELECT nome, departamento, idade
FROM professor
ORDER BY departamento ASC, idade DESC;

-- 6.3. Ordenação posicional (2 = segunda coluna do SELECT, 1 = primeira coluna do SELECT)
SELECT nome, departamento
FROM professor
ORDER BY 2 ASC, 1 ASC;

-- 6.4. Top 3 mais velhos (com LIMIT e DESC)
SELECT nome, idade, departamento
FROM professor
WHERE idade IS NOT NULL
ORDER BY idade DESC, nome ASC
LIMIT 3;

-- 6.5. Paginação no PostgreSQL: pular os 2 primeiros e pegar os 3 seguintes
SELECT nome, departamento
FROM professor
ORDER BY nome ASC
LIMIT 3 OFFSET 2;

-- 6.6. Sintaxe padrão ANSI SQL (também suportada no PostgreSQL)
SELECT nome, departamento
FROM professor
ORDER BY nome ASC
FETCH FIRST 3 ROWS ONLY;
```

**Verificação manual:**
* Compare `LIMIT 3 OFFSET 2` com a listagem completa ordenada por `nome ASC`: você verá que as linhas 1 e 2 foram ignoradas e as linhas 3, 4 e 5 foram exibidas.

---

### Etapa 7: Tipos de `JOIN` (`INNER`, `NATURAL`, `LEFT`, `RIGHT`, `FULL`)

```sql
-- 7.1. INNER JOIN: apenas linhas com correspondência em ambas as tabelas
SELECT
    p.nome AS professor,
    a.nome AS auxiliar,
    p.departamento
FROM professor p
INNER JOIN auxiliar a
    ON p.departamento = a.departamento;

-- 7.2. NATURAL JOIN: cruza automaticamente colunas com mesmo nome ('departamento')
-- Cuidado: em tabelas reais, se houver outras colunas com mesmo nome, o resultado muda silenciosamente
SELECT *
FROM professor
NATURAL JOIN auxiliar;

-- 7.3. LEFT JOIN: mantém TODOS os professores (mesmo sem auxiliar ou com departamento NULL)
SELECT
    p.nome AS professor,
    p.departamento AS dept_prof,
    a.nome AS auxiliar,
    a.turno
FROM professor p
LEFT JOIN auxiliar a
    ON p.departamento = a.departamento
ORDER BY p.nome;

-- 7.4. RIGHT JOIN: mantém TODOS os auxiliares (mesmo sem professor ou com departamento NULL)
SELECT
    p.nome AS professor,
    a.nome AS auxiliar,
    a.departamento AS dept_aux
FROM professor p
RIGHT JOIN auxiliar a
    ON p.departamento = a.departamento
ORDER BY a.nome;

-- 7.5. FULL JOIN: mantém todos os professores E todos os auxiliares, com ou sem correspondência
SELECT
    p.nome AS professor,
    p.departamento AS dept_prof,
    a.nome AS auxiliar,
    a.departamento AS dept_aux
FROM professor p
FULL JOIN auxiliar a
    ON p.departamento = a.departamento
ORDER BY p.nome, a.nome;
```

**Verificação manual:**
* No `LEFT JOIN` (`7.3`), `Bruno Lima` (História), `Elena Rocha` (NULL) e `Fábio Melo` (Física) aparecem com `auxiliar = NULL`.
* No `RIGHT JOIN` (`7.4`), `Sofia Pires` (Letras) e `Tiago Vaz` (NULL) aparecem com `professor = NULL`.
* No `FULL JOIN` (`7.5`), todos esses casos aparecem na mesma consulta.

---

### Etapa 8: Funções de Agregação, `GROUP BY` e `HAVING`

```sql
-- 8.1. Agregações escalares sobre toda a tabela professor
SELECT
    COUNT(*) AS total_professores,
    COUNT(idade) AS com_idade_preenchida,
    MIN(idade) AS menor_idade,
    MAX(idade) AS maior_idade,
    ROUND(AVG(idade), 2) AS media_idade,
    SUM(salario) AS folha_salarial_total,
    ROUND(STDDEV(salario), 2) AS desvio_padrao_salario
FROM professor;

-- 8.2. Erro intencional: coluna não agregada ('nome') sem GROUP BY
-- Descomente a linha abaixo para comprovar o erro no PostgreSQL:
-- SELECT nome, MAX(idade) FROM professor;

-- 8.3. Como consultar o(s) professor(es) com maior idade (com tratamento de empate)
SELECT nome, idade
FROM professor
WHERE idade = (SELECT MAX(idade) FROM professor);

-- 8.4. GROUP BY em uma coluna: quantidade e média de idade por departamento
SELECT
    departamento,
    COUNT(*) AS qtd_professores,
    ROUND(AVG(idade), 2) AS media_idade
FROM professor
GROUP BY departamento
ORDER BY departamento;

-- 8.5. GROUP BY em múltiplas colunas (tabela venda: mês + vendedor)
SELECT
    mes,
    vendedor,
    COUNT(*) AS qtd_vendas,
    SUM(valor_venda) AS total_vendido,
    ROUND(AVG(valor_venda), 2) AS ticket_medio
FROM venda
GROUP BY mes, vendedor
ORDER BY mes, vendedor;

-- 8.6. WHERE vs. HAVING:
-- WHERE filtra linhas antes de agrupar; HAVING filtra grupos após agregar
SELECT
    departamento,
    COUNT(*) AS qtd_professores,
    MAX(idade) AS maior_idade
FROM professor
WHERE salario >= 6000.00
GROUP BY departamento
HAVING MAX(idade) < 50
ORDER BY departamento;
```

**Verificação manual:**
* Na consulta `8.3`, confira que tanto `Bruno Lima` quanto `Diego Reis` aparecem por ambos terem `idade = 51`.
* Na consulta `8.5`, confira que `Ana Paula` em `Janeiro` soma `1200.00 + 1800.00 = 3000.00` em `2` vendas.
* Na consulta `8.6`, confira que o filtro `WHERE salario >= 6000.00` elimina salários menores antes do agrupamento, e `HAVING MAX(idade) < 50` mantém apenas grupos cuja maior idade seja estritamente menor que `50`.

---

## 6. Limpeza do Ambiente de Teste

Ao concluir a prática e anotar suas verificações, remova o schema e as tabelas criadas para o laboratório:

```sql
DROP SCHEMA dql_lab CASCADE;
```

**Verificação final:**

```sql
\dn
```
*Comprovação manual:* O schema `dql_lab` não consta mais na listagem de schemas do banco.

# Laboratório Prático: Subconsultas e CTEs (`WITH`) no PostgreSQL (`psql`)

Este roteiro aprofunda consultas **DQL** avançadas no terminal `psql` do contêiner Docker do PostgreSQL, cobrindo **subconsultas escalares**, **subconsultas com `IN` / `NOT IN`**, **subconsultas correlacionadas com `EXISTS` / `NOT EXISTS`** e **Common Table Expressions (`WITH`)**, com comprovação manual em cada etapa.

---

## 1. Acesso ao `psql` e Carga de Dados do Laboratório

Conecte-se ao PostgreSQL no Docker e execute o script abaixo para criar o schema `dql_avancado` com cenários de pedidos, itens, clientes, `NULL` e ausência de correspondências:

```bash
docker compose exec postgres psql -U postgres -d estudos_db
```

```sql
CREATE SCHEMA IF NOT EXISTS dql_avancado;
SET search_path TO dql_avancado, public;

DROP TABLE IF EXISTS item_pedido;
DROP TABLE IF EXISTS pedido;
DROP TABLE IF EXISTS cliente;

CREATE TABLE cliente (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cidade VARCHAR(60),
    ativo BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE pedido (
    id INT PRIMARY KEY,
    cliente_id INT REFERENCES cliente(id),
    valor_total NUMERIC(10, 2) NOT NULL,
    status VARCHAR(20) NOT NULL
);

CREATE TABLE item_pedido (
    id INT PRIMARY KEY,
    pedido_id INT NOT NULL REFERENCES pedido(id),
    categoria VARCHAR(50) NOT NULL,
    quantidade INT NOT NULL,
    preco_unitario NUMERIC(10, 2) NOT NULL
);

INSERT INTO cliente (id, nome, cidade, ativo) VALUES
    (1, 'Ana Paula', 'Recife', TRUE),
    (2, 'Bruno Lima', 'Petrolina', TRUE),
    (3, 'Carla Dias', 'Recife', TRUE),
    (4, 'Diego Reis', NULL, TRUE),
    (5, 'Elena Rocha', 'Salvador', FALSE);

INSERT INTO pedido (id, cliente_id, valor_total, status) VALUES
    (101, 1, 1500.00, 'pago'),
    (102, 1, 450.00,  'pago'),
    (103, 2, 3200.00, 'pago'),
    (104, 3, 200.00,  'cancelado'),
    (105, NULL, 900.00, 'pago');

INSERT INTO item_pedido (id, pedido_id, categoria, quantidade, preco_unitario) VALUES
    (1, 101, 'Dados',      2, 500.00),
    (2, 101, 'Livros',     5, 100.00),
    (3, 102, 'Livros',     3, 150.00),
    (4, 103, 'Hardware',   1, 3200.00),
    (5, 104, 'Dados',      1, 200.00),
    (6, 105, 'Livros',     6, 150.00);
```

**Verificação manual da carga:**
```sql
SELECT 'cliente' AS tabela, COUNT(*) FROM cliente
UNION ALL
SELECT 'pedido', COUNT(*) FROM pedido
UNION ALL
SELECT 'item_pedido', COUNT(*) FROM item_pedido;
```
*Resultado esperado:* `cliente = 5`, `pedido = 5` e `item_pedido = 6`.

---

## 2. Subconsultas Escalares (Retornam 1 Linha e 1 Coluna)

Uma subconsulta escalar pode ser usada em `SELECT`, `WHERE` ou `HAVING` desde que retorne **no máximo 1 valor** (se retornar mais de 1 linha em expressão escalar, o PostgreSQL gera erro `more than one row returned by a subquery used as an expression`).

```sql
-- 2.1. Comparar cada pedido com a média geral de valor_total (subconsulta no WHERE)
SELECT
    id AS pedido_id,
    valor_total,
    (SELECT ROUND(AVG(valor_total), 2) FROM pedido) AS media_geral_pedidos
FROM pedido
WHERE valor_total > (SELECT AVG(valor_total) FROM pedido)
ORDER BY valor_total DESC;

-- 2.2. Exibir em cada linha a diferença em relação ao maior pedido
SELECT
    id AS pedido_id,
    valor_total,
    (SELECT MAX(valor_total) FROM pedido) AS maior_pedido,
    (SELECT MAX(valor_total) FROM pedido) - valor_total AS diferenca_para_maximo
FROM pedido
ORDER BY id;
```

**Verificação manual:**
* Calcule mentalmente a média de `1500 + 450 + 3200 + 200 + 900 = 6250 / 5 = 1250.00`.
* Em `2.1`, apenas os pedidos `101` (`1500.00`) e `103` (`3200.00`) superam `1250.00`.

---

## 3. Subconsultas com `IN` e `NOT IN` (e Cuidado com `NULL`)

```sql
-- 3.1. Clientes que possuem pelo menos um pedido 'pago'
SELECT id, nome, cidade
FROM cliente
WHERE id IN (
    SELECT DISTINCT cliente_id
    FROM pedido
    WHERE status = 'pago'
      AND cliente_id IS NOT NULL
)
ORDER BY id;

-- 3.2. Armadilha com NOT IN: se a subconsulta retornar NULL, o filtro inteiro falha!
SELECT id, nome
FROM cliente
WHERE id NOT IN (
    SELECT cliente_id FROM pedido -- contém NULL do pedido 105!
);

-- 3.3. Correção segura com NOT IN: filtrar IS NOT NULL dentro da subconsulta
SELECT id, nome, cidade
FROM cliente
WHERE id NOT IN (
    SELECT cliente_id
    FROM pedido
    WHERE cliente_id IS NOT NULL
)
ORDER BY id;
```

**Verificação manual:**
* Na consulta `3.2` (`NOT IN` sem filtrar `NULL`), o resultado vem **vazio** (0 linhas) por causa da lógica de 3 valores com `NULL`.
* Na consulta `3.3` (com `WHERE cliente_id IS NOT NULL`), retornam os clientes `3` (`Carla Dias`), `4` (`Diego Reis`) e `5` (`Elena Rocha`), que não têm nenhum pedido na tabela `pedido`.

---

## 4. Subconsultas Correlacionadas com `EXISTS` e `NOT EXISTS`

Ao contrário de subconsultas independentes, uma subconsulta correlacionada referencia colunas da consulta externa (ex.: `p.cliente_id = c.id`) e é avaliada em função de cada linha externa. O `EXISTS` retorna `TRUE` assim que encontra **pelo menos uma** linha correspondente (não precisa retornar dados, apenas existência), sendo seguro mesmo quando há `NULL`.

```sql
-- 4.1. Clientes que têm ao menos um pedido com status 'pago'
SELECT c.id, c.nome, c.cidade
FROM cliente c
WHERE EXISTS (
    SELECT 1
    FROM pedido p
    WHERE p.cliente_id = c.id
      AND p.status = 'pago'
)
ORDER BY c.id;

-- 4.2. Clientes que NÃO possuem nenhum pedido registrado
SELECT c.id, c.nome, c.cidade
FROM cliente c
WHERE NOT EXISTS (
    SELECT 1
    FROM pedido p
    WHERE p.cliente_id = c.id
)
ORDER BY c.id;

-- 4.3. Pedidos 'pagos' que contêm ao menos um item da categoria 'Dados'
SELECT p.id AS pedido_id, p.valor_total
FROM pedido p
WHERE p.status = 'pago'
  AND EXISTS (
      SELECT 1
      FROM item_pedido ip
      WHERE ip.pedido_id = p.id
        AND ip.categoria = 'Dados'
  )
ORDER BY p.id;
```

**Verificação manual:**
* Em `4.1`, retornam `Ana Paula` (`id = 1`) e `Bruno Lima` (`id = 2`). `Carla Dias` (`id = 3`) tem apenas pedido `cancelado`, então fica fora.
* Em `4.2`, retornam `Carla Dias`, `Diego Reis` e `Elena Rocha` — mesmo com `NULL` em `pedido.cliente_id`, o `NOT EXISTS` funciona sem a armadilha do `NOT IN`.

---

## 5. CTEs (`WITH`) para Consultas em Camadas e Legíveis

Uma **CTE** (*Common Table Expression*), declarada com `WITH`, cria um conjunto de resultados temporário nomeado que existe durante a execução da consulta principal. Ela organiza lógicas complexas em etapas legíveis e permite encadear várias CTEs separadas por vírgula.

```sql
-- 5.1. Encadeando CTEs: calcular faturamento por cliente e comparar com a média por cliente
WITH totais_por_cliente AS (
    SELECT
        c.id AS cliente_id,
        c.nome AS cliente_nome,
        COALESCE(SUM(p.valor_total), 0.00) AS total_gasto,
        COUNT(p.id) AS qtd_pedidos
    FROM cliente c
    LEFT JOIN pedido p
        ON p.cliente_id = c.id
       AND p.status = 'pago'
    GROUP BY c.id, c.nome
),
media_referencia AS (
    SELECT ROUND(AVG(total_gasto), 2) AS media_gasto
    FROM totais_por_cliente
)
SELECT
    t.cliente_id,
    t.cliente_nome,
    t.qtd_pedidos,
    t.total_gasto,
    m.media_gasto,
    CASE
        WHEN t.total_gasto > m.media_gasto THEN 'Acima da média'
        WHEN t.total_gasto = m.media_gasto THEN 'Na média'
        ELSE 'Abaixo da média'
    END AS faixa_gasto
FROM totais_por_cliente t
CROSS JOIN media_referencia m
ORDER BY t.total_gasto DESC, t.cliente_id ASC;
```

**Verificação manual:**
* Confira o `total_gasto` de cada cliente na etapa `totais_por_cliente`:
  * `Bruno Lima` (`id = 2`): `3200.00` (1 pedido pago)
  * `Ana Paula` (`id = 1`): `1950.00` (`1500.00 + 450.00` pagos)
  * `Carla Dias` (`id = 3`): `0.00` (pedido `104` está `cancelado`, não entra no `AND p.status = 'pago'`)
  * `Diego Reis` (`id = 4`) e `Elena Rocha` (`id = 5`): `0.00`
* Confira o total somado na CTE: `3200 + 1950 + 0 + 0 + 0 = 5150.00`, dividido por `5` clientes = `1030.00` de `media_gasto`.

---

## 6. Limpeza do Schema de Teste

```sql
DROP SCHEMA dql_avancado CASCADE;
```

**Verificação final:**
```sql
\dn
```
*Resultado esperado:* `dql_avancado` não aparece mais na lista de schemas.

# Laboratório Prático: DDL e Integridade no PostgreSQL

Este roteiro valida na prática os conceitos de **Data Definition Language (DDL)** e **Integridade Referencial** utilizando o terminal interativo `psql` dentro do contêiner Docker do PostgreSQL.

---

## 1. Acesso via Ferramentas Visuais (Alternativa Gráfica)

Embora o foco deste laboratório seja o terminal (`psql`), todas as operações abaixo também podem ser executadas e inspecionadas visualmente em clientes gráficos como **DBeaver**, **pgAdmin** ou na extensão **PostgreSQL / Database Client** do VS Code:

1. **Conexão:** Crie uma nova conexão PostgreSQL informando `Host: localhost`, `Port: 5432` (ou a porta mapeada no `.env`), `Database`, `Username` e `Password`.
2. **Inspeção visual:** Na árvore lateral (*Database Navigator*), expanda **Databases > Schemas > public** para visualizar graficamente as pastas de **Tables**, **Domains**, **Constraints** e **Foreign Keys** (clique com o botão direito > *Refresh* após cada script).
3. **Execução de SQL:** Abra um editor SQL (`Ctrl + ]` no DBeaver ou *Query Tool* no pgAdmin) para colar e executar os comandos de criação e alteração, acompanhando as restrições na aba **Properties / Constraints** de cada tabela.

---

## 2. Acesso ao Terminal `psql` via Docker

Com o contêiner em execução, acesse o terminal interativo do PostgreSQL:

```bash
# Substitua <nome_servico_ou_container>, <usuario> e <banco> conforme seu docker-compose.yml
docker compose exec postgres psql -U postgres -d estudos_db
```

### Meta-comandos essenciais do `psql` para verificação

| Comando `psql` | O que verifica manualmente no banco |
| :--- | :--- |
| `\dn` | Lista todos os **schemas** existentes |
| `\dD` | Lista todos os **domains** personalizados e suas regras `CHECK` |
| `\dt *.*` | Lista todas as **tabelas** e em qual schema estão |
| `\d schema.tabela` | Exibe colunas, tipos, `DEFAULT`, `NOT NULL`, `PRIMARY KEY`, `UNIQUE`, `CHECK` e `FOREIGN KEY` |
| `\q` | Sai do terminal `psql` |

---

## 3. Passo a Passo Prático e Verificações Manuais

### Etapa 1: Criação e Exclusão de Schemas (`CREATE` e `DROP SCHEMA`)

Criação de dois schemas para testar o isolamento lógico e as cláusulas `RESTRICT` e `CASCADE`.

```sql
-- 1. Criar dois schemas de estudo
CREATE SCHEMA vendas;
CREATE SCHEMA staging;
```

**Verificação:**
```sql
\dn
```
*Resultado esperado:* Os schemas `public`, `staging` e `vendas` aparecem listados.

Agora teste a trava de segurança `RESTRICT` e a exclusão em cascata `CASCADE`:

```sql
-- 2. Criar uma tabela de teste dentro de staging
CREATE TABLE staging.logs_importacao (
    id INT PRIMARY KEY,
    descricao VARCHAR(100)
);

-- 3. Tentar remover com RESTRICT (deve gerar ERRO porque existe uma tabela dentro)
DROP SCHEMA staging RESTRICT;

-- 4. Remover com CASCADE (apaga o schema e a tabela subordinada)
DROP SCHEMA staging CASCADE;
```

**Verificação:**
```sql
\dn
\dt staging.*
```
*Resultado esperado:* No passo 3 o PostgreSQL retorna `ERROR: cannot drop schema staging because other objects depend on it`. Após o passo 4, `\dn` não exibe mais `staging`.

---

### Etapa 2: Domínios Personalizados (`CREATE DOMAIN`) e Conversões (`CAST`)

Criação de tipos reutilizáveis encapsulando `NOT NULL`, `DEFAULT` e `CHECK`.

```sql
-- 1. Criar domínio para e-mail obrigatório e validado
CREATE DOMAIN vendas.dm_email AS VARCHAR(150)
    NOT NULL
    CONSTRAINT chk_formato_email CHECK (VALUE LIKE '%_@__%.__%');

-- 2. Criar domínio para valores monetários não negativos com padrão zero
CREATE DOMAIN vendas.dm_valor_positivo AS NUMERIC(10, 2)
    DEFAULT 0.00
    CONSTRAINT chk_valor_minimo CHECK (VALUE >= 0);
```

**Verificação:**
```sql
\dD vendas.*
```
*Resultado esperado:* Exibe `dm_email` e `dm_valor_positivo` com seus tipos base (`character varying(150)` e `numeric(10,2)`), nulidade, valor padrão e expressão `CHECK`.

Teste também conversões explícitas com `CAST`:

```sql
SELECT
    CAST('150' AS INT) + 50 AS soma_inteira,
    CAST(2026 AS VARCHAR(4)) AS ano_texto,
    CAST(19.99 AS DECIMAL(10, 2)) AS preco_decimal,
    CAST('2026-11-28' AS DATE) AS data_convertida;
```

*Resultado esperado:* Retorna uma linha com `200`, `'2026'`, `19.99` e `2026-11-28` tipados corretamente.

---

### Etapa 3: Criação de Tabelas, Tipos de Dados e Restrições (`CREATE TABLE`)

Criação da tabela pai (`clientes`) utilizando `GENERATED ALWAYS AS IDENTITY`, domínios e restrições de integridade.

```sql
CREATE TABLE vendas.clientes (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cpf CHAR(11) NOT NULL UNIQUE,
    nome VARCHAR(100) NOT NULL,
    email vendas.dm_email,
    saldo_credito vendas.dm_valor_positivo,
    ativo BOOLEAN NOT NULL DEFAULT TRUE,
    data_cadastro DATE NOT NULL DEFAULT CURRENT_DATE,
    idade INT NOT NULL CONSTRAINT chk_clientes_idade CHECK (idade >= 18)
);
```

**Verificação estrutural:**
```sql
\d vendas.clientes
```
*Resultado esperado:*
* `id` marcado como `generated always as identity`.
* `email` e `saldo_credito` exibindo os tipos `vendas.dm_email` e `vendas.dm_valor_positivo`.
* Seção **Indexes** listando `PRIMARY KEY` (`id`) e `UNIQUE CONSTRAINT` (`cpf`).
* Seção **Check constraints** listando `chk_clientes_idade`.

**Teste prático das restrições (comprovação de bloqueio):**
```sql
-- 1. Inserção válida (omite saldo_credito, ativo e data_cadastro para testar DEFAULT)
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('12345678901', 'Ana Silva', 'ana@dominio.com', 28);

-- 2. Testar falha de CHECK da idade (< 18) -> Deve falhar
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('22222222222', 'Carlos Souza', 'carlos@dominio.com', 16);

-- 3. Testar falha de CHECK do DOMAIN dm_email -> Deve falhar
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('33333333333', 'Beatriz Lima', 'email_invalido', 25);

-- 4. Testar falha de UNIQUE no CPF -> Deve falhar
INSERT INTO vendas.clientes (cpf, nome, email, idade)
VALUES ('12345678901', 'Outro Nome', 'outro@dominio.com', 30);

-- 5. Conferir registro salvo e valores DEFAULT aplicados
SELECT * FROM vendas.clientes;
```

---

### Etapa 4: Integridade Referencial (`FOREIGN KEY`, `ON DELETE`, `ON UPDATE`)

Criação da tabela filha (`pedidos`) referenciando `vendas.clientes(id)`.

```sql
CREATE TABLE vendas.pedidos (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_id BIGINT NOT NULL,
    valor_total vendas.dm_valor_positivo,
    status VARCHAR(20) NOT NULL DEFAULT 'pendente',
    criado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_pedidos_cliente
        FOREIGN KEY (cliente_id)
        REFERENCES vendas.clientes (id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

**Verificação estrutural:**
```sql
\d vendas.pedidos
```
*Resultado esperado:* Seção **Foreign-key constraints** mostrando `"fk_pedidos_cliente" FOREIGN KEY (cliente_id) REFERENCES vendas.clientes(id) ON UPDATE CASCADE ON DELETE RESTRICT`.

**Teste prático de integridade referencial:**
```sql
-- 1. Inserir pedido para o cliente_id = 1 (Ana Silva)
INSERT INTO vendas.pedidos (cliente_id, valor_total)
VALUES (1, 250.50);

-- 2. Tentar inserir pedido para cliente inexistente (id = 999) -> Deve falhar
INSERT INTO vendas.pedidos (cliente_id, valor_total)
VALUES (999, 100.00);

-- 3. Tentar excluir a cliente id = 1 com pedido vinculado -> Deve falhar (ON DELETE RESTRICT)
DELETE FROM vendas.clientes WHERE id = 1;
```

---

### Etapa 5: Modificações Estruturais (`ALTER TABLE`)

Aplicação de alterações estruturais na tabela `vendas.clientes` e verificação imediata após cada mudança.

```sql
-- 1. Adicionar nova coluna
ALTER TABLE vendas.clientes ADD COLUMN telefone VARCHAR(20);

-- 2. Renomear coluna
ALTER TABLE vendas.clientes RENAME COLUMN telefone TO celular;

-- 3. Alterar tipo de dado da coluna
ALTER TABLE vendas.clientes ALTER COLUMN celular TYPE VARCHAR(30);

-- 4. Adicionar restrição CHECK nomeada
ALTER TABLE vendas.clientes ADD CONSTRAINT chk_saldo_maximo CHECK (saldo_credito <= 50000);

-- 5. Remover a restrição CHECK criada
ALTER TABLE vendas.clientes DROP CONSTRAINT chk_saldo_maximo;

-- 6. Excluir a coluna adicionada
ALTER TABLE vendas.clientes DROP COLUMN celular;
```

**Verificação após as alterações:**
```sql
\d vendas.clientes
```
*Resultado esperado:* A coluna `celular` e a constraint `chk_saldo_maximo` não aparecem mais na definição da tabela.

---

### Etapa 6: Esvaziamento e Limpeza (`TRUNCATE` e `DROP TABLE`)

Teste da diferença entre remover apenas os dados (`TRUNCATE`) e remover a estrutura completa (`DROP TABLE`).

```sql
-- 1. Esvaziar pedidos mantendo a estrutura e reiniciando o ID auto-incremental
TRUNCATE TABLE vendas.pedidos RESTART IDENTITY;
```

**Verificação:**
```sql
SELECT COUNT(*) FROM vendas.pedidos;
\dt vendas.*
```
*Resultado esperado:* Contagem igual a `0`, mas a tabela `vendas.pedidos` continua existindo em `\dt vendas.*`.

```sql
-- 2. Remover definitivamente a tabela filha e depois a tabela pai
DROP TABLE vendas.pedidos;
DROP TABLE vendas.clientes;

-- 3. Remover os domínios e o schema de estudo (limpeza final do laboratório)
DROP DOMAIN vendas.dm_email;
DROP DOMAIN vendas.dm_valor_positivo;
DROP SCHEMA vendas;
```

**Verificação final:**
```sql
\dn
\dt vendas.*
\dD vendas.*
```
*Resultado esperado:* Nenhuma tabela, domínio ou schema de teste permanece no banco, comprovando o ciclo completo de criação, validação, alteração e remoção.