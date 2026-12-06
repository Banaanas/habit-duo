# Habit Duo

## Skills

@../../\_config/claude/skills/nextjs-react/SKILL.md
@../../\_config/claude/skills/typescript/SKILL.md
@../../\_config/claude/skills/supabase/SKILL.md
@../../\_config/claude/skills/tailwind/SKILL.md

## Avant de coder

Avant d'implémenter une nouvelle fonction, un nouveau type ou un helper, grep le code existant pour vérifier qu'un équivalent n'existe pas déjà.

## Project Overview

Habit Duo is a Next.js 16 App Router application for competitive habit tracking between two users. Users create weekly goals, track daily completions, and compete for the highest score.

## Commands

```bash
pnpm dev              # Start dev server on localhost:3000
pnpm build            # Production build
pnpm lint             # Run ESLint
pnpm type-check       # TypeScript type checking
pnpm prettier-check   # Check formatting
pnpm prettier-write   # Auto-format
```

## Workflow `ncu` (mise à jour des dépendances)

Quand l'utilisateur demande un check/update des dépendances (`ncu`, "update deps"), suivre cette procédure sans la ré-expliquer :

1. **Check** : `npx npm-check-updates` **ET** `pnpm outdated`. Les deux sont nécessaires : ncu ne voit que les numéros écrits dans `package.json`, or les ranges dev sont en majeur (`^4`, `^19`, `^26`), donc un bump in-range (4.1→4.3) n'apparaît **que** dans `pnpm outdated`. Le 30/08/2026 ncu ne montrait rien alors que 5 paquets (`tailwindcss`, `@tailwindcss/postcss`, `@types/node`, `@types/react`, `@types/react-dom`) étaient en retard in-range.
2. **Apply** : `npx npm-check-updates -u` puis `CI=true pnpm install --no-frozen-lockfile` pour les bumps hors-range ; `CI=true pnpm update` pour la dérive in-range (remonte aussi les planchers de range dans `package.json`, ex. `^4`→`^4.3.3`). Le préfixe `CI=true` est obligatoire : sans TTY, pnpm 11 abandonne le purge de `node_modules` et fait échouer toutes les commandes suivantes.
3. **Verify** : rejouer exactement les étapes de la CI — `pnpm lint`, `pnpm type-check`, `pnpm prettier-check`, `pnpm test:run`, `pnpm build`.
4. **Si ça break** : identifier la ou les librairies fautives, les revert seules dans `package.json`, réinstaller, et **notifier l'utilisateur** (quoi a été skippé, avec l'erreur concrète).
5. **Commit** : `build: ncu -u (<libs-skippées> restent en <version> — <raison>)`.
6. **Push** : `development` → merge `main` (no-ff) → push `main` → retour sur `development`.

**Packages actuellement bloqués** :

- `eslint` reste en `^9` : eslint 10 casse `@typescript-eslint` (`Class extends value undefined is not a constructor or null`).
- `typescript` reste en `^6` : TS 7 casse `@typescript-eslint` (`Cannot read properties of undefined (reading 'Cjs')`) et `next build`.

**Cadence** : une fois par semaine. Pas de rattrapage entre deux passages.

**Sécurité : seulement les vulnérabilités sévères** (`high` et `critical`).
Décidé le 15/08/2026. Le reste — `low`, `moderate` — ne se traite pas et ne se
remonte pas : avec un `ncu` hebdomadaire, ces bumps arrivent tout seuls. Les
alertes Dependabot sont désactivées sur ce dépôt et le restent : ne pas
proposer de les activer.

L'audit se fait en local : `CI=true pnpm audit --prod` (le `--prod` écarte le
bruit de l'outillage dev). `ncu` ne voit pas les dépendances transitives ; un
bump transitif se corrige par `CI=true pnpm update <package> --depth Infinity`,
jamais par un `overrides` forcé sur un package épinglé à l'intérieur de `next`.
Cas connu et laissé tel quel : `minimatch` / `brace-expansion` sous
`@typescript-eslint/typescript-estree`, dev-only, non résoluble sans override.

Ne pas passer par `gh api .../dependabot/alerts` : le token `gh` est dans le
trousseau macOS et un agent ne peut pas le lire (401 alors que la commande
marche dans le Terminal de Cyril, vérifié le 15/08/2026). Le push git n'est pas
concerné : remotes SSH.

`pnpm-workspace.yaml` est versionné (commit `500dfcb`) : `allowBuilds` et exclusions `minimumReleaseAge`. pnpm y ajoute seul une exclusion pendant un install ; il se commite avec `package.json` et le lockfile (sinon le ncu automatique voit un dépôt sale et l'ignore, cas du 06/12/2026).

**Piège binaire pnpm en session agent.** Le `node_modules` local est linké depuis le store pnpm 11 (`~/Library/pnpm/store/v11`), mais une session Claude Code résout `pnpm` vers celui de nvm (10.x) → `ERR_PNPM_UNEXPECTED_STORE`, aucune commande ne passe. Utiliser le binaire pnpm 11 explicite : `/opt/homebrew/bin/pnpm`. De plus le sandbox bloque l'écriture dans `~/Library/pnpm`, donc pnpm se rabat sur un store local au projet (même erreur) : lancer les `install`/`update` **hors sandbox** avec `--store-dir ~/Library/pnpm/store`. Vérifié le 30/08/2026.

## Architecture

### Supabase Dual Client Pattern

- **Browser**: `@/lib/supabase/supabase-client`
- **Server**: `@/lib/supabase/supabase-server`

Never mix them.

### Data Transformation Layer

- **Database types** (`@/types/database`): snake_case
- **App types** (`@/types/database-camel-case`): camelCase
- **Transformers** (`@/lib/supabase/transformers`): Convert between them

### Query/Mutation Separation

- **`queries-read.ts`**: Read operations with `"use cache"`, `cacheLife()`, `cacheTag()`
- **`queries-mutations.ts`**: Write operations, invalidate cache tags after mutations

### Authentication

Supabase Auth with magic links:

1. User enters email → Server action sends magic link
2. User clicks link → Redirects to `/auth/callback`
3. Callback exchanges token → Creates session
4. App looks up user by `auth_user_id` in `users` table

Server actions in `@/app/actions/auth.ts`: `signInWithEmail()`, `signOut()`, `getUser()`

## Database

Supabase Postgres with migrations in `supabase/migrations/`:

- UUID primary keys
- Row Level Security (RLS)
- `weekly_scores` is a view (not table)

## Environment Variables

### Local (`.env.local`)

```bash
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

### Production

```bash
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
NEXT_PUBLIC_SITE_URL=https://habitduo.vercel.app  # Required for magic links
```

## Accès données (Claude)

Clé secrète Supabase (`sb_secret_…`, nom `claude` côté dashboard) dans `.service-key` (chmod 600, ignoré par Git) — bypass RLS, toutes les données (Andrea comprise) : ne s'en servir que pour cocher/décocher les objectifs de Cyril. REST : `curl "$NEXT_PUBLIC_SUPABASE_URL/rest/v1/completions?..." -H "apikey: $(cat .service-key)"` (pas de `Authorization: Bearer`). Cocher = INSERT `{goal_id, completion_date}` dans `completions` ; décocher = DELETE. Objectifs actifs : `GET /rest/v1/goals?archived_at=is.null`.
