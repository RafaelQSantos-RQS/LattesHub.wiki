Esta página documenta o design de arquitetura de dados e inteligência artificial implementado no **LattesHub** para viabilizar o motor de **Busca Semântica**. Diferente de buscas textuais simples (por palavras-chave), esta implementação converte ideias e títulos acadêmicos em coordenadas matemáticas para encontrar contextos idênticos, mesmo que utilizem termos diferentes.

---

## 🏗️ Fluxo Arquitetural do Pipeline

O pipeline de processamento vetorial segue o modelo de **Carga Delta (Delta Load)** e processamento assíncrono dividido em 4 etapas:

---

## 🤖 Modelos de LLM e Provedores de API

* **Provedor:** OpenAI
* **Modelo Utilizado:** `text-embedding-3-small`
* **Tipo de Saída:** Vetor numérico (Array de floats)
* **Dimensões:** Exatas **1536 dimensões** por vetor.
* **Métrica de Proximidade:** Distância de Cosseno (Cosine Distance) — métrica oficial recomendada pela OpenAI para este modelo.

> 💡 **Decisão de Projeto:** A vetorização foi configurada para ler e processar **apenas o título** das produções acadêmicas. Títulos científicos tendem a ser altamente descritivos, o que garante excelente precisão semântica reduzindo drasticamente o consumo de tokens da API e acelerando o processamento do banco. Em nosso caso, não temos acesso aos resumos para concatenar, mas conseguimos ter um bom resultado.

---

## 🗄️ Modelagem do Banco de Dados (Schema)

A persistência utiliza a extensão oficial **`pgvector`** acoplada ao PostgreSQL 17.

### Tabelas Utilizadas:

1. **`producoes`**: Tabela principal populada previamente via Apache Hop com os dados extraídos dos XMLs do Lattes.
2. **`vetores`**: Tabela vetorial dedicada que armazena as coordenadas geradas pela IA, mantendo relacionamento 1:1 com a tabela de produções.

### DDL de Criação da Estrutura Vetorial:

```sql
-- Habilita a extensão de busca vetorial no banco
CREATE EXTENSION IF NOT EXISTS vector;

-- Tabela de Vetores Relacionada
CREATE TABLE vetores (
    id BIGSERIAL PRIMARY KEY,
    producao_id BIGINT UNIQUE NOT NULL REFERENCES producoes(id) ON DELETE CASCADE,
    embedding VECTOR(1536), -- Tipo de dado nativo do pgvector
    modelo_embedding VARCHAR(100),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Índice de Alta Performance (HNSW Grafo)
CREATE INDEX IF NOT EXISTS idx_vetores_embedding_hnsw 
ON vetores 
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

```

---

## 💻 Implementação do Script de Carga (`gerar_embeddings.py`)

A lógica de geração foi construída em Python 3.12 estruturada para rodar dentro de containers Docker de forma performática.

### Estratégias de Engenharia Aplicadas:

* **Delta Load Puro:** O script executa um `LEFT JOIN` e processa apenas artigos onde o `v.id IS NULL`, garantindo que registros já vetorizados no passado nunca sejam reprocessados ou cobrados novamente na OpenAI.
* **Processamento em Lotes (Batching):** Os artigos são fatiados em lotes controlados para otimizar o *throughput* de rede na API.
* **Gravação Binária Nativa:** O script utiliza o adaptador `pgvector.psycopg2.register_vector` para injetar as listas numéricas puras diretamente na memória do PostgreSQL via `execute_values` (Bulk Insert), evitando corrupção de dados via strings textuais.

---

## 🔍 Motor de Busca Semântica (`buscar_artigos.py`)

Para recuperar as informações com a máxima similaridade, a consulta faz o caminho inverso em tempo de execução:

1. O utilizador digita uma dúvida ou termo em linguagem natural (Ex: *"Quais artigos falam sobre inteligência artificial na educação?"*).
2. A API gera o vetor numérico dessa pergunta na OpenAI.
3. O PostgreSQL realiza o cálculo matemático comparando o vetor gerado com todos os vetores do banco.

### Query Alvo Otimizada:

```sql
SELECT DISTINCT ON (p.titulo) 
    p.titulo, 
    p.ano, 
    p.revista, 
    (v.embedding <=> %s::vector) as distancia
FROM vetores v
JOIN producoes p ON p.id = v.producao_id
WHERE (v.embedding <=> %s::vector) IS NOT NULL
ORDER BY p.titulo, v.embedding <=> %s::vector ASC
LIMIT 5;

```

### Detalhes Técnicos da Query:

* **Operador `<=>`:** Representa a operação de cálculo de Distância de Cosseno do `pgvector`.
* **Cálculo do Score de Similaridade:** O cálculo matemático do score exibido na interface é extraído do inverso da distância: $\text{Score} = (1 - \text{distancia}) \times 100$.
* **`DISTINCT ON (p.titulo)`**: Mecanismo arquitetural acoplado para eliminar duplicações de artigos idênticos registrados na base original do Lattes, garantindo uma resposta limpa e variada ao utilizador final.

---

## 🚀 Como Executar as Rotinas no Ambiente de Desenvolvimento

Toda a infraestrutura roda isolada em ambiente Docker. Com a arquitetura atual, a geração de embeddings foi automatizada no fluxo de ETL, mas comandos manuais continuam disponíveis para testes e manutenção.

### 1. Limpeza/Reset de Vetores (Se necessário para forçar reprocessamento):

Caso precise de apagar todos os embeddings gerados para testar a recarga do zero, execute:

```bash
docker exec -it latteshub-db psql -U postgres -d lattes_hub -c "TRUNCATE TABLE vetores;"

```

### 2. Rodar a Carga Delta de Embeddings (Modo Automatizado Recomendado):

O script de geração de embeddings (`gerar_embeddings.py`) atua como um serviço efêmero no Compose. Ele aguarda o Apache Hop finalizar a extração e roda automaticamente em seguida. Para executar o pipeline completo:

```bash
docker compose --profile etl up --build

```

### 3. Rodar a Carga Delta de Embeddings (Modo Manual):

Se a infraestrutura já estiver no ar (apenas rodando `docker compose up`) e pretender disparar a geração de embeddings manualmente sem rodar o ETL:

```bash
docker exec -it latteshub-backend python app/scripts/gerar_embeddings.py

```

### 4. Executar Teste de Busca Semântica no Terminal:

Para validar se o motor de busca está a recuperar os artigos corretamente via linguagem natural (rodando o script `buscar_artigos.py`):

```bash
docker exec -it latteshub-backend python app/scripts/buscar_artigos.py

```
---

## Seed de Embeddings para Reuso

O serviço `latteshub-embeddings` agora usa um seed versionado em `database/seed/vetores_seed.csv` para evitar nova cobrança da OpenAI quando a mesma base de XMLs for carregada em outra máquina.

Fluxo atual:

1. O Apache Hop popula `producoes`.
2. O serviço de embeddings tenta importar `database/seed/vetores_seed.csv` usando uma chave natural composta por `lattes_id`, `tipo_producao`, `titulo` e `ano`.
3. Se todos os artigos já estiverem cobertos pelo seed, nenhuma chamada é feita para a OpenAI.
4. Se houver artigos novos, somente o delta pendente é enviado para `text-embedding-3-small`.
5. Ao final, o seed é reexportado com os vetores existentes.

Comando manual recomendado:

```bash
docker compose --profile etl run --rm embeddings
```

Para validar idempotência sem reiniciar dependências:

```bash
docker compose --profile etl run --no-deps --rm embeddings
```

No estado versionado em 2026-06-10, o seed contém 494 vetores para 494 artigos publicados.
