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



