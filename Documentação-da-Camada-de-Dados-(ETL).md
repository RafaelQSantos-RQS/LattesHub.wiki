Esta seção documenta a implementação da Sprint de ETL, responsável pela extração, transformação e carga dos dados provenientes da plataforma Lattes e de métricas governamentais para o ecossistema do **LattesHub**.

## 1. Visão Geral
O objetivo desta etapa foi construir um motor de ingestão robusto capaz de processar múltiplos arquivos XML do currículo Lattes e arquivos CSV governamentais (Qualis CAPES). A solução normaliza as informações e popula um banco de dados relacional PostgreSQL, preparando o terreno para cruzamentos analíticos, buscas semânticas e o grafo de conhecimento acadêmico.

## 2. Stack Tecnológica
* **Apache Hop:** Orquestrador de dados e ferramenta de ETL para processamento de arquivos em lote (XML e CSV).
* **PostgreSQL 17 + pgvector:** Banco de dados relacional dimensionado com suporte a vetores para IA.
* **VTD-XML Engine:** Motor de parsing utilizado internamente pelo Hop para navegação não-extrativa em arquivos XML, garantindo alta performance e baixo consumo de memória RAM.

## 3. Arquitetura de Dados e Idempotência
A solução foi desenhada sob o princípio da **Idempotência**. Através da transformação `Insert / Update`, o sistema garante que múltiplas execuções sobre os mesmos arquivos não gerem duplicidade, apenas atualizem registros existentes ou insiram novos dados.

### Ordem de Execução (Integridade Referencial):
1.  **pipeline_qualis.hpl**: Ingestão do arquivo CSV contendo a dimensão oficial do Qualis Periódicos (CAPES).
2.  **pipeline_instituicoes.hpl**: Cadastra a dimensão de instituições de ensino/pesquisa.
3.  **pipeline_pesquisadores.hpl**: Cadastra os dados biográficos dos pesquisadores (Fato principal).
4.  **pipeline_areas_dimensao.hpl** e **pipeline_areas_relacionamento.hpl**: Resolve a hierarquia do CNPq e o relacionamento N:N entre pesquisadores e áreas de conhecimento.
5.  **pipeline_producoes_artigos.hpl**: Ingestão da produção bibliográfica (Fato), garantindo a ligação do artigo com o pesquisador e preparando o campo para o cruzamento posterior com o Qualis.

## 4. Destaques Técnicos da Implementação
* **Higienização de Chaves de Ligação:** Remoção programática de caracteres de formatação (como hífens no ISSN) usando transformações `Replace in string` durante a carga. Isso garante o *match* exato entre o ISSN preenchido manualmente no Lattes e a lista oficial do Qualis.
* **Sanitização de Dados:** Aplicação de operações de string para remover caracteres de controle (`\r`, `\n`, `\t`) e sujeiras de encoding (`&amp;`) que prejudicam a vetorização por IA.
* **Normalização de Nulos:** Implementação de regras para lidar com campos dimensionais vazios, evitando falhas de restrição UNIQUE.
* **Busca Transversal:** Uso de XPaths absolutos (ex: `../../../../@NUMERO-IDENTIFICADOR`) para resgatar o `lattes_id` da raiz do documento XML enquanto o loop de extração percorre nós filhos (Artigos ou Áreas).

## 5. Orquestração Master
Foi desenvolvido o `workflow_master.hwf`, que atua como o maestro de todo o processo de carga:
* **Health Check Inicial:** Verifica se o container do PostgreSQL está online antes de iniciar a leitura dos arquivos.
* **Controle de Fluxo e Dependência:** Gerencia a ordem exata de execução dos pipelines para não quebrar as chaves estrangeiras (ex: o Qualis deve carregar antes de iniciar a carga de Instituições).
* **Gestão de Erros (Abort):** Interrompe a execução geral imediatamente caso qualquer etapa crítica falhe, emitindo logs e protegendo a integridade dos dados no banco.

## 6. Próximos Passos (Roadmap)
* **Vetorização (Fase 2):** Criação de script Python utilizando a API da OpenAI (modelo `text-embedding-3-small`) para gerar embeddings dos títulos dos artigos e povoar a tabela `vetores`.
* **Busca Textual (FTS):** Implementação de Triggers nativos no PostgreSQL para atualização contínua da coluna `tsvector`.
* **API Backend:** Desenvolvimento da camada de serviço em FastAPI (SQLAlchemy/SQLModel) para exposição eficiente da *View* consolidada de produções e consumo pelo frontend.