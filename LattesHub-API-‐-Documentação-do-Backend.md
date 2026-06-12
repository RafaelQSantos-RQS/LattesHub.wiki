

# 📑 Documentação Técnica da API — LattesHub

O backend do LattesHub é construído sobre o ecossistema **FastAPI** e orquestra com alta performance a comunicação entre a interface do usuário, o banco de dados relacional e vetorial (**PostgreSQL + pgvector**) e os serviços de inteligência artificial (**OpenAI**).

Todos os endpoints operam de forma assíncrona/síncrona otimizada, expõem paginação obrigatória para coleções de grande escala e retornam payloads estritamente no formato padrão `application/json` (com exceção das rotas de exportação).

---

## 🚀 Diretrizes de Arquitetura e Design RESTful

1. **Separação de Escopos (Global vs Sub-recurso):**
* Rotas **Globais** (`/pesquisadores`, `/producoes`, `/instituicoes`) servem para listagens amplas, painéis de busca avançada e cruzamento de dados via *Query Parameters*.
* Rotas de **Sub-recursos** (`/instituicoes/{id}/producoes`, `/pesquisadores/{id}/producoes`) resolvem estritamente a hierarquia Pai/Filho para views de detalhe/perfil sem redundância de dados de cabeçalho.


2. **Otimização de Performance:** Filtros multidimensionais baseados em relações de tabelas associativas (como as áreas de conhecimento) são resolvidos nativamente através de cláusulas `WHERE EXISTS` correlacionadas e arrays nativos com o operador `ANY(%s)`.
3. **Validação e Tipagem:** Garantidas via contratos rígidos do Pydantic no ciclo de request/response.

### URL Base em Desenvolvimento

```plaintext
http://localhost:8000/api/v1

```

---

## 🧠 1. Núcleo de Inteligência Artificial

### 1.1 Busca Semântica Avançada

Converte a consulta em linguagem natural do usuário em vetores matemáticos e realiza uma varredura por métrica de distância (Cosseno via índice HNSW) para extrair os artigos cientificamente mais relevantes.

* **Rota:** `POST /busca/semantica`
* **Tags:** `Busca Semântica`, `IA`

#### Parâmetros da Requisição (Body)

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `pergunta` | `string` | Sim | A query do usuário em linguagem natural. |
| `tipo_producao` | `string` | Não | Filtra a busca vetorial por um tipo específico (ex: `ARTIGO PUBLICADO`). |
| `ano` | `integer` | Não | Filtra a busca por um ano exato de publicação. |
| `instituicao_id` | `integer` | Não | Restringe a busca semântica a pesquisadores de uma instituição específica. |
| `areas` | `array[int]` | Não | Lista de IDs de subáreas para restringir o escopo da busca vetorial. |
| `qualis_estrato` | `string` | Não | Filtra produções por estrato Qualis do periódico, por exemplo `A1`, `A2`, `B1` ou `B2`, ou por `Sem Qualis`. |

Quando `qualis_estrato` é informado, a busca semântica continua ordenando por similaridade vetorial, mas considera apenas produções cujo `issn` possui correspondência na tabela `qualis_periodicos` com o estrato solicitado. O valor `Sem Qualis` retorna produções sem estrato Qualis associado. Quando o filtro não é informado, o endpoint preserva o comportamento anterior e apenas enriquece cada resultado com dados Qualis quando houver correspondência por ISSN.

**Exemplo de Request:**

```json
{
  "pergunta": "Uso de inteligência artificial na educação e análise de editais",
  "ano": 2025,
  "tipo_producao": "ARTIGO PUBLICADO",
  "qualis_estrato": "A1"
}

```

**Resposta de Sucesso (200 OK):**

```json
{
  "resultados": [
    {
      "id": 402,
      "titulo": "Estudo para Aplicação de Inteligência Artificial para Análise e Construção de Editais de Contratação Pública",
      "tipo_producao": "ARTIGO PUBLICADO",
      "ano": 2025,
      "pesquisador_nome": "Eduardo Manuel de Freitas Jorge",
      "score": 87.45,
      "qualis_estrato": "A1",
      "qualis_area_avaliacao": "Computação",
      "qualis_titulo": "Revista Brasileira de Inteligência Artificial"
    }
  ]
}

```

---

## 🌳 2. Domínio: Áreas de Conhecimento

### 2.1 Árvore Hierárquica para Filtros (Faceted Search)

Retorna a árvore completa do CNPq/Lattes de forma agrupada por Grandes Áreas e Áreas, contendo a lista rica de subáreas com seus respectivos IDs e nomes textuais. Projetado para alimentar componentes de interface como *accordions* e *checkboxes* múltiplos.

* **Rota:** `GET /areas`
* **Tags:** `Áreas de Conhecimento`

**Resposta de Sucesso (200 OK):**

```json
[
  {
    "grande_area": "CIENCIAS EXATAS E DA TERRA",
    "areas": [
      {
        "nome": "CIÊNCIA DA COMPUTAÇÃO",
        "subareas": [
          { "id": 28, "nome": "Metodologia e Técnicas da Computação" },
          { "id": 36, "nome": "Sistemas de Computação" }
        ]
      },
      {
        "nome": "FÍSICA",
        "subareas": [
          { "id": 22, "nome": "Física Geral" },
          { "id": 24, "nome": "Neurofísica" }
        ]
      }
    ]
  }
]

```

---

## 🏛️ 3. Domínio: Instituições

### 3.1 Listagem de Instituições (Global)

Retorna o catálogo de instituições cadastradas com paginação e suporte a filtragem cruzada por áreas.

* **Rota:** `GET /instituicoes`
* **Tags:** `Instituicoes`

#### Parâmetros de Query (URL)

| Campo | Tipo | Padrão | Descrição |
| --- | --- | --- | --- |
| `pagina` | `integer` | `1` | Índice da página (base 1). |
| `tamanho_pagina` | `integer` | `20` | Registros por página (Máx: 100). |
| `areas` | `array[int]` | `null` | Multi-seleção de IDs de subáreas. Filtra instituições que possuem pesquisadores ativos nas áreas informadas. |

**Exemplo de URL:** `GET /api/v1/instituicoes?pagina=1&areas=28&areas=36`

**Resposta de Sucesso (200 OK):**

```json
{
  "total": 12,
  "pagina": 1,
  "tamanho_pagina": 20,
  "resultados": [
    {
      "id": 3,
      "nome": "UNIVERSIDADE DO ESTADO DA BAHIA",
      "cidade": "Salvador",
      "estado": "BA",
      "pais": "Brasil"
    }
  ]
}

```

### 3.2 Detalhes Isolados da Instituição

Busca metadados exclusivos de uma instituição para carregamento rápido de componentes de cabeçalho no front-end.

* **Rota:** `GET /instituicoes/{instituicao_id}`
* **Tags:** `Instituicoes`

**Resposta de Sucesso (200 OK):**

```json
{
  "id": 3,
  "nome": "UNIVERSIDADE DO ESTADO DA BAHIA",
  "cidade": "Salvador",
  "estado": "BA",
  "pais": "Brasil"
}

```

### 3.3 Corpo Docente por Instituição (Sub-recurso)

* **Rota:** `GET /instituicoes/{instituicao_id}/pesquisadores`
* **Tags:** `Instituicoes`, `Pesquisadores`

**Resposta de Sucesso (200 OK):**

```json
{
  "instituicao": {
    "id": 3,
    "nome": "UNIVERSIDADE DO ESTADO DA BAHIA",
    "cidade": "Salvador",
    "estado": "BA",
    "pais": "Brasil"
  },
  "total": 45,
  "pagina": 1,
  "tamanho_pagina": 20,
  "resultados": [
    {
      "id": 7,
      "lattes_id": "6716225567627323",
      "nome": "Eduardo Manuel de Freitas Jorge",
      "resumo": "Possui graduação em Engenharia Elétrica..."
    }
  ]
}

```

### 3.4 Produção Científica por Instituição (Sub-recurso)

Extrai de forma unificada todas as publicações geradas pelos pesquisadores que compõem a instituição informada.

* **Rota:** `GET /instituicoes/{instituicao_id}/producoes`
* **Tags:** `Instituicoes`, `Produções`

**Resposta de Sucesso (200 OK):**

```json
{
  "instituicao": {
    "id": 3,
    "nome": "UNIVERSIDADE DO ESTADO DA BAHIA",
    "cidade": "Salvador",
    "estado": "BA",
    "pais": "Brasil"
  },
  "total": 312,
  "pagina": 1,
  "tamanho_pagina": 20,
  "resultados": [
    {
      "id": 402,
      "tipo_producao": "ARTIGO PUBLICADO",
      "titulo": "Estudo para Aplicação de Inteligência Artificial para Análise e Construção de Editais...",
      "ano": 2025,
      "pesquisador_id": 7,
      "pesquisador_nome": "Eduardo Manuel de Freitas Jorge"
    }
  ]
}

```

---

## 🧑‍🔬 4. Domínio: Pesquisadores

### 4.1 Listagem de Pesquisadores (Global com Multi-Filtros)

Permite a listagem paginada e o cruzamento de filtros complexos na aba de busca principal da plataforma.

* **Rota:** `GET /pesquisadores`
* **Tags:** `Pesquisadores`

#### Parâmetros de Query (URL)

| Campo | Tipo | Padrão | Descrição |
| --- | --- | --- | --- |
| `pagina` | `integer` | `1` | Índice da página desejada. |
| `tamanho_pagina` | `integer` | `20` | Quantidade por página (Máx: 100). |
| `instituicao_id` | `integer` | `null` | Filtra e restringe pesquisadores de uma determinada instituição. |
| `areas` | `array[int]` | `null` | Filtra pesquisadores vinculados a qualquer uma das subáreas enviadas no array. |

**Resposta de Sucesso (200 OK):**

```json
{
  "total": 1250,
  "pagina": 1,
  "tamanho_pagina": 20,
  "resultados": [
    {
      "id": 7,
      "lattes_id": "6716225567627323",
      "nome": "Eduardo Manuel de Freitas Jorge",
      "resumo": "Pesquisador Bolsista de Produtividade do CNPq...",
      "instituicao_nome": "UNIVERSIDADE DO ESTADO DA BAHIA"
    }
  ]
}

```

### 4.2 Detalhes Cadastrais do Pesquisador

* **Rota:** `GET /pesquisadores/{pesquisador_id}`
* **Tags:** `Pesquisadores`

```json
{
  "id": 7,
  "lattes_id": "6716225567627323",
  "nome": "Eduardo Manuel de Freitas Jorge",
  "resumo": "Pesquisador Bolsista de Produtividade do CNPq...",
  "instituicao_nome": "UNIVERSIDADE DO ESTADO DA BAHIA"
}

```

### 4.3 Histórico de Produções do Pesquisador (Sub-recurso)

Retorna os metadados de perfil unificados ao portfólio acadêmico completo do pesquisador em ordem cronológica decrescente.

* **Rota:** `GET /pesquisadores/{pesquisador_id}/producoes`
* **Tags:** `Pesquisadores`, `Produções`

**Resposta de Sucesso (200 OK):**

```json
{
  "pesquisador": {
    "id": 7,
    "lattes_id": "6716225567627323",
    "nome": "Eduardo Manuel de Freitas Jorge",
    "resumo": "Pesquisador Bolsista de Produtividade...",
    "instituicao_nome": "UNIVERSIDADE DO ESTADO DA BAHIA"
  },
  "producoes": [
    {
      "id": 402,
      "tipo_producao": "ARTIGO PUBLICADO",
      "titulo": "Estudo para Aplicação de Inteligência Artificial para Análise e Construção de Editais...",
      "ano": 2025,
      "revista": "REVISTA DE GESTÃO E SECRETARIADO",
      "evento": "NÃO SE APLICA",
      "natureza": "COMPLETO",
      "doi": "10.7769/gesec.v16i7.5034"
    }
  ]
}

```

---

## 📄 5. Domínio: Produções Científicas

### 5.1 Listagem Global de Produções (Busca Avançada Combinada)

O endpoint mais robusto para a consolidação de dados da plataforma. Suporta o empilhamento cumulativo de todos os filtros de negócio, incluindo a busca textual avançada.

* **Rota:** `GET /producoes`
* **Tags:** `Produções`

#### Parâmetros de Query (URL)

| Campo | Tipo | Padrão | Descrição |
| --- | --- | --- | --- |
| `termo` | `string` | `null` | **Busca textual (Full-Text Search)** aplicada aos títulos das produções. |
| `pagina` | `integer` | `1` | Índice da página. |
| `tamanho_pagina` | `integer` | `20` | Registros por página. |
| `tipo_producao` | `string` | `null` | String exata (Ex: `ARTIGO PUBLICADO`, `TRABALHO EM EVENTOS`). |
| `ano` | `integer` | `null` | Ano específico da publicação. |
| `instituicao_id` | `integer` | `null` | Restringe produções publicadas por autores vinculados àquela instituição. |
| `areas` | `array[int]` | `null` | Restringe produções cujos autores pertençam àquelas subáreas específicas. |
| `qualis_estrato` | `string` | `null` | Restringe produções por estrato Qualis ou por `Sem Qualis`. |

**Exemplo Completo de Query:** `GET /api/v1/producoes?termo=Inteligência&pagina=1&ano=2025&instituicao_id=3&areas=28`

**Resposta de Sucesso (200 OK):**

```json
{
  "total": 84,
  "pagina": 1,
  "tamanho_pagina": 20,
  "resultados": [
    {
      "id": 402,
      "tipo_producao": "ARTIGO PUBLICADO",
      "titulo": "Estudo para Aplicação de Inteligência Artificial para Análise e Construção de Editais de Contratação Pública",
      "ano": 2025,
      "idioma": "Português",
      "natureza": "COMPLETO",
      "doi": "10.7769/gesec.v16i7.5034",
      "revista": "REVISTA DE GESTÃO E SECRETARIADO",
      "evento": "NÃO SE APLICA",
      "pesquisador_id": 7,
      "pesquisador_nome": "Eduardo Manuel de Freitas Jorge"
    }
  ]
}

```

### 5.2 Detalhes Completos da Produção Científica

Retorna o mapeamento completo e granular de uma única publicação a partir de seu ID único.

* **Rota:** `GET /producoes/{producao_id}`
* **Tags:** `Produções`

**Resposta de Sucesso (200 OK):**

```json
{
  "id": 402,
  "tipo_producao": "ARTIGO PUBLICADO",
  "titulo": "Estudo para Aplicação de Inteligência Artificial para Análise e Construção de Editais de Contratação Pública",
  "ano": 2025,
  "idioma": "Português",
  "natureza": "COMPLETO",
  "doi": "10.7769/gesec.v16i7.5034",
  "revista": "REVISTA DE GESTÃO E SECRETARIADO",
  "evento": "NÃO SE APLICA",
  "issn": "2178-9010",
  "pesquisador_id": 7,
  "pesquisador_nome": "Eduardo Manuel de Freitas Jorge"
}

```

---

## 📊 6. Exportação e BI (Business Intelligence)

### 6.1 Exportar Produções em CSV

Gera e retorna um arquivo `.csv` multidimensional formatado especificamente para ingestão em ferramentas analíticas (como o Power BI).

* **Rota:** `GET /exportacoes/producoes.csv`
* **Tags:** `Exportações`

#### Parâmetros de Query (URL)

Este endpoint aceita os mesmos filtros de negócio da listagem de produções (item 5.1) para exportações segmentadas:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `termo`, `tipo_producao`, `ano`, `instituicao_id`, `areas`, `qualis_estrato` | Misto | Filtros opcionais para segmentar o *dataset* do CSV. |

**Exemplo de URL:** `GET /api/v1/exportacoes/producoes.csv?ano=2025&tipo_producao=ARTIGO PUBLICADO`


**Exemplo de URL:** `GET /api/v1/exportacoes/producoes.csv?ano=2025&tipo_producao=ARTIGO PUBLICADO`

**Resposta de Sucesso (200 OK):**

* **Content-Type:** `text/csv; charset=utf-8`
* **Payload:** Download de arquivo binário estruturado (Ex: `producoes_export.csv`).

---

## 📊 7. Domínio: Indicadores Analíticos

### 7.1 Resumo dos Indicadores (Dashboard)

Agrega KPIs e séries temporais para alimentar o painel `/indicadores` do frontend. Aceita múltiplos filtros combinados enviados como parâmetros repetidos na query string.

* **Rota:** `GET /indicadores/resumo`
* **Tags:** `Indicadores`

#### Parâmetros de Query (URL)

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `ano_inicio` | `integer` | Início do intervalo de anos. |
| `ano_fim` | `integer` | Fim do intervalo de anos. |
| `tipo_producao` | `array[str]` | Multi-seleção de tipos (ex: `ARTIGO PUBLICADO`). |
| `grande_area` | `array[str]` | Multi-seleção de grandes áreas CNPq. |
| `instituicao` | `array[str]` | Multi-seleção de nomes de instituições. |
| `qualis_estrato` | `array[str]` | Multi-seleção de estratos Qualis. |

**Resposta de Sucesso (200 OK):**

```json
{
  "total_producoes": 1240,
  "total_pesquisadores": 87,
  "producoes_por_ano": [{"ano": 2023, "total": 312}],
  "top_areas": [{"area": "Ciência da Computação", "total": 420}],
  "por_tipo": [{"tipo": "ARTIGO PUBLICADO", "total": 780}],
  "qualis_distribuicao": [{"estrato": "A1", "total": 145}],
  "top_instituicoes": [{"instituicao": "UFBA", "total": 310}]
}
```

### 7.2 Opções de Filtro para o Painel

Retorna as listas de valores disponíveis para popular os seletores de filtro da página de indicadores.

* **Rota:** `GET /indicadores/filtros`
* **Tags:** `Indicadores`

**Resposta de Sucesso (200 OK):**

```json
{
  "grandes_areas": ["CIENCIAS EXATAS E DA TERRA", "CIENCIAS HUMANAS"],
  "instituicoes": ["UNIVERSIDADE DO ESTADO DA BAHIA"],
  "tipos_producao": ["ARTIGO PUBLICADO", "TRABALHO EM EVENTOS"],
  "anos": [2020, 2021, 2022, 2023, 2024, 2025]
}
```

---

## 🚫 Tratamento de Respostas de Erro Padronizadas

O FastAPI intercepta e padroniza as falhas do ecossistema mapeando-as sob os seguintes HTTP Status Codes:

* **`404 Not Found`**

```json
{ "detail": "Recurso solicitado não encontrado na base de dados LattesHub." }

```

* **`422 Unprocessable Entity` (Erro de Validação)**
Injetado automaticamente pelo framework se o front-end violar a tipagem ou os limites de validação estipulados.

```json
{
  "detail": [
    {
      "loc": ["query", "tamanho_pagina"],
      "msg": "ensure this value is less than or equal to 100",
      "type": "value_error.number.not_le"
    }
  ]
}

```

* **`500 Internal Server Error`**
Disparado caso ocorra um estouro de timeout transacional ou quebra inesperada na persistência com o PostgreSQL.

```json
{ "detail": "Erro interno ao processar a operação no banco de dados." }

```

---

💡 **Swagger UI / Documentação Viva:** Para interagir e testar as requisições em tempo real com o banco de dados local rodando no Docker, inicialize os contêineres e acesse o endereço padrão: `http://localhost:8000/docs`
