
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