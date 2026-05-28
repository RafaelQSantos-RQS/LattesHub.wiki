## Visão Geral

O sistema proposto consiste em uma plataforma inteligente de busca e análise de produções científicas de pesquisadores a partir dos dados do Currículo Lattes, utilizando técnicas de:

* Full-Text Search (FTS) com PostgreSQL;
* Busca Semântica baseada em embeddings vetoriais;
* Modelos de Linguagem (LLMs);
* ETL automatizado;
* APIs REST;
* Visualização analítica em Power BI.

O sistema terá como principal objetivo permitir que usuários realizem pesquisas avançadas sobre produções científicas, pesquisadores, áreas de atuação e eventos acadêmicos, utilizando tanto buscas literais quanto buscas semânticas baseadas em Inteligência Artificial Generativa.

---

## Problema Resolvido

O projeto transforma os XMLs em:

* Banco relacional estruturado;
* Banco vetorial para IA;
* APIs reutilizáveis;
* Dashboards analíticos;
* Interface moderna de consulta.

---

## Objetivos do Sistema

### Objetivos Funcionais

* Importar XMLs do Lattes;
* Extrair dados relevantes;
* Persistir dados estruturados;
* Gerar embeddings vetoriais;
* Permitir busca textual;
* Permitir busca semântica;
* Expor API REST;
* Disponibilizar interface web;
* Exportar dados para BI.

### Objetivos Não Funcionais

* Arquitetura modular;
* Facilidade de manutenção;
* Performance em consultas;
* Compatibilidade com Docker;
* Suporte à evolução futura.

# 2. Especificação de Requisitos

# Histórias do Usuário

| ID   | História do Usuário                                                       | Critérios de Aceitação                                                   |
| ---- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| US01 | Como administrador, desejo importar XMLs do Lattes para popular o sistema | O sistema deve processar XMLs válidos e persistir os dados no PostgreSQL |
| US02 | Como usuário, desejo pesquisar produções pelo título                      | O sistema deve retornar produções relevantes usando Full-Text Search     |
| US03 | Como usuário, desejo realizar buscas semânticas                           | O sistema deve retornar conteúdos semanticamente similares               |
| US04 | Como usuário, desejo visualizar informações do pesquisador                | O sistema deve apresentar dados cadastrais e produções associadas        |
| US05 | Como usuário, desejo filtrar resultados por tipo de produção              | O sistema deve permitir filtros como Artigos, Eventos e Livros           |
| US06 | Como administrador, desejo gerar embeddings automaticamente               | O sistema deve criar e armazenar vetores no pgvector                     |
| US07 | Como analista, desejo exportar dados analíticos em CSV                    | O sistema deve gerar arquivos CSV multidimensionais                      |
| US08 | Como gestor, desejo visualizar dashboards no Power BI                     | O CSV deve possuir estrutura dimensional adequada                        |
| US09 | Como desenvolvedor, desejo APIs desacopladas                              | O sistema deve disponibilizar APIs REST documentadas                     |
| US10 | Como usuário, desejo acessar a plataforma via navegador                   | O front-end deve ser responsivo e funcional                              |

---

# Requisitos Não Funcionais

| ID    | Requisito                                                  |
| ----- | ---------------------------------------------------------- |
| RNF01 | O sistema deve utilizar Docker Compose                     |
| RNF02 | O banco deve utilizar PostgreSQL com pgvector              |
| RNF03 | O back-end deve utilizar Python + FastAPI                  |
| RNF04 | O front-end deve utilizar Angular                          |
| RNF05 | O sistema deve suportar consultas vetoriais                |
| RNF06 | As APIs devem seguir padrão REST                           |
| RNF07 | O sistema deve possuir baixa latência em buscas            |
| RNF08 | O sistema deve permitir futura integração com novas fontes |
| RNF09 | O código deve seguir Clean Code                            |
| RNF10 | O sistema deve suportar expansão futura para RAG           |

---

# 3. Casos de Uso

## Diagrama de Caso de Uso

```mermaid

flowchart LR
    Administrador["👤 Administrador"]
    Usuario["👤 Usuário"]
    Analista["👤 Analista"]
    PipelineETL["⚙️ Pipeline ETL"]

    subgraph Sistema["LattesHub"]
        UC01(("UC01 - Importar XML do Lattes"))
        UC02(("UC02 - Realizar Busca Textual"))
        UC03(("UC03 - Realizar Busca Semântica"))
        UC04(("UC04 - Exportar Dados Analíticos"))

        GerarEmbeddings(("Gerar embeddings"))
        ArmazenarVetores(("Armazenar vetores"))
        ConsultarFTS(("Executar Full-Text Search"))
        ConsultarVetorial(("Executar busca vetorial"))
        GerarCSV(("Gerar CSV multidimensional"))
    end

    Administrador --> UC01
    Administrador --> UC04

    PipelineETL --> UC01

    Usuario --> UC02
    Usuario --> UC03

    Analista --> UC04

    UC01 -. "<<include>>" .-> GerarEmbeddings
    UC01 -. "<<include>>" .-> ArmazenarVetores

    UC02 -. "<<include>>" .-> ConsultarFTS
    UC03 -. "<<include>>" .-> GerarEmbeddings
    UC03 -. "<<include>>" .-> ConsultarVetorial

    UC04 -. "<<include>>" .-> GerarCSV

```

# UC01 — Importar XML do Lattes

## Atores

* Administrador
* Pipeline ETL

## Fluxo Principal

1. O administrador adiciona XMLs ao diretório de entrada;
2. O Apache Hop identifica novos arquivos;
3. O pipeline extrai os dados;
4. O sistema transforma os dados;
5. Os dados são inseridos no PostgreSQL;
6. Os embeddings são gerados; latteshub-embeddings
7. Os vetores são armazenados. latteshub-embeddings

## Fluxos Alternativos

* XML inválido;
* Tags ausentes;
* Falha de conexão com banco.

## Exceções

* Arquivo corrompido;
* Timeout de processamento.


---

# UC02 — Realizar Busca Textual

## Atores

* Usuário

## Fluxo Principal

1. O usuário digita um termo;
2. O front-end envia requisição para API;
3. O back-end executa Full-Text Search;
4. O sistema retorna os resultados ordenados.

## Fluxos Alternativos

* Nenhum resultado encontrado.

## Exceções

* API indisponível.

---

# UC03 — Realizar Busca Semântica

## Atores

* Usuário

## Fluxo Principal

1. O usuário digita uma pergunta;
2. O sistema gera embedding da consulta;
3. O PostgreSQL executa busca vetorial;
4. O sistema retorna produções semanticamente similares.

## Fluxos Alternativos

* Consulta genérica;
* Similaridade baixa.

## Exceções

* Falha na API OpenAI;
* Erro no modelo de embedding.

---

# UC04 — Exportar Dados Analíticos

## Atores

* Administrador
* Analista

## Fluxo Principal

1. O administrador executa o script CSV;
2. O sistema consulta dimensões e fatos;
3. O CSV é gerado;
4. O Power BI consome o arquivo.

## Fluxos Alternativos

* Arquivo já existente.

## Exceções

* Falha de escrita;
* Permissão insuficiente.

---

# 4. Projeto Arquitetural

# Arquitetura em Camadas

O sistema será dividido em três grandes camadas:

1. Camada Operacional (ETL);
2. Camada Core/API (Back-end);
3. Camada de Apresentação (Front-end e BI).

---

# 4.1 Camada Operacional — ETL

## Responsabilidades

Responsável por:

* Leitura dos XMLs Lattes;
* Transformação de dados;
* Normalização;
* Enriquecimento;
* Carga no banco;
* Geração de embeddings.

## Tecnologias

* Apache Hop;
* Python;
* PostgreSQL;
* pgvector.

## Fluxo

```text
XML Lattes
   ↓
Apache Hop
   ↓
Transformação
   ↓
PostgreSQL
   ↓
Geração Embeddings
   ↓
pgvector
```

---

# 4.2 Camada Core/API — Back-end

## Responsabilidades

* Exposição de APIs REST;
* Busca textual;
* Busca semântica;
* Regras de negócio;
* Integração com LLM;
* Exportação CSV.

## Tecnologias

* Python;
* FastAPI;
* Langchain;
* OpenAI;

## Principais Serviços

| Serviço           | Função                |
| ----------------- | --------------------- |
| Search Service    | Busca textual         |
| Semantic Service  | Busca vetorial        |
| Embedding Service | Geração de embeddings |
| Export Service    | Geração CSV           |

---

# 4.3 Camada de Apresentação — Front-end

## Responsabilidades

* Interface de busca;
* Consumo da API;
* Exibição de resultados;
* Navegação do usuário.

## Tecnologias

* Angular;
* TypeScript;
* TailwindCSS;

---

# 4.4 Camada Analítica — BI

## Responsabilidades

* Dashboards;
* KPIs;
* Visualizações OLAP;
* Relatórios.

## Tecnologias

* Power BI;

---

# Arquitetura Geral

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/9df6d6ed-43d3-4f49-af7f-c08a93ccb38a" />

---

# 5. Protótipo de Média Fidelidade

# Estrutura da Interface

## Layout Geral

A aplicação seguirá modelo SPA (Single Page Application), contendo:

* Header;
* Barra de busca;
* Tabs de navegação;
* Área de resultados;
* Sidebar de filtros.

O protótipo da aplicação foi esquematizado no figma IA utilizando o modelo Claude Sonnet 4.6, disponível no link abaixo para uma visualização completa:

[Protótipo de média fidelidade](https://www.figma.com/make/tuVVNoK44WoMSLonOBzWrk/Latteshub?t=jgPe0vQmfv9jBRFy-1)

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/9a06cec2-659e-4b0f-8f1d-26aa5f98a252" />
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/16cd549d-4078-4b1e-b5f5-213dd857b2e8" />

---

# 6. Esquema do Banco de Dados (MER)

# Entidades Principais

* Pesquisadores;
* Producoes;
* Vetores;
* AreasConhecimento;
* Instituicoes.

---

# Modelo Entidade-Relacionamento (Mermaid.js)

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

---

# Considerações Arquiteturais Finais

## Estratégia de Busca

O sistema utilizará arquitetura híbrida:

| Tipo            | Tecnologia                  |
| --------------- | --------------------------- |
| Busca Literal   | PostgreSQL Full-Text Search |
| Busca Semântica | pgvector                    |
| IA Generativa   | Langchain + OpenAI          |

---

## Estratégia Vetorial

Os embeddings serão gerados a partir de:

```text
Título das publicações, visto que não temos resumos disponíveis para concatenação!
```
