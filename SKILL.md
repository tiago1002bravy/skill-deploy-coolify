---
name: deploy-coolify
description: Provisiona projeto completo no Coolify (Postgres + backend + frontend) a partir de 2 repos GitHub (frontend e backend, podem ser privados) com DNS Cloudflare. Faz tudo via API — criação do projeto, banco, aplicações, env vars, volumes persistentes, domínios e deploy. Use quando o usuário pedir para publicar/deployar um sistema separado em frontend + backend + banco no Coolify, ou disser "cria deploy no coolify", "sobe esse projeto no coolify", "configura coolify para esse repo", "/deploy-coolify".
---

# /deploy-coolify — Deploy completo Coolify (fullstack separado)

Skill que automatiza criação de um projeto **frontend + backend + Postgres** no Coolify a partir de 2 repos GitHub (privados ou públicos), com DNS Cloudflare opcional, SSL Let's Encrypt automático e sem precisar apertar botão na UI.

---

## Quando acionar

- "cria o deploy no coolify"
- "sobe esse projeto pro coolify"
- "configura coolify pra esses 2 repos"
- "/deploy-coolify"
- "publica frontend e backend no coolify"

## Pré-requisitos que você DEVE coletar antes de executar

1. **URL dos 2 repos GitHub** (frontend e backend)
2. **Domínios** (ex: `app.exemplo.com` + `api.app.exemplo.com`)
3. **Token Coolify API** (usuário gera em `Keys & Tokens → API tokens`)
4. **URL do Coolify** (ex: `http://1.2.3.4:8000`)
5. **server_uuid** (`GET /api/v1/servers`)
6. **GitHub App UUID no Coolify** (`GET /api/v1/github-apps` — NUNCA a "Public GitHub" para repos privados)
7. **Cloudflare token** + zone_id (se for DNS automático)
8. **Credenciais do banco** (user/password/db — pode gerar aleatório)
9. **Volume persistente?** Se tem upload, backend precisa volume

Se faltar qualquer item, PERGUNTE. Não invente defaults.

---

## Fluxo de execução (ordem importa)

### 1. Validar autorização explícita
Mexe em infra compartilhada. Confirme:
- "Posso criar projeto, Postgres e 2 apps no Coolify?"
- "Posso criar DNS records no Cloudflare?"
- "Posso adicionar deploy keys/GitHub App nos repos?"

Sem confirmação, NÃO execute POSTs.

### 2. Criar projeto Coolify
```
POST /api/v1/projects
{ "name": "Nome", "description": "..." }
```

### 3. Criar Postgres
```
POST /api/v1/databases/postgresql
{
  "project_uuid": "...",
  "server_uuid": "...",
  "environment_name": "production",
  "name": "postgres-slug",
  "image": "postgres:16-alpine",
  "postgres_user": "slug",
  "postgres_password": "<random 40 hex>",
  "postgres_db": "slug",
  "is_public": false,
  "instant_deploy": false
}
```
Resposta inclui `internal_db_url`. Depois `GET /api/v1/databases/<uuid>/start`.

### 4. Criar as 2 aplicações — endpoint CORRETO por tipo de repo

**Privados (com GitHub App):**
```
POST /api/v1/applications/private-github-app
{
  "project_uuid": "...",
  "server_uuid": "...",
  "environment_name": "production",
  "github_app_uuid": "<uuid app>",
  "name": "backend",
  "git_repository": "owner/repo",
  "git_branch": "main",
  "ports_exposes": "3000",
  "build_pack": "dockerfile",
  "domains": "https://api.dominio.com",
  "instant_deploy": false
}
```

**Públicos:**
```
POST /api/v1/applications/public
```

### 5. Env vars (POST por chave)
```
POST /api/v1/applications/<uuid>/envs
{ "key": "DATABASE_URL", "value": "...", "is_preview": false, "is_literal": true }
```

⚠️ Não tem PUT de bulk. POST na mesma chave cria duplicata. Use GET antes.
⚠️ API não aceita `is_build_time`. NEXT_PUBLIC_* precisa hardcode em next.config.mjs.

### 6. Volume persistente (se aplicável)
```
POST /api/v1/applications/<uuid>/storages
{ "type": "persistent", "name": "uploads", "mount_path": "/data/uploads" }
```
⚠️ Único `type` válido é `"persistent"`.

### 7. Disparar deploy
```
POST /api/v1/deploy?uuid=<app>&force=false
```
Banco primeiro (aguardar `running:healthy`), depois as apps.

### 8. DNS Cloudflare
```
POST /zones/<zone>/dns_records
{ "type": "A", "name": "app", "content": "<ip>", "proxied": false, "ttl": 300 }
```
⚠️ `proxied:false` na primeira vez (Let's Encrypt valida direto no IP).

### 9. Migrations/seed
Adicione `entrypoint.sh` no backend que roda `prisma db push` + seed antes do server (Coolify API não tem exec).

```sh
#!/bin/sh
set -e
npx prisma db push --skip-generate --accept-data-loss || true
npx tsx prisma/seed.ts || true
exec node server.js
```

E no Dockerfile:
```dockerfile
COPY entrypoint.sh /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh
CMD ["/app/entrypoint.sh"]
```

---

## 15 ERROS comuns (leitura obrigatória)

### #1 — "could not read Username for 'https://github.com'"
**Causa:** Endpoint `/applications/public` com repo privado.
**Fix:** Use `/applications/private-github-app` + `github_app_uuid`.

### #2 — `build_pack: nixpacks` default quebra Next.js + Prisma
**Causa:** UI do Coolify cria com nixpacks por padrão. Nixpacks não roda `prisma generate` nem copia binários.
**Fix:** Sempre `"build_pack": "dockerfile"` no POST de criação.

### #3 — `Domain conflicts detected` ao fazer PATCH
**Causa:** Domínio ainda preso a outra app.
**Fix:** Delete a app antiga antes OU use `"force_domain_override": true`.

### #4 — `instant_deploy: true` dispara deploy cego
**Causa:** Deploy começa antes de você configurar envs/volume.
**Fix:** Sempre `false`. Disparar manual depois.

### #5 — Múltiplos deploys enfileirados
**Causa:** Disparou `/deploy` várias vezes. Ficam `in_progress` (errado) + `queued` atrás (certos) presos.
**Fix:** `GET /deployments/applications/<uuid>` → cancel com `POST /deployments/<deploy_uuid>/cancel`.

### #6 — `NEXT_PUBLIC_*` vazio no bundle final
**Causa:** Next inlina no build. Runtime-only não funciona. Coolify não tem `is_build_time`.
**Fix:** `next.config.mjs`:
```js
env: { NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL || "https://fallback" }
```

### #7 — Env vars duplicadas
**Causa:** POST 2x cria 2 linhas da mesma chave.
**Fix:** GET antes. Se existe, PATCH `/envs/<uuid>` em vez de POST.

### #8 — `COPY ... 2>/dev/null || true` no Dockerfile
**Causa:** COPY não processa shell operators. String virou path inválido.
**Fix:** Remova. Ou garanta que o source existe.

### #9 — Pasta `public/` não existe no repo Next.js
**Causa:** Next cria `public/` mas não commita. Dockerfile COPY falha.
**Fix:** `mkdir public && touch public/.gitkeep` e commite.

### #10 — Cookies NextAuth não compartilham entre subdomínios
**Causa:** Frontend `app.ex.com` e backend `api.app.ex.com` sem cookie domain.
**Fix:**
```js
cookies: {
  sessionToken: {
    options: { domain: ".ex.com", secure: true, sameSite: "lax" }
  }
}
```
E `NEXTAUTH_SECRET` **idêntico** nos 2 serviços.

### #11 — Imagem Docker gigante (1GB+) sem `output: standalone`
**Causa:** Dockerfile copia node_modules inteiro.
**Fix:** `next.config.mjs`: `output: "standalone"`. Copie só `.next/standalone` + `.next/static`.
**Exceção:** Se precisa rodar `prisma` CLI/seed no runtime (entrypoint), desabilite standalone ou copie também `node_modules/prisma` e `node_modules/.bin`.

### #12 — Prisma Client faltando no runtime
**Causa:** Imagem final não tem `.prisma/` e `@prisma/`.
**Fix:**
```dockerfile
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=builder /app/node_modules/@prisma ./node_modules/@prisma
```
E `RUN npx prisma generate` no stage builder.

### #13 — Postgres `exited:unhealthy` após criar
**Causa:** `instant_deploy:false` criou mas não subiu.
**Fix:** `GET /api/v1/databases/<uuid>/start`.

### #14 — Deploy key "already in use"
**Causa:** GitHub bloqueia mesma SSH pub key em 2 repos.
**Fix:** Use GitHub App (1 app cobre N repos). Se usar Deploy Key, 1 chave por repo.

### #15 — `"type": "volume"` inválido em /storages
**Causa:** Tentou `type:"volume"` ou `type:"bind"`.
**Fix:** Único valor aceito é `"type": "persistent"`.

---

## Template Dockerfile (Next.js 15 + Prisma com migrations automáticas)

```dockerfile
FROM node:20-alpine
RUN apk add --no-cache libc6-compat openssl bash
WORKDIR /app

COPY package.json package-lock.json* ./
COPY prisma ./prisma
RUN npm install --no-audit --no-fund

COPY . .
RUN npx prisma generate
RUN npm run build

ENV NODE_ENV=production
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
RUN mkdir -p /data/uploads

COPY entrypoint.sh /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh

EXPOSE 3000
CMD ["/app/entrypoint.sh"]
```

---

## Template Dockerfile (Next.js standalone, sem migrations no container)

```dockerfile
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app
COPY package.json package-lock.json* ./
COPY prisma ./prisma
RUN npm install --no-audit --no-fund

FROM node:20-alpine AS builder
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npx prisma generate
RUN npm run build

FROM node:20-alpine AS runner
RUN apk add --no-cache libc6-compat openssl
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
RUN addgroup -g 1001 -S nodejs && adduser -S nextjs -u 1001
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
COPY --from=builder --chown=nextjs:nodejs /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/prisma ./prisma
COPY --from=builder --chown=nextjs:nodejs /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=builder --chown=nextjs:nodejs /app/node_modules/@prisma ./node_modules/@prisma
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## Endpoints Coolify API (referência rápida)

| Recurso | Endpoint |
|---|---|
| Criar projeto | `POST /api/v1/projects` |
| Listar projetos | `GET /api/v1/projects` |
| Listar servers | `GET /api/v1/servers` |
| Listar GitHub Apps | `GET /api/v1/github-apps` |
| Criar Postgres | `POST /api/v1/databases/postgresql` |
| Start database | `GET /api/v1/databases/<uuid>/start` |
| Criar app (privado) | `POST /api/v1/applications/private-github-app` |
| Criar app (público) | `POST /api/v1/applications/public` |
| PATCH app | `PATCH /api/v1/applications/<uuid>` |
| Delete app | `DELETE /api/v1/applications/<uuid>` |
| Env vars | `GET/POST/PATCH/DELETE /api/v1/applications/<uuid>/envs` |
| Storages | `GET/POST /api/v1/applications/<uuid>/storages` |
| Disparar deploy | `POST /api/v1/deploy?uuid=<app>&force=<bool>` |
| Listar deploys | `GET /api/v1/deployments/applications/<uuid>?take=5` |
| Cancelar deploy | `POST /api/v1/deployments/<deploy_uuid>/cancel` |
| Status apps | `GET /api/v1/applications` |

Header: `Authorization: Bearer <coolify_token>`

---

## Checklist final

- [ ] Postgres `running:healthy`
- [ ] Backend `running:healthy` + `curl https://api.dominio.com/` → 200
- [ ] Frontend `running:healthy` + `curl https://dominio.com/login` → 200
- [ ] Prisma migrations rodadas (via entrypoint ou manual)
- [ ] Seed rodado (usuário admin criado)
- [ ] Login funciona no browser
- [ ] Uploads funcionam (volume `/data/uploads` persistente)
- [ ] SSL Let's Encrypt emitido (cert válido)
