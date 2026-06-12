# Product Backlog - LattesHub

## Visao do Produto

O LattesHub e uma plataforma de busca e analise de producoes cientificas a partir de curriculos Lattes em XML. O produto deve orquestrar o ETL dos dados, persistir informacoes em banco relacional e vetorial, disponibilizar uma API REST, permitir buscas textuais e semanticas em uma interface web e gerar dados analiticos para consumo em ferramentas de BI.

**Deploy em producao:** https://latteshub-frontend.onrender.com (Render + Supabase)

## Objetivos do Produto

- Centralizar dados de pesquisadores e producoes cientificas extraidos do Curriculo Lattes.
- Permitir busca textual com Full-Text Search sobre titulos e dados das producoes.
- Permitir busca semantica com embeddings e pgvector.
- Expor uma API REST desacoplada para consumo pelo front-end.
- Disponibilizar interface web responsiva para consulta e filtros.
- Gerar arquivos CSV em estrutura analitica para dashboards no Power BI.
- Registrar o desenvolvimento usando Scrum, com backlog, sprint planning, kanban, burndown, review e retrospectiva.

## Criterios de Priorizacao

- **Must**: necessario para atender diretamente ao enunciado do professor ou para viabilizar outra entrega.
- **Should**: importante para a qualidade da solucao, mas pode ser simplificado se houver restricao de tempo.
- **Could**: melhoria desejavel, sem bloquear a entrega principal.

## Product Backlog

| ID | Prioridade | Epic | Historia do Usuario / Item de Backlog | Criterios de Aceitacao | Estimativa |
| --- | --- | --- | --- | --- | --- |
| PB01 | Must | Scrum e Documentacao | Como equipe, queremos registrar a visao do produto e o Product Backlog para transformar os requisitos em trabalho priorizado. | Backlog publicado na wiki; itens priorizados; historias possuem criterios de aceitacao; itens ligados as sprints previstas. | 3 SP |
| PB02 | Must | Scrum e Documentacao | Como equipe, queremos manter registros Scrum semanais para evidenciar a conducao do processo. | Ha registro de Sprint Planning, meta da sprint, Planning Poker/estimativas, quadro Kanban, burndown, Daily Scrum, Sprint Review e Retrospective. | 5 SP |
| PB03 | Must | Analise e Projeto | Como equipe, queremos documentar a descricao do sistema para alinhar problema, objetivos, atores e escopo. | Documento contem visao geral, problema resolvido, objetivos funcionais e nao funcionais; publicado na wiki. | 3 SP |
| PB04 | Must | Analise e Projeto | Como equipe, queremos especificar requisitos em historias de usuario com criterios de aceitacao. | Historias cobrem importacao XML, busca textual, busca semantica, visualizacao de pesquisador, filtros, embeddings, exportacao CSV, dashboards, API e front-end. | 5 SP |
| PB05 | Must | Analise e Projeto | Como equipe, queremos documentar casos de uso para os principais fluxos do sistema. | Casos de uso cobrem importar XML, realizar busca textual, realizar busca semantica e exportar dados analiticos; fluxos principais, alternativos e excecoes descritos. | 5 SP |
| PB06 | Must | Analise e Projeto | Como equipe, queremos definir o projeto arquitetural para orientar a implementacao. | Arquitetura em camadas documentada; tecnologias definidas para ETL, banco, backend, frontend e BI; diagrama publicado. | 5 SP |
| PB07 | Must | Analise e Projeto | Como equipe, queremos criar o prototipo de media fidelidade da interface para validar a experiencia de busca. | Prototipo possui header, busca, tabs, resultados e filtros; link ou imagens publicados na wiki. | 5 SP |
| PB08 | Must | Banco de Dados | Como desenvolvedor, quero modelar o banco relacional para armazenar pesquisadores, producoes, instituicoes e areas. | MER publicado; tabelas principais definidas; chaves primarias e estrangeiras especificadas; relacionamentos validados. | 5 SP |
| PB09 | Must | Banco de Dados | Como desenvolvedor, quero configurar PostgreSQL/Supabase com pgvector para suportar dados relacionais e vetoriais. | Extensao vector habilitada; tabelas criadas; tabela de vetores possui campo VECTOR; ambiente local documentado. | 8 SP |
| PB10 | Must | Infraestrutura | Como desenvolvedor, quero executar o ambiente em Docker Compose para padronizar o desenvolvimento. | Container do banco sobe localmente; variaveis de ambiente documentadas; volume de persistencia configurado; instrucao de execucao publicada. | 5 SP |
| PB11 | Must | ETL | Como administrador, quero importar XMLs do Lattes para popular a base do sistema. | Pipeline aceita XML valido; extrai dados relevantes; persiste pesquisadores e producoes no PostgreSQL; erros de XML invalido sao tratados. | 13 SP |
| PB12 | Must | ETL | Como equipe, queremos orquestrar o ETL com Apache Hop para atender a camada de orquestracao de dados. | Codigo/projeto Apache Hop versionado no Git; fluxo de extracao, transformacao e carga documentado; execucao reproduzivel. | 13 SP |
| PB13 | Should | ETL | Como gestor, quero enriquecer os dados com fontes externas, como Qualis CAPES, DOI, grupos de pesquisa ou JCR. | Pelo menos uma fonte externa e prevista ou integrada; origem dos dados documentada; campos enriquecidos aparecem no banco ou no plano de evolucao. | 8 SP |
| PB14 | Must | Embeddings e IA | Como administrador, quero gerar embeddings automaticamente para as producoes importadas. | Texto base usa titulo, resumo e palavras-chave; embeddings sao gerados para producoes elegiveis; vetores sao armazenados com modelo utilizado. | 8 SP |
| PB15 | Must | Backend/API | Como desenvolvedor, quero criar a API REST em Python para desacoplar backend e frontend. | API exposta em JSON; endpoints documentados; conexao com banco configurada; erros retornam respostas padronizadas. | 8 SP |
| PB16 | Must | Backend/API | Como usuario, quero pesquisar producoes por titulo ou termo textual para encontrar resultados literais relevantes. | Endpoint de busca textual implementa PostgreSQL Full-Text Search; resultados sao ordenados por relevancia; busca sem resultado retorna lista vazia e mensagem adequada. | 8 SP |
| PB17 | Must | Backend/API | Como usuario, quero realizar busca semantica para encontrar producoes relacionadas ao significado da consulta. | Endpoint gera embedding da consulta; executa busca vetorial no pgvector; retorna producoes similares com pontuacao/distancia; trata falha da API de embeddings. | 13 SP |
| PB18 | Must | Backend/API | Como usuario, quero visualizar dados de um pesquisador e suas producoes associadas. | Endpoint lista pesquisador por id; retorna dados cadastrais, instituicao, area e producoes vinculadas; caso inexistente retorna 404. | 5 SP |
| PB19 | Must | Backend/API | Como usuario, quero filtrar resultados por tipo de producao para refinar minha pesquisa. | API aceita filtros como artigos, eventos e livros; filtros podem ser combinados com busca textual ou semantica; resultados preservam ordenacao adequada. | 5 SP |
| PB20 | Must | Backend/API | Como desenvolvedor, quero documentar a API para que o front-end consiga consumi-la corretamente. | Swagger/OpenAPI disponivel; pagina ou secao de documentacao publicada; exemplos de requisicao e resposta para endpoints principais. | 3 SP |
| PB21 | Must | Backend/API | Como equipe, queremos testes para demonstrar a solucao de backend. | Testes cobrem CRUD basico, listagem de producoes por pesquisador, busca textual e busca semantica com mock quando necessario; instrucoes de execucao documentadas. | 8 SP |
| PB22 | Must | Frontend | Como usuario, quero acessar a plataforma pelo navegador para realizar consultas. | Aplicacao Angular executa localmente e em producao (Render); tela principal possui campo de busca, selecao de modo textual/semantico e area de resultados; layout responsivo. | 8 SP |
| PB23 | Must | Frontend | Como usuario, quero visualizar resultados de busca com informacoes relevantes das producoes. | Cada resultado exibe titulo, tipo, ano, pesquisador e resumo quando disponivel; estados de carregamento, vazio e erro implementados. | 5 SP |
| PB24 | Must | Frontend | Como usuario, quero aplicar filtros por tipo de producao para navegar melhor pelos resultados. | Interface permite selecionar tipos de producao; filtros atualizam a busca; filtros ativos ficam visiveis e podem ser limpos. | 5 SP |
| PB25 | Should | Frontend | Como usuario, quero abrir detalhes do pesquisador para entender sua producao cientifica. | Tela ou painel de detalhes mostra dados do pesquisador, instituicao, areas e lista de producoes; navegacao de retorno clara. | 5 SP |
| PB26 | Must | BI e Exportacao | Como analista, quero exportar dados analiticos em CSV para construir relatorios no Power BI. | Backend gera CSVs; dimensoes incluem Quadrienio-Ano e Pesquisador; fato de producao cientifica gerado; arquivos documentados. | 8 SP |
| PB27 | Must | BI e Exportacao | Como gestor, quero visualizar dashboards no Power BI para analisar a producao cientifica. | Arquivo Power BI entregue; painel possui graficos e tabelas; dados carregam a partir dos CSVs; principais KPIs documentados. | 8 SP |
| PB28 | Should | BI e Exportacao | Como gestor, quero analisar producoes por ano, tipo, pesquisador, area e instituicao para apoiar decisoes. | Dashboard permite segmentacao por dimensoes principais; metricas de quantidade de producoes e distribuicao temporal disponiveis. | 5 SP |
| PB29 | Must | Entrega e Demonstracao | Como equipe, queremos gravar um video demonstrando a solucao para evidenciar o funcionamento do produto. | Video apresenta fluxo de busca, filtros, detalhes de resultados e integracao com API; link publicado no Git/wiki. | 3 SP |
| PB30 | Must | Entrega e Demonstracao | Como equipe, queremos apresentar todos os artefatos finais do projeto para avaliacao. | Wiki consolidada; codigo no Git; artefatos Scrum publicados; API, frontend, ETL e Power BI demonstraveis. | 5 SP |
| PB31 | Should | Divulgacao Tecnica | Como equipe, queremos publicar artigos no LinkedIn explicando aprendizados e solucoes tecnicas do projeto. | Artigos cobrem FTS, NLP/FastAPI ou solucao final; links registrados na wiki. | 3 SP |
| PB32 | ✅ Done | Evolucao | Como usuario, quero uma resposta generativa baseada nos resultados recuperados para evoluir o sistema para RAG. | Pagina `/agente` implementada e disponivel em producao; agente responde perguntas em linguagem natural baseado na base de dados via busca semantica e LLM. | 8 SP |

## Sugestao de Organizacao por Sprints

| Sprint | Meta | Itens sugeridos |
| --- | --- | --- |
| Sprint I - Projeto | Consolidar analise, especificacao e arquitetura do produto. | PB01, PB02, PB03, PB04, PB05, PB06, PB07, PB08 |
| Sprint II - ETL e Dados | Construir a camada de orquestracao de dados e preparar banco relacional/vetorial. | PB09, PB10, PB11, PB12, PB13, PB14 |
| Sprint III - Backend | Implementar API REST, busca textual, busca semantica, documentacao e testes. | PB15, PB16, PB17, PB18, PB19, PB20, PB21 |
| Sprint IV - Frontend | Entregar interface web em Next.js consumindo a API. | PB22, PB23, PB24, PB25, PB29 |
| Sprint V - BI e Fechamento | Gerar dados analiticos, entregar painel Power BI e consolidar apresentacao final. | PB26, PB27, PB28, PB30, PB31, PB32 |

## Definicao de Pronto

Um item do backlog so deve ser considerado pronto quando:

- Codigo ou documento estiver versionado no Git/wiki.
- Criterios de aceitacao estiverem atendidos.
- Execucao ou validacao estiver documentada.
- Evidencias forem registradas quando o item fizer parte de entrega Scrum.
- Nao houver erro conhecido que impeca a demonstracao do fluxo principal.

## Riscos e Dependencias

- A busca semantica depende da disponibilidade de uma API/modelo de embeddings e de credenciais configuradas.
- O desempenho das buscas depende de indices adequados no PostgreSQL e pgvector.
- A qualidade dos resultados depende da consistencia dos XMLs Lattes e do tratamento de campos ausentes.
- A entrega do Power BI depende da estabilidade do formato dos CSVs gerados pelo backend.
- As estimativas devem ser recalibradas no Planning Poker de cada sprint.
