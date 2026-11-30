

### 1. Estrutura da pasta do projeto

Crie um diretório dedicado para o ambiente de banco de dados e acesse-o pelo terminal:

```bash
mkdir -p ~/projetos/pg-docker
cd ~/projetos/pg-docker

```

---

### 2. Criar o arquivo `docker-compose.yml`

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

#### Configurando variável de ambiente

É possível e altamente recomendado utilizar variáveis de ambiente no `docker-compose.yml`. Isso evita deixar senhas, portas ou nomes de bancos fixos no arquivo de configuração e facilita reutilizar o mesmo projeto em diferentes máquinas ou ambientes.

Por padrão, o **Docker Compose** lê automaticamente um arquivo chamado `.env` localizado na mesma pasta do `docker-compose.yml` e substitui expressões como `${NOME_DA_VARIAVEL}` durante a execução.

---

##### 1. Estrutura recomendada de pastas e arquivos

Organize o diretório do projeto separando a configuração do Compose, os valores locais (`.env`), o modelo de exemplo (`.env.example`) e o `.gitignore`:

```text
pg-docker/
├── .env              # Valores reais locais (NÃO versionar no Git)
├── .env.example      # Modelo com nomes das variáveis (versionar no Git)
├── .gitignore        # Garante que o .env não vá para o repositório
└── docker-compose.yml

```

---

##### 2. Criar o `.env.example` e o `.env`

###### Arquivo `.env.example` (seguro para ir ao GitHub como referência)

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

###### Arquivo `.env` (copie o exemplo e preencha os valores locais)

```bash
cp .env.example .env

```

Em seguida, edite o `.env` com seus valores reais (ex.: senha local e porta desejada).

---

##### 3. Configurar o `.gitignore`

Para não expor senhas ou configurações locais no GitHub, adicione `.env` ao `.gitignore`:

```gitignore
.env

```

---

##### 4. Usar as variáveis no `docker-compose.yml`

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

##### 5. Validar e subir o ambiente com `.env`

Antes de subir os contêineres, você pode conferir como o Compose resolveu todas as variáveis:

```bash
# Mostra o YAML final com as variáveis já substituídas
docker compose config

# Sobe o ambiente usando o .env da pasta atual
docker compose up -d

```

> **Observação importante:** o PostgreSQL só aplica `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB` na **primeira inicialização** de um volume vazio. Se você alterar esses valores no `.env` depois de já ter criado o volume, será preciso recriar o volume (ou alterar usuário/senha diretamente via `psql`) para que surtam efeito.

---

### 3. Subir o serviço e verificar o status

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

### 4. Conectar ao PostgreSQL

#### Via terminal dentro do contêiner (`psql`)

```bash
docker compose exec postgres psql -U postgres -d estudos_db

```

Dentro do `psql`, você pode testar comandos básicos e sair com `\q`:

```sql
\l
SELECT version();
\q

```

#### Via cliente externo ou aplicação (ex.: DBeaver, pgAdmin, Python/SQLAlchemy)

* **Host:** `localhost` (ou `127.0.0.1`)
* **Porta:** `5432`
* **Banco (`Database`):** `estudos_db`
* **Usuário (`Username`):** `postgres`
* **Senha (`Password`):** a senha definida em `POSTGRES_PASSWORD`

---

### 5. Alternativa rápida com `docker run` (sem Compose)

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

### 6. Parar, reiniciar e remover o ambiente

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