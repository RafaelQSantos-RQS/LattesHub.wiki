# Infraestrutura de Dados - LattesHub

Bem-vindo à documentação de infraestrutura do LattesHub. Este projeto utiliza Docker para garantir um ambiente de desenvolvimento padronizado, isolando as camadas de Banco de Dados, ETL (Extração, Transformação e Carga), Backend, Frontend e BI.

## 📁 Estrutura de Pastas (Data Stack)

```plaintext
LattesHub/
├── backend/
│   ├── app/             # Aplicacao FastAPI (rotas, servicos, schemas)
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/             # Aplicacao Angular (paginas, componentes, servicos)
│   └── Dockerfile       # Build Angular + Nginx
├── database/
│   ├── apache_hop/      # Configuracoes, Pipelines (.hpl) e Workflows (.hwf) do ETL
│   ├── data/
│   │   ├── lattes/      # Arquivos XML de origem (Curriculos Lattes)
│   │   └── qualis/      # Arquivo CSV oficial do Qualis Periodicos (CAPES)
│   └── seed/
│       └── vetores_seed.csv  # Cache versionado de embeddings
├── analytics/
│   └── dashboard_bi.ipynb  # Dashboard analitico JupyterLab
├── docs/
│   └── deploy.md        # Guia de deploy (Render + Docker Compose)
├── .env.example         # Modelo de variaveis de ambiente
├── .gitignore           # Protecao de arquivos sensiveis
├── docker-compose.yml   # Orquestrador dos containers
└── docker-compose.prod.yml  # Compose de producao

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

Orquestra o ciclo de vida dos containers. O banco e gerenciado no **Supabase** (opcao padrao); o Docker Compose roda backend, frontend, ETL e embeddings. Um perfil `local-db` existe para rodar PostgreSQL localmente.

```yaml
services:
  backend:
    build: ./backend
    container_name: latteshub-backend
    ports:
      - "${BACKEND_PORT:-8000}:8000"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - OPENAI_API_KEY=${OPENAI_API_KEY}

  frontend:
    build: ./frontend
    container_name: latteshub-frontend
    ports:
      - "${FRONTEND_PORT:-4200}:80"
    depends_on:
      - backend

  hop:  # profile: etl
    image: apache/hop:latest
    container_name: latteshub-etl
    profiles:
      - etl
    volumes:
      - ./database/apache_hop:/project
      - ./database/data:/project/data

  embeddings:  # profile: etl
    container_name: latteshub-embeddings
    profiles:
      - etl
    depends_on:
      hop:
        condition: service_completed_successfully

  db:  # profile: local-db (opcional)
    build: ./database
    container_name: latteshub-db
    profiles:
      - local-db
    ports:
      - "${DB_PORT_EXTERNAL:-5437}:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data

```

### 3. `.env.example`

Crie um arquivo `.env` na raiz do projeto baseado neste modelo. A variavel mais importante e `DATABASE_URL`, que aponta para o **Supabase** (padrao) ou para o banco local.

```plaintext
# Banco gerenciado (Supabase - padrao de producao e desenvolvimento)
DATABASE_URL=postgresql://postgres.<project-ref>:<senha>@aws-X-sa-east-1.pooler.supabase.com:5432/postgres
DB_SSLMODE=require

# IA
OPENAI_API_KEY=sk-...

# App
APP_ENV=development
BACKEND_CORS_ORIGINS=http://localhost:4200
```

## 🗄️ Modelagem do Banco de Dados (`init.sql`)

O banco de dados é relacional, enriquecido com capacidades de IA, e inicializado automaticamente com as seguintes entidades:

* **INSTITUICOES:** Órgãos de ensino e pesquisa.
* **PESQUISADORES:** Dados principais (Lattes ID, Resumo, Orcid) e vínculo institucional.
* **AREAS_CONHECIMENTO:** Classificação acadêmica hierárquica (Grande Área, Área, Subárea).
* **QUALIS_PERIODICOS:** Tabela de dimensão contendo a avaliação da CAPES.
* **PRODUCOES:** Artigos, eventos e periódicos vinculados ao pesquisador. Possui relacionamento direto com o Qualis via `issn`.
* **VETORES:** Armazenamento de embeddings (1536 dimensões geradas via LLM) com índices `ivfflat` para busca semântica via extensão `pgvector`.

```mermaid
erDiagram
    INSTITUICOES {
        BIGINT id PK
        VARCHAR nome "UK"
        VARCHAR cidade
        VARCHAR estado
        VARCHAR pais
        TIMESTAMP created_at
    }

    AREAS_CONHECIMENTO {
        BIGINT id PK
        VARCHAR grande_area
        VARCHAR area
        VARCHAR sub_area
        VARCHAR especialidade
        TIMESTAMP created_at
    }

    PESQUISADORES {
        BIGINT id PK
        VARCHAR lattes_id "UK"
        VARCHAR nome
        TEXT nome_citacao
        VARCHAR orcid
        VARCHAR nacionalidade
        VARCHAR pais_nascimento
        TEXT resumo
        TEXT resumo_ingles
        BIGINT instituicao_id FK
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    PESQUISADOR_AREAS {
        BIGINT pesquisador_id PK "FK"
        BIGINT area_id PK "FK"
    }

    PRODUCOES {
        BIGINT id PK
        BIGINT pesquisador_id FK
        VARCHAR tipo_producao
        TEXT titulo
        INTEGER ano
        VARCHAR idioma
        VARCHAR natureza
        VARCHAR doi
        VARCHAR revista
        VARCHAR evento
        VARCHAR issn
        TSVECTOR titulo_tsv
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    VETORES {
        BIGINT id PK
        BIGINT producao_id FK "UK"
        VECTOR embedding
        VARCHAR modelo_embedding
        TIMESTAMP created_at
    }

    QUALIS_PERIODICOS {
        VARCHAR issn PK
        TEXT titulo
        VARCHAR area_avaliacao
        VARCHAR estrato
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    PESQUISADORES }o--|o INSTITUICOES : "vinculado a"
    PESQUISADORES ||--o{ PRODUCOES : "possui"
    PRODUCOES ||--|| VETORES : "contém"
    PESQUISADORES ||--o{ PESQUISADOR_AREAS : "atua em"
    AREAS_CONHECIMENTO ||--o{ PESQUISADOR_AREAS : "contém"
    PRODUCOES }o--|o QUALIS_PERIODICOS : "cruzado por"
```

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

### Pre-requisitos

* Docker e Docker Compose instalados.
* Conta no Supabase com projeto criado (banco gerenciado) **OU** PostgreSQL local via profile `local-db`.
* Chave `OPENAI_API_KEY` valida para gerar embeddings.

### Passo a Passo

**1. Clonar o repositorio:**

```bash
git clone https://github.com/RafaelQSantos-RQS/LattesHub.git
cd LattesHub
```

**2. Configurar variaveis de ambiente:**

```bash
cp .env.example .env
# Edite .env e preencha DATABASE_URL (Supabase) e OPENAI_API_KEY
```

**3. Subir o ambiente completo com ETL (carga inicial):**

```bash
docker compose --profile etl up --build
```

**4. Desenvolvimento dia a dia (sem ETL):**

```bash
docker compose up
# Frontend: http://localhost:4200
# Backend:  http://localhost:8000
# Swagger:  http://localhost:8000/docs
```

**5. Validar dados no banco:**

```bash
# Via Supabase SQL Editor:
SELECT count(*) FROM producoes;
SELECT count(*) FROM vetores;
```

---

## Seed de Embeddings

A pasta `database/seed/` armazena `vetores_seed.csv`, um cache versionado dos embeddings gerados para a base atual. Durante `docker compose --profile etl up --build` ou `docker compose --profile etl run --rm embeddings`, o serviço de embeddings importa esse arquivo antes de chamar a OpenAI. Isso permite popular a tabela `vetores` em outra máquina sem novo gasto de créditos quando os XMLs são os mesmos.

Se houver novas produções sem vetor, o serviço gera apenas o delta pendente e reexporta o seed atualizado.
