# Infraestrutura de Dados - LattesHub

Bem-vindo à documentação de infraestrutura do LattesHub. Este projeto utiliza Docker para garantir um ambiente de desenvolvimento padronizado, isolando as camadas de Banco de Dados, ETL (Extração, Transformação e Carga), Backend, Frontend e BI.

## 📁 Estrutura de Pastas (Data Stack)

```plaintext
LattesHub/
├── database/
│   ├── apache_hop/      # Configurações, Pipelines (.hpl) e Workflows (.hwf) do ETL
│   ├── data/
│   │   ├── lattes/      # Arquivos XML de origem (Currículos Lattes)
│   │   └── qualis/      # Arquivo CSV oficial do Qualis Periódicos (CAPES)
│   ├── Dockerfile       # Configuração da imagem (Postgres + pgvector)
│   └── init.sql         # Script de criação de tabelas, índices, views e RLS
├── .env.example         # Modelo de variáveis de ambiente
├── .gitignore           # Proteção de arquivos sensíveis
└── docker-compose.yml   # Orquestrador dos containers (DB e ETL)

```

## 📄 Conteúdo dos Arquivos Principais

### 1. `database/Dockerfile`

Este arquivo customiza a imagem oficial do PostgreSQL para incluir suporte nativo a buscas vetoriais (IA) e automatizar a criação do banco de dados na primeira execução.

```dockerfile
FROM pgvector/pgvector:pg17

# Copia o script SQL para a pasta de inicialização automática do Postgres
COPY init.sql /docker-entrypoint-initdb.d/init.sql

EXPOSE 5432

```

### 2. `docker-compose.yml`

Gerencia o ciclo de vida dos containers, a rede interna e a persistência dos dados. Inclui tanto o serviço do banco de dados quanto o motor de ETL (Apache Hop).

```yaml
services:
  db:
    build: ./database
    container_name: latteshub_db
    restart: always
    environment:
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=${DB_NAME}
    ports:
      - "${DB_PORT_EXTERNAL}:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data

  hop:
    image: apache/hop:latest
    container_name: lattes_hub_etl
    depends_on:
      - db
    profiles:
      - etl
    volumes:
      - ./database/apache_hop:/project
      - ./database/data:/project/data
    environment:
      - HOP_PROJECT_FOLDER=/project
      - HOP_PROJECT_NAME=LattesHub
      - HOP_FILE_PATH=/project/metadata/workflows/workflow_master.hwf
      - HOP_RUN_CONFIG=local
      - HOP_LOG_LEVEL=Basic

volumes:
  pg_data:


```

### 3. `.env.example`

Crie um arquivo `.env` na raiz do projeto baseado neste modelo para injetar as credenciais com segurança.

```plaintext
DB_USER=seu_user_aqui
DB_PASSWORD=sua_senha_aqui
DB_NAME=DB_LATTES_HUB
DB_PORT_EXTERNAL=5437

```

## 🗄️ Modelagem do Banco de Dados (`init.sql`)

O banco de dados é relacional, enriquecido com capacidades de IA, e inicializado automaticamente com as seguintes entidades:

* **INSTITUICOES:** Órgãos de ensino e pesquisa.
* **PESQUISADORES:** Dados principais (Lattes ID, Resumo, Orcid) e vínculo institucional.
* **AREAS_CONHECIMENTO:** Classificação acadêmica hierárquica (Grande Área, Área, Subárea).
* **QUALIS_PERIODICOS:** Tabela de dimensão contendo a avaliação da CAPES.
* **PRODUCOES:** Artigos, eventos e periódicos vinculados ao pesquisador. Possui relacionamento direto com o Qualis via `issn`.
* **VETORES:** Armazenamento de embeddings (1536 dimensões geradas via LLM) com índices `ivfflat` para busca semântica via extensão `pgvector`.

## ⚙️ Pipeline de Dados (ETL)

O projeto utiliza o **Apache Hop** para o processamento em lote dos dados.
O arquivo principal é o `workflow_master.hwf`, que orquestra a seguinte sequência:

1. **Check DB:** Valida a conexão com o PostgreSQL.
2. **Carga Dimensão Qualis:** Lê o CSV da CAPES, higieniza o ISSN (removendo hífens) e aplica `Insert/Update`.
3. **Carga Instituições & Pesquisadores:** Faz o parsing dos nós XML dos currículos Lattes.
4. **Carga Áreas de Conhecimento:** Extrai e normaliza as áreas de atuação.
5. **Carga Produções (Artigos):** Extrai metadados de artigos, limpa os ISSNs (garantindo o *match* com o Qualis) e vincula aos respectivos autores.

---

## 🚀 Como Rodar o Projeto Localmente

### Pré-requisitos

* Docker e Docker Compose instalados.

### Passo a Passo

**1. Clonar o repositório:**

```bash
git clone [https://github.com/seu-usuario/LattesHub.git](https://github.com/seu-usuario/LattesHub.git)
cd LattesHub

```

**2. Configurar variáveis de ambiente:**
Copie o arquivo de exemplo e ajuste as senhas e portas.

```bash
cp .env.example .env

```

**3. Subir a infraestrutura do Banco de Dados:**
O comando abaixo constrói a imagem com o `pgvector` e executa o `init.sql` na primeira vez.

```bash
docker compose up -d db --build

```

*(Aguarde cerca de 10 segundos para o banco inicializar e aceitar conexões).*

**4. Executar a Carga de Dados (Pipeline ETL):**
Rode o container efêmero do Apache Hop para ler os XMLs/CSVs e preencher as tabelas do banco.

```bash
docker compose run --rm hop

```

**5. Validar a Estrutura e os Dados:**
Para garantir que o banco subiu corretamente e o ETL foi bem sucedido, acesse o terminal do Postgres:

```bash
docker exec -it latteshub_db psql -U postgres -d DB_LATTES_HUB -c "SELECT p.ano, q.estrato, p.titulo FROM producoes p LEFT JOIN qualis_periodicos q ON p.issn = q.issn LIMIT 5;"

```