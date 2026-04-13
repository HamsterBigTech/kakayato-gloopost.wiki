# Backend Guide

## Supabase Configuration

**File**: [`supabase/config.toml`](../supabase/config.toml)

Main configuration for local Supabase development. Key sections:

### Project Settings

```toml
project_id = "kakayato-gloopost"
```

### Database

```toml
[db]
port = 54322
major_version = 15
```

### API

```toml
[api]
enabled = true
port = 54321
schemas = ["public", "graphql_public"]
max_rows = 1000
```

### Authentication

```toml
[auth]
enabled = true
site_url = "http://127.0.0.1:3000"
enable_signup = true
jwt_expiry = 3600

[auth.email]
enable_signup = true
enable_confirmations = false
```

### Edge Functions

```toml
[edge_runtime]
enabled = true
policy = "oneshot"  # Hot reload enabled
deno_version = 1

[functions.recommend]
enabled = true
verify_jwt = false
entrypoint = "./functions/recommend/index.ts"
static_files = ["./functions/_shared/famous.txt", "./functions/_shared/similarity.txt"]

[functions.all-books]
enabled = true
verify_jwt = false
entrypoint = "./functions/all-books/index.ts"
static_files = ["./functions/_shared/famous.txt"]
```

## Directory Structure

```
supabase/
├── config.toml            # Main configuration
├── .gitignore
├── functions/
│   ├── _shared/           # Shared utilities
│   │   ├── famous.ts      # Load famous books dataset
│   │   ├── server.ts      # CORS handling + Supabase client
│   │   └── similarity.ts  # Load similarity matrix
│   ├── recommend/         # Book recommendation function
│   │   ├── index.ts       # Main handler
│   │   └── deno.json      # Import map
│   └── all-books/         # Viewed books function
│       ├── index.ts       # Main handler
│       └── deno.json      # Import map
└── .temp/                 # Temporary build files (gitignored)
```

## Edge Functions

### `recommend` - Get Book Recommendation

**File**: [`supabase/functions/recommend/index.ts`](../supabase/functions/recommend/index.ts)

Returns a book recommendation for the authenticated user.

**Algorithm**:

1. Fetch all viewed books for user from `books` table
2. Load famous books dataset
3. Filter to unviewed books
4. If no unviewed books → throw error
5. If user has < 2 liked books → return random unviewed
6. If user has ≥ 2 liked books:
   - Pick random liked book
   - Look up similarity scores from matrix
   - Sort by similarity descending
   - Return highest similar unviewed book

**Response**:

```typescript
{
  id: number,
  title: string,
  author: string,
  image: string
}
```

### `all-books` - Get Viewed Books

**File**: [`supabase/functions/all-books/index.ts`](../supabase/functions/all-books/index.ts)

Returns all books the user has swiped through.

**Process**:

1. Fetch all records from `books` table for user
2. Load famous books dataset
3. Join records with book details
4. Return array with `willRead` status

**Response**:

```typescript
Array<{
	id: number;
	title: string;
	author: string;
	image: string;
	willRead: boolean;
}>;
```

## Shared Utilities

### `server.ts` - Request Handler

**File**: [`supabase/functions/_shared/server.ts`](../supabase/functions/_shared/server.ts)

Provides a standardized request handling pattern for edge functions.

```typescript
import { createClient } from 'jsr:@supabase/supabase-js@2';

// CORS headers for cross-origin requests
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type'
};

// Create JSON response with CORS
export const response = (data: unknown, json = true): Response;

// Main handler wrapper
export function serve(
  handler: (req: Request, supabase: SupabaseClient) => Promise<Response>
): void;
```

**Usage**:

```typescript
import { serve, response } from '../_shared/server.ts';

serve(async (req, supabase) => {
	const { data, error } = await supabase.from('books').select();
	if (error) throw error;
	return response(data);
});
```

The `serve` function:

- Handles CORS preflight (OPTIONS) requests
- Creates Supabase client with request auth headers
- Passes client to handler for authenticated database access

### `famous.ts` - Book Dataset Loader

**File**: [`supabase/functions/_shared/famous.ts`](../supabase/functions/_shared/famous.ts)

Loads the famous books dataset from CSV file.

```typescript
import { parse } from 'jsr:@std/csv';

export async function loadFamousBooks() {
	const data = await Deno.readTextFile('../_shared/famous.txt');
	return parse(data, { columns: ['title', 'author', 'image'] });
}
```

**Returns**: Object keyed by book ID (integer index)

```typescript
{
  "0": { title: "...", author: "...", image: "..." },
  "1": { title: "...", author: "...", image: "..." },
  // ...
}
```

### `similarity.ts` - Similarity Matrix Loader

**File**: [`supabase/functions/_shared/similarity.ts`](../supabase/functions/_shared/similarity.ts)

Loads the precomputed book similarity matrix.

```typescript
export async function loadSimilarity() {
	const data = await Deno.readTextFile('../_shared/similarity.txt');
	return data.split('\n').map((line) => line.split(',').map(Number.parseFloat));
}
```

**Returns**: 2D array where `similarity[i][j]` = similarity score between books i and j

**Matrix structure**:

```
book_0_sim_to_0,book_0_sim_to_1,book_0_sim_to_2,...
book_1_sim_to_0,book_1_sim_to_1,book_1_sim_to_2,...
...
```

## Static Data Files

### `famous.txt`

CSV file containing the book catalog:

```
title,author,image_url
The Great Gatsby,F. Scott Fitzgerald,https://...
...
```

### `similarity.txt`

Precomputed similarity matrix (comma-separated values, newline-separated rows).

Both files are bundled with edge functions via the `static_files` config in `config.toml`.

## Database Schema

### `books` Table

Stores user book interactions.

| Column       | Type          | Description                        |
| ------------ | ------------- | ---------------------------------- |
| `id`         | `uuid`        | Primary key, auto-generated        |
| `user_id`    | `uuid`        | References `auth.users.id`         |
| `book_id`    | `integer`     | Index into famous books dataset    |
| `will_read`  | `boolean`     | `true` = liked, `false` = disliked |
| `created_at` | `timestamptz` | Auto-generated on insert           |

**Row Level Security**: Users can only access their own records.

```sql
-- Example policy
CREATE POLICY "Users can view own books" ON books
  FOR SELECT USING (auth.uid() = user_id);
```

## Authentication Flow

1. Frontend calls `supabase.auth.signInWithPassword()` or `signUp()`
2. Supabase validates credentials and returns JWT
3. JWT stored in browser (localStorage/cookies)
4. Edge functions receive JWT in `Authorization` header
5. `serve()` wrapper creates Supabase client with auth context
6. RLS policies filter data by authenticated user

## Local Development

Start local Supabase stack:

```bash
supabase start
```

This starts:

- PostgreSQL database (port 54322)
- API gateway (port 54321)
- Studio UI (port 54323)
- Inbucket email testing (port 54324)
- Edge runtime (hot reload enabled)

Deploy edge functions locally:

```bash
supabase functions serve
```
