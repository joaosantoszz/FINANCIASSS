# Deploy no Railway

Este projeto foi adaptado para Railway usando Next.js em modo `standalone` e Dockerfile.

## O que foi ajustado

- `next.config.mjs` agora usa `output: "standalone"`.
- `package.json` roda `node .next/standalone/server.js` em produção.
- `Dockerfile` compila o app com `pnpm` e sobe só a saída standalone.
- `railway.toml` força o builder Dockerfile e define healthcheck em `/api/health`.
- `lib/db.ts` não derruba mais o build quando `DATABASE_URL` ainda não existe.
- Páginas do App Router foram marcadas como dinâmicas para não tentar consultar banco durante pré-renderização.
- Corrigidas queries de criação/edição que estavam com validações dentro do SQL.

## Variáveis obrigatórias no Railway

No serviço do app, vá em `Variables` e adicione:

```env
DATABASE_URL=sua_url_do_neon_ou_postgres_com_ssl
SESSION_SECRET=uma_frase_grande_aleatoria_para_assinar_cookie
NEXT_TELEMETRY_DISABLED=1
```

Se você continuar usando Neon, cole a URL do Neon em `DATABASE_URL`.

## Banco de dados

Se o banco já existe e já tem suas tabelas, mantenha como está.

Se for banco vazio, rode `db/schema.sql` no SQL editor do Neon/Postgres antes de abrir o app.

Se você já tinha o banco antigo e só precisa das tabelas novas, rode `db/migrations.sql`.

## Deploy sem GitHub, pelo terminal

Dentro da pasta do projeto:

```bash
npm install -g @railway/cli
railway login
railway init
railway up
```

Depois, no painel do Railway, gere o domínio público em `Settings > Networking > Generate Domain`.

## Deploy com GitHub

Suba este projeto para um repositório e no Railway escolha `Deploy from GitHub repo`.

O Railway deve detectar o `Dockerfile`. No log deve aparecer que ele está usando Dockerfile.


## Correção aplicada para Railway

Este pacote usa pnpm, mas o Railway roda em ambiente CI. Em CI, o pnpm tenta usar lockfile congelado por padrão quando o comando usa `--frozen-lockfile`.

Como o `package.json` tinha dependências novas que ainda não estavam sincronizadas no `pnpm-lock.yaml`, o build falhava com:

```txt
ERR_PNPM_OUTDATED_LOCKFILE Cannot install with frozen-lockfile
```

O Dockerfile foi ajustado para:

```dockerfile
RUN pnpm install --no-frozen-lockfile
```

Assim o Railway consegue instalar e atualizar a resolução das dependências durante o build.
