# Development

## Prerequisites

- **Node.js** v22+
- **pnpm** v10.8.0+
- **Supabase CLI** (for local development)

### Installing pnpm

```bash
# Via corepack (Node.js built-in)
corepack enable
corepack prepare pnpm@10.8.0 --activate
```

## Environment Setup

Create a `.env` file in the project root:

```env
VITE_SUPABASE_PROJECT_URL=your_supabase_url
VITE_SUPABASE_KEY=your_supabase_anon_key
```

For local Supabase:

```env
VITE_SUPABASE_PROJECT_URL=http://127.0.0.1:54321
VITE_SUPABASE_KEY=your_local_anon_key
```

Get the local anon key with:

```bash
supabase status
```

## Installation

```bash
pnpm install
```

## Scripts

| Command            | Description                              |
| ------------------ | ---------------------------------------- |
| `pnpm dev`         | Start development server with hot reload |
| `pnpm build`       | Build for production                     |
| `pnpm preview`     | Preview production build locally         |
| `pnpm check`       | Run TypeScript type checking             |
| `pnpm check:watch` | Type check in watch mode                 |
| `pnpm lint`        | Run ESLint + Prettier checks             |
| `pnpm format`      | Format code with Prettier                |

## Local Supabase

### Start Local Stack

```bash
supabase start
```

This starts all Supabase services:

- **Database**: `postgresql://postgres:postgres@127.0.0.1:54322/postgres`
- **API**: `http://127.0.0.1:54321`
- **Studio**: `http://127.0.0.1:54323`
- **Inbucket** (email testing): `http://127.0.0.1:54324`

### Stop Local Stack

```bash
supabase stop
```

### Reset Database

```bash
supabase db reset
```

This re-runs migrations and seed files.

### View Status

```bash
supabase status
```

Shows URLs and keys for all services.

## Edge Functions

### Serve Locally

```bash
supabase functions serve
```

Functions are available at `http://127.0.0.1:54321/functions/v1/<function-name>`

### Deploy to Production

```bash
supabase functions deploy <function-name>
```

### View Logs

```bash
supabase functions logs <function-name>
```

## Database Management

### Create Migration

```bash
supabase migration new <migration_name>
```

### Apply Migrations

```bash
supabase db push
```

### Diff Schema Changes

```bash
supabase db diff
```

### Generate Types

```bash
supabase gen types typescript --local > src/lib/database.types.ts
```

## Project Structure

```
gloopost/
├── src/
│   ├── routes/           # SvelteKit routes
│   ├── lib/              # Shared code
│   │   ├── components/   # Svelte components
│   │   ├── service/      # API services
│   │   └── util/         # Utilities
│   ├── app.html          # HTML template
│   └── app.css           # Global styles
├── static/
│   ├── favicon.png
│   └── fonts/            # Custom fonts
├── supabase/
│   ├── config.toml       # Supabase config
│   └── functions/        # Edge functions
├── package.json
├── svelte.config.js      # SvelteKit config
├── vite.config.ts        # Vite config
└── tsconfig.json         # TypeScript config
```

## Build & Deploy

### Build

```bash
pnpm build
```

Output goes to `build/` directory (configured for Netlify adapter).

### Preview Build

```bash
pnpm preview
```

### Netlify Deployment

The project uses `@sveltejs/adapter-netlify`. Deployment is automatic when pushing to the connected branch.

**Netlify settings** (`netlify.toml`):

```toml
[build]
  command = "pnpm build"
  publish = "build"
```

## Code Quality

### Linting

```bash
pnpm lint
```

Runs ESLint with Svelte plugin and Prettier checks.

**Configuration**: [`eslint.config.js`](../eslint.config.js)

### Formatting

```bash
pnpm format
```

Formats all files with Prettier.

**Configuration**: [`.prettierrc`](../.prettierrc)

```json
{
	"useTabs": true,
	"singleQuote": true,
	"trailingComma": "none",
	"printWidth": 100,
	"plugins": ["prettier-plugin-svelte"]
}
```

### Type Checking

```bash
pnpm check
```

Runs `svelte-check` for TypeScript validation.

## Debugging

### SvelteKit Dev Tools

The dev server provides:

- Hot module replacement
- Detailed error overlays
- Source maps

### Edge Function Debugging

Attach Chrome debugger to port 8083 (configured in `config.toml`):

```bash
# Start with inspector
supabase functions serve --inspect
```

Then open `chrome://inspect` in Chrome.

### Database Debugging

Use Supabase Studio at `http://127.0.0.1:54323` to:

- Browse tables
- Run SQL queries
- View logs
- Manage auth users

## Common Tasks

### Add a New Route

1. Create directory in `src/routes/`
2. Add `+page.svelte` for UI
3. Optionally add `+page.server.ts` for data loading

### Add a New Component

1. Create `.svelte` file in `src/lib/components/`
2. Import where needed with `$lib/components/<name>`

### Add a New Service

1. Create directory in `src/lib/service/`
2. Export from `index.ts` with context setup
3. Initialize in `+layout.svelte`

### Add a New Edge Function

1. Create directory in `supabase/functions/`
2. Add `index.ts` with handler
3. Add `deno.json` for imports
4. Register in `supabase/config.toml`
5. Add static files if needed
