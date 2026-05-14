Esta seção documenta a implementação da Sprint de ETL, responsável pela extração, transformação e carga dos dados provenientes da plataforma Lattes para o ecossistema do **LattesHub**.

## 1. Visão Geral
O objetivo desta etapa foi construir um motor de ingestão robusto capaz de processar múltiplos arquivos XML do currículo Lattes, normalizar as informações e populá-las em um banco de dados relacional PostgreSQL, preparando o terreno para buscas semânticas e análise de grafos de conhecimento.

## 2. Stack Tecnológica
* **Apache Hop:** Orquestrador de dados e ferramenta de ETL.
* **PostgreSQL 17 + pgvector:** Banco de dados relacional com suporte a vetores para IA.
* **VTD-XML Engine:** Motor de parsing utilizado internamente pelo Hop para navegação não-extrativa em arquivos XML, garantindo alta performance e baixo consumo de memória RAM.

## 3. Arquitetura de Dados e Idempotência
A solução foi desenhada sob o princípio da **Idempotência**. Através do transform `Insert / Update`, o sistema garante que múltiplas execuções sobre os mesmos arquivos não gerem duplicidade, apenas atualizem registros existentes ou insiram novos dados.

### Ordem de Execução (Integridade Referencial):
1.  **pipeline_instituicoes.hpl**: Cadastra a dimensão de instituições.
2.  **pipeline_pesquisadores.hpl**: Cadastra os dados biográficos dos pesquisadores (Fato).
3.  **pipeline_areas.hpl**: Resolve o relacionamento N:N entre pesquisadores e áreas de conhecimento.
4.  **pipeline_producoes_artigos.hpl**: Ingestão da produção bibliográfica (Fato).

## 4. Destaques Técnicos da Implementação
* **Sanitização de Dados:** Aplicação de expressões regulares (RegEx) para remover caracteres de controle (`\r`, `\n`, `\t`) e sujeiras de encoding que prejudicam a vetorização por IA.
* **Normalização de Nulos:** Implementação de comparadores `= ~NULL` para evitar falhas de restrição UNIQUE em campos dimensionais como Sub-áreas e Especialidades.
* **Busca Transversal:** Uso de XPaths absolutos para resgatar o `lattes_id` da raiz do documento enquanto o loop de extração percorre nós filhos (Artigos ou Áreas).

## 5. Orquestração Master
Foi desenvolvido o `workflow_master.hwf`, que atua como o maestro do processo:
* **Health Check:** Verifica se o container PostgreSQL está online antes de iniciar.
* **Controle de Fluxo:** Gerencia as dependências entre os pipelines.
* **Gestão de Erros:** Interrompe a execução (Abort) caso qualquer etapa crítica falhe, protegendo a integridade do banco.

## 6. Próximos Passos (Roadmap)
* **Vetorização:** Integração com Python/LangChain para gerar embeddings dos títulos e resumos.
* **Busca Textual (FTS):** Implementação de Triggers nativos no PostgreSQL para atualização da coluna `tsvector`.
* **API Backend:** Desenvolvimento da camada de serviço em FastAPI para consumo dos dados processados.