#### Bem-vindo à documentação de infraestrutura do LattesHub. Este projeto utiliza Docker para garantir um ambiente de desenvolvimento padronizado, isolando as camadas de Banco de Dados, Backend, Frontend e BI.

### Estrutura de Pastas (Database)

```plaintext
LattesHub/
├── database/
│   ├── Dockerfile     # Configuração da imagem (Postgres + pgvector)
│   └── init.sql       # Script de criação de tabelas e extensões
├── .env.example       # Modelo de variáveis de ambiente
├── .gitignore         # Proteção de arquivos sensíveis
└── docker-compose.yml # Orquestrador dos containers
```

### Conteúdo dos Arquivos
1. `database/Dockerfile`
Este arquivo customiza a imagem oficial para incluir suporte a buscas vetoriais (IA) e automatizar a criação do banco.

```Dockerfile
FROM pgvector/pgvector:pg17

# Copia o script SQL para a pasta de inicialização automática do Postgres
COPY init.sql /docker-entrypoint-initdb.d/init.sql

EXPOSE 5432
```

2. `docker-compose.yml`

Gerencia o ciclo de vida do container e a persistência dos dados.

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

volumes:
  pg_data:
```

3. `.env.example`

Crie um arquivo `.env` baseado neste modelo para rodar o projeto localmente.

```plaintext
DB_USER=seu_user_aqui
DB_PASSWORD=sua_senha_aqui
DB_NAME=DB_LATTES_HUB
DB_PORT_EXTERNAL=5437
```

### Modelagem do Banco (init.sql)

O banco de dados é inicializado automaticamente com as seguintes entidades:
- INSTITUICOES: Órgãos de ensino e pesquisa.
- PESQUISADORES: Dados principais e vínculo institucional.
- AREAS_CONHECIMENTO: Classificação acadêmica (Grande Área/Nome).
- PRODUCOES: Artigos, eventos e periódicos vinculados ao pesquisador.
- VETORES: Armazenamento de embeddings (1536 dimensões) para busca semântica via pgvector.

### Como Rodar o Projeto

#### Pré-requisitos
- Docker e Docker Compose instalados.

#### Passo a Passo

1. Clonar o repositório:

```bash
git clone https://github.com/seu-usuario/LattesHub.git
cd LattesHub
```
2. Configurar variáveis:

Copie o arquivo de exemplo e ajuste as senhas, se necessário.

```bash
cp .env.example .env
```

3. Subir o ambiente:

O comando abaixo constrói a imagem e executa o script de criação das tabelas na primeira execução.

```
docker compose up -d
```

4. Verificar tabelas:

Para garantir que o banco subiu corretamente:

```bash
docker exec -it latteshub_db psql -U postgres -d DB_LATTES_HUB -c "\dt"
```

> **Nota:** Para acessar o banco via interface gráfica (DBeaver/pgAdmin), utilize o host `localhost` e a porta definida no `.env` (Padrão: `5437`).


