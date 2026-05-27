O backend do LattesHub é construído com FastAPI e orquestra a comunicação entre a interface do usuário, o banco de dados vetorial (PostgreSQL + pgvector) e a inteligência artificial (OpenAI).

Todos os endpoints operam de forma assíncrona/síncrona otimizada e retornam respostas no formato padrão application/json.


### URL Base

Para ambientes de desenvolvimento local, a base da API encontra-se em:

```plaintext
http://localhost:8000/api/v1
```

### 1. Busca Semântica
Endpoint principal apoiado por Inteligência Artificial. Converte a linguagem natural do usuário em vetores matemáticos e realiza uma busca de similaridade (Cosseno via HNSW) no banco de dados para encontrar os artigos mais relevantes.

- Rota: POST /busca/semantica
- Tags: Busca Semântica, IA

#### Parâmetros da Requisição (Body)
| Campo | Tipo | Obrigatório | Descrição |
| :--- | :--- | :---: | :--- |
| `pergunta` | `string` | Sim | A query do usuário em linguagem natural. |

Exemplo de Request:

```json
{
  "pergunta": "Uso de inteligência artificial na educação e análise de editais"
}

```

#### Resposta de Sucesso (200 OK)
Retorna o Top 5 publicações mais relevantes (desduplicadas) com seus respectivos scores de similaridade.

```json
{
  "resultados": [
    {
      "id": 402,
      "titulo": "Estudo para Aplicação de Inteligência Artificial para Análise e Construção de Editais de Contratação Pública",
      "tipo_producao": "ARTIGO PUBLICADO",
      "ano": 2025,
      "pesquisador_nome": "Eduardo Manuel de Freitas Jorge",
      "score": 87.45
    }
  ]
}
```

### 2. Listagem de Pesquisadores

Retorna todos os pesquisadores cadastrados na base de dados de forma paginada para otimização de performance no front-end.

- Rota: GET /pesquisadores
- Tags: Pesquisadores

#### Parâmetros de Query (URL)
| Campo | Tipo | Padrão | Descrição |
| :--- | :--- | :---: | :--- |
| `pagina` | `integer` | 1 | O número da página desejada. |
| `tamanho_pagina` | `integer` | 20 | Quantidade de pesquisadores por página (Máx: 100). |

#### Resposta de Sucesso (200 OK)
O retorno encapsula metadados da paginação e a lista de pesquisadores.

```json
{
  "total": 1250,
  "pagina": 1,
  "tamanho_pagina": 20,
  "resultados": [
    {
      "id": 6,
      "lattes_id": "5601958689947032",
      "nome": "Raphael Silva do Rosário",
      "resumo": "Possui graduação em Física pela Universidade Estadual de Feira de Santana (2011), mestrado (2013) e doutorado em Física pela Universidade Federal da Bahia (2017). Atualmente é professor da Universidade Federal da Bahia e atua principalmente na área de Neurofísica e Sistemas Complexos...",
      "instituicao_nome": "UNIVERSIDADE FEDERAL DA BAHIA"
    }
  ]
}
```

### 3. Currículo e Produções do Pesquisador
Obtém o perfil completo e a lista cronológica de todas as publicações científicas vinculadas a um pesquisador específico.

- Rota: GET /pesquisadores/{id}/producoes
- Tags: Pesquisadores, Produções

#### Parâmetros de Rota (Path)
| Campo | Tipo | Obrigatório | Descrição |
| :--- | :--- | :---: | :--- |
| `id` | `integer` | Sim | O ID numérico interno do pesquisador no banco de dados LattesHub. |

#### Resposta de Sucesso (200 OK)
```json
{
  "pesquisador": {
    "id": 7,
    "lattes_id": "6716225567627323",
    "nome": "Eduardo Manuel de Freitas Jorge",
    "resumo": "Pesquisador Bolsista de Produtividade Desen. Tec. e Extensão Inovadora do CNPq - Nível 2 e professor pleno na Universidade do Estado da Bahia (UNEB)...",
    "instituicao_nome": "UNIVERSIDADE DO ESTADO DA BAHIA"
  },
  "producoes": [
    {
      "id": 384,
      "tipo_producao": "ARTIGO PUBLICADO",
      "titulo": "AGENTES INTELIGENTES PARA AMBIENTES VIRTUAIS DE ENSINO E APRENDIZAGEM: UMA REVISÃO SISTEMÁTICA",
      "ano": 2025,
      "revista": "HOLOS (NATAL. ONLINE)",
      "evento": "NÃO SE APLICA",
      "natureza": "COMPLETO",
      "doi": "10.15628/holos.2024.15584"
    },
    {
      "id": 402,
      "tipo_producao": "ARTIGO PUBLICADO",
      "titulo": "Estudo para Aplicação de Inteligência Artificial para Análise e Construção de Editais de Contratação Pública",
      "ano": 2025,
      "revista": "REVISTA DE GESTÃO E SECRETARIADO",
      "evento": "NÃO SE APLICA",
      "natureza": "COMPLETO",
      "doi": "10.7769/gesec.v16i7.5034"
    }
  ]
}

```

### Respostas de Erro Comuns
- `404 Not Found`: Disparado caso o id informado não exista no banco de dados.
- `422 Validation Error`: Disparado automaticamente pelo FastAPI caso o tipo do dado passado na URL seja inválido (ex: uma string no lugar do ID numérico).

#### OpenAPI nativo da aplicação pode sempre ser consultado em tempo real, rodando o projeto e acessando http://localhost:8000/docs# 