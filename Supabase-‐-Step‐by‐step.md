## Antes de seguir com os steps abaixo, atente-se a essa observação

Se o banco já estiver funcionando, os únicos comandos que você precisará rodar no CLI da sua máquina após a instalação do supabase são:

```bash
supabase start

# Geralmente o start já aplica as migrations, mas por garantia
supabase db reset

```



## Instalar o supabase no windows via powershell

```powershell
# Se não tiver o scoop, instale-o primeiro:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
iwr -useb get.scoop.sh | iex

# Com o scoop instalado, adicione o bucket do supabase e instale:
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase

```

Com a CLI instalada, você vai para a pasta do seu projeto no terminal e digite:

```bash
supabase init

```
Vai ser criado uma pasta **"supabase"** na raiz do projeto

Após rodar o comando acima, faça um start do supabase:

```bash
supabase start

```
## Após a instalação do supabase no docker, as seguintes informações aparecerão no seu bash:

```bash
 ✔ studio Pulled                                                                                                 196.1s
 ✔ storage-api Pulled                                                                                            207.1s
 ✔ postgrest Pulled                                                                                                5.4s
 ✔ logflare Pulled                                                                                               169.7s
 ✔ vector Pulled                                                                                                 140.7s
 ✔ imgproxy Pulled                                                                                               102.3s
 ✔ postgres-meta Pulled                                                                                          101.0s
 ✔ mailpit Pulled                                                                                                 20.5s
 ✔ gotrue Pulled                                                                                                  70.6s
 ✔ postgres Pulled                                                                                               219.2s
 ✔ realtime Pulled                                                                                               186.7s
 ✔ edge-runtime Pulled                                                                                           195.4s
 ✔ kong Pulled                                                                                                   118.3s

```

Informações de conexão:

```bash
Started supabase local development setup.

╭──────────────────────────────────────╮
│ 🔧 Development Tools                 │
├─────────┬────────────────────────────┤
│ Studio  │ http://127.0.0.1:54323     │
│ Mailpit │ http://127.0.0.1:54324     │
│ MCP     │ http://127.0.0.1:54321/mcp │
╰─────────┴────────────────────────────╯

╭──────────────────────────────────────────────────────╮
│ 🌐 APIs                                              │
├────────────────┬─────────────────────────────────────┤
│ Project URL    │ http://127.0.0.1:54321              │
│ REST           │ http://127.0.0.1:54321/rest/v1      │
│ GraphQL        │ http://127.0.0.1:54321/graphql/v1   │
│ Edge Functions │ http://127.0.0.1:54321/functions/v1 │
╰────────────────┴─────────────────────────────────────╯

╭───────────────────────────────────────────────────────────────╮
│ ⛁ Database                                                    │
├─────┬─────────────────────────────────────────────────────────┤
│ URL │ postgresql://postgres:postgres@127.0.0.1:54322/postgres │
╰─────┴─────────────────────────────────────────────────────────╯

╭──────────────────────────────────────────────────────────────╮
│ 🔑 Authentication Keys                                       │
├─────────────┬────────────────────────────────────────────────┤
│ Publishable │ sb_publishable_ACJWlzQHlZjBrEguHvfOxg_3BJgxAaH │
│ Secret      │ sb_secret_N7UND0UgjKTVK-Uodkm0Hg_xSvEMPvz      │
╰─────────────┴────────────────────────────────────────────────╯

╭───────────────────────────────────────────────────────────────────────────────╮
│ 📦 Storage (S3)                                                               │
├────────────┬──────────────────────────────────────────────────────────────────┤
│ URL        │ http://127.0.0.1:54321/storage/v1/s3                             │
│ Access Key │ 625729a08b95bf1b7ff351a663f3a23c                                 │
│ Secret Key │ 850181e4652dd023b7a98c58ae0d2d34bd487ee0cc3254aed6eda37307425907 │
│ Region     │ local                                                            │
╰────────────┴──────────────────────────────────────────────────────────────────╯
```

Abra o navegador e acesse: [http://127.0.0.1:54323](https://github.com/RafaelQSantos-RQS/LattesHub/wiki/_new).
Você verá a interface do Supabase Dashboard. É aqui que você vai gerenciar tudo visualmente.

## Ativando o pgvector e criando tabelas

Você só precisa colar esse código no SQL Editor do supabase e rodar sem o RLS para testar o funcionamento:

```sql
-- 1. Habilitar extensões necessárias
CREATE EXTENSION IF NOT EXISTS vector;

-- 2. Criar tabelas que não possuem dependências (FKs) primeiro
CREATE TABLE INSTITUICOES (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    sigla VARCHAR(50),
    estado VARCHAR(50)
);

CREATE TABLE AREAS_CONHECIMENTO (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    grande_area VARCHAR(255)
);

-- 3. Criar a tabela de PESQUISADORES (depende de Instituições)
CREATE TABLE PESQUISADORES (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    cpf VARCHAR(14),
    lattes_id VARCHAR(50),
    email VARCHAR(255),
    instituicao_id BIGINT REFERENCES INSTITUICOES(id),
    area_atuacao VARCHAR(255),
    resumo TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 4. Criar a tabela de PRODUCOES (depende de Pesquisadores)
CREATE TABLE PRODUCOES (
    id BIGSERIAL PRIMARY KEY,
    pesquisador_id BIGINT REFERENCES PESQUISADORES(id) ON DELETE CASCADE,
    titulo TEXT NOT NULL,
    tipo_producao VARCHAR(100),
    doi VARCHAR(100),
    revista VARCHAR(255),
    evento VARCHAR(255),
    ano INTEGER,
    resumo TEXT,
    palavras_chave TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 5. Criar a tabela de VETORES (depende de Produções)
CREATE TABLE VETORES (
    id BIGSERIAL PRIMARY KEY,
    producao_id BIGINT UNIQUE REFERENCES PRODUCOES(id) ON DELETE CASCADE,
    embedding VECTOR(1536), -- Ajuste o número se usar outro modelo que não OpenAI
    modelo_embedding VARCHAR(100),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 6. Tabela de ligação (Muitos-para-Muitos)
CREATE TABLE PESQUISADOR_AREAS (
    pesquisador_id BIGINT REFERENCES PESQUISADORES(id) ON DELETE CASCADE,
    area_id BIGINT REFERENCES AREAS_CONHECIMENTO(id) ON DELETE CASCADE,
    PRIMARY KEY (pesquisador_id, area_id)
);

-- ==========================================
-- CONFIGURAÇÃO DE SEGURANÇA (RLS)
-- ==========================================

-- Habilitar RLS em todas
ALTER TABLE INSTITUICOES ENABLE ROW LEVEL SECURITY;
ALTER TABLE AREAS_CONHECIMENTO ENABLE ROW LEVEL SECURITY;
ALTER TABLE PESQUISADORES ENABLE ROW LEVEL SECURITY;
ALTER TABLE PRODUCOES ENABLE ROW LEVEL SECURITY;
ALTER TABLE VETORES ENABLE ROW LEVEL SECURITY;
ALTER TABLE PESQUISADOR_AREAS ENABLE ROW LEVEL SECURITY;

-- Criar políticas de acesso (Apenas Leitura Pública para este exemplo)
CREATE POLICY "Acesso público de leitura" ON INSTITUICOES FOR SELECT USING (true);
CREATE POLICY "Acesso público de leitura" ON AREAS_CONHECIMENTO FOR SELECT USING (true);
CREATE POLICY "Acesso público de leitura" ON PESQUISADORES FOR SELECT USING (true);
CREATE POLICY "Acesso público de leitura" ON PRODUCOES FOR SELECT USING (true);
CREATE POLICY "Acesso público de leitura" ON VETORES FOR SELECT USING (true);
CREATE POLICY "Acesso público de leitura" ON PESQUISADOR_AREAS FOR SELECT USING (true);

```

Assim que você rodar esse script, o menu "Table Editor" do Supabase mostrará todas as tabelas e você poderá inserir dados manualmente por lá para testar.

O Supabase vai expor automaticamente endpoints como [http://127.0.0.1:54321/rest/v1/pesquisadores](http://127.0.0.1:54321/rest/v1/pesquisadores) para você usar no seu código.

Esquema do banco de dados no supabase:

<img width="1200" height="600" alt="supabase-schema-default" src="https://github.com/user-attachments/assets/4af48853-5353-4eed-94f4-42cb0ca75b29" />



