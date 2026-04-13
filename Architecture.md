# Architecture

## System Overview

```
┌────────────────────────────────────────────────────────────┐
│ Browser                                                    │
│ ┌────────────────────────────────────────────────────────┐ │
│ │  SvelteKit Frontend                                    │ │
│ │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │ │
│ │  │ Home     │  │ Feed     │  │ Login    │  │ Viewed │  │ │
│ │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬───┘  │ │
│ │       │             │             │             │      │ │
│ │  ┌────┴─────────────┴─────────────┴─────────────┴───┐  │ │
│ │  │ Services Layer                                   │  │ │
│ │  │  • BookService  • SupabaseClient  • Session      │  │ │
│ │  └────────────────────────┬─────────────────────────┘  │ │
│ └───────────────────────────┼────────────────────────────┘ │
└─────────────────────────────┼──────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Supabase                                                    │
│ ┌─────────────────┐  ┌─────────────────┐  ┌───────────────┐ │
│ │ PostgreSQL      │  │ Edge Functions  │  │ Supabase Auth │ │
│ │ Database        │  │  • recommend    │  │ (JWT tokens)  │ │
│ │ books table     │  │  • all-books    │  │               │ │
│ └────────┬────────┘  └────────┬────────┘  └───────────────┘ │
│          │                    │                             │
│          └──────────┬─────────┘                             │
│                     ▼                                       │
│          ┌─────────────────────┐                            │
│          │ Static Data         │                            │
│          │  • famous.txt       │                            │
│          │  • similarity.txt   │                            │
│          └─────────────────────┘                            │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

### Book Recommendation Flow

1. User navigates to `/feed`
2. `BookService.getRandomBook()` calls Supabase Edge Function `recommend`
3. Edge function:
   - Fetches user's viewed books from database
   - Loads famous books dataset
   - If user has 2+ liked books: uses similarity matrix to find similar unviewed book
   - Otherwise: returns random unviewed book
4. Frontend displays book with like/dislike buttons
5. User action triggers `BookService.likeBook()` or `BookService.dislikeBook()`
6. Record inserted into `books` table with `will_read` boolean

### Authentication Flow

1. User enters credentials in `/login`
2. `Auth` component calls Supabase Auth methods
3. Supabase returns session with JWT
4. `+layout.svelte` listens for auth state changes via `onAuthStateChange`
5. Session stored in Svelte context via `sessionCtx`
6. Protected routes check session and redirect to `/login` if null

## State Management

The app uses Svelte 5's runes (`$state`, `$derived`, `$effect`) with a context-based dependency injection pattern:

```
┌───────────────────────────────────────────────────────┐
│ +layout.svelte                                        │
│ ┌───────────────────────────────────────────────────┐ │
│ │ Context Providers (setContext)                    │ │
│ │  • supabaseCtx → SupabaseClient                   │ │
│ │  • sessionCtx  → { session: Session | null }      │ │
│ │  • bookCtx     → BookService                      │ │
│ └───────────────────────────────────────────────────┘ │
│                          │                            │
│                          ▼                            │
│ ┌───────────────────────────────────────────────────┐ │
│ │ Child Components (getContext)                     │ │
│ │  • feed/+page.svelte    → bookCtx, sessionCtx     │ │
│ │  • login/+page.svelte   → supabaseCtx, sessionCtx │ │
│ │  • viewed/+page.svelte  → bookCtx                 │ │
│ └───────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────┘
```

See [`src/lib/util/context.ts`](../src/lib/util/context.ts) for the `Context<T>` helper class.

## Recommendation Algorithm

Located in [`supabase/functions/recommend/index.ts`](../supabase/functions/recommend/index.ts):

```
┌───────────────────────────────────────┐
│ Recommendation Logic                  │
├───────────────────────────────────────┤
│ 1. Get all viewed books for user      │
│ 2. Filter out already viewed from     │
│    famous books dataset               │
│ 3. If no unviewed books: throw error  │
│                                       │
│ 4. If user has < 2 liked books:       │
│    → Return random unviewed book      │
│                                       │
│ 5. If user has ≥ 2 liked books:       │
│    a. Pick random liked book          │
│    b. Look up similarity scores       │
│    c. Sort by similarity (descending) │
│    d. Return highest similar unviewed │
└───────────────────────────────────────┘
```

The similarity matrix (`similarity.txt`) is precomputed and stored as a static file bundled with the edge function.

## Database Schema

### `books` table

| Column       | Type        | Description                        |
| ------------ | ----------- | ---------------------------------- |
| `id`         | `uuid`      | Primary key                        |
| `user_id`    | `uuid`      | Foreign key to auth.users          |
| `book_id`    | `integer`   | Index into famous books dataset    |
| `will_read`  | `boolean`   | `true` = liked, `false` = disliked |
| `created_at` | `timestamp` | Auto-generated                     |

Row Level Security (RLS) policies ensure users can only access their own records.
