# Frontend Guide

## Directory Structure

```
src/
├── app.css                 # Global styles, Tailwind imports, font definitions
├── app.d.ts                # TypeScript declarations for SvelteKit
├── app.html                # HTML template
├── lib/
│   ├── components/         # Reusable Svelte components
│   │   ├── auth.svelte     # Authentication form (sign in/up/reset)
│   │   ├── book.svelte     # Book card display component
│   │   └── nav-item.svelte # Navigation link with active state
│   ├── service/            # Business logic and API clients
│   │   ├── book/           # Book-related services
│   │   │   ├── index.ts    # Exports + context setup
│   │   │   ├── service.ts  # BookService class
│   │   │   └── types.ts    # Book, ViewedBook types
│   │   ├── session.ts      # Session context provider
│   │   └── supabase.ts     # Supabase client + context
│   └── util/
│       └── context.ts      # Generic Context<T> helper class
└── routes/
    ├── +layout.svelte      # App shell with nav and context providers
    ├── +page.svelte        # Home page with random quote
    ├── +page.server.ts     # Home page data loader
    ├── feed/               # Book discovery page
    │   └── +page.svelte
    ├── login/              # Authentication page
    │   └── +page.svelte
    └── viewed/             # Viewed books history
        └── +page.svelte
```

## Routes

### `/` - Home Page

**Files**: [`+page.svelte`](../src/routes/+page.svelte), [`+page.server.ts`](../src/routes/+page.server.ts)

Displays a random book quote fetched from an external API (`https://recite-flax.vercel.app/api/v1/random`).

```typescript
// +page.server.ts
export type BookQuote = {
	quote: string;
	book: string;
	author: string;
};

export async function load(): Promise<BookQuote> {
	const resp = await fetch('https://recite-flax.vercel.app/api/v1/random');
	return resp.json();
}
```

### `/feed` - Book Discovery

**File**: [`feed/+page.svelte`](../src/routes/feed/+page.svelte)

Main feature of the app. Displays book cards with like/dislike buttons.

**Behavior**:

- Requires authentication (redirects to `/login` if not logged in)
- Fetches random book recommendation on mount
- Like (👍) → saves book as "will read" and loads next
- Dislike (👎) → saves book as "won't read" and loads next

**Key code**:

```svelte
<script lang="ts">
	const books = bookCtx.get();
	const session = sessionCtx.get();

	let selectedBook = $state(new Promise<Book>(() => {}));

	$effect(() => {
		if (session.session === null) goto(resolve('/login'));
	});

	onMount(() => {
		selectedBook = books.getRandomBook();
	});
</script>
```

### `/login` - Authentication

**File**: [`login/+page.svelte`](../src/routes/login/+page.svelte)

Authentication page with sign in, sign up, and password reset functionality.

**Behavior**:

- Redirects to home if already logged in
- Uses [`Auth`](#authsvelte) component for form handling

### `/viewed` - Viewed History

**File**: [`viewed/+page.svelte`](../src/routes/viewed/+page.svelte)

Displays paginated list of all books the user has swiped through.

**Features**:

- 3 books per page
- Shows like/dislike status with emoji indicator
- Pagination with prev/next buttons

## Components

### `auth.svelte`

**File**: [`src/lib/components/auth.svelte`](../src/lib/components/auth.svelte)

Full-featured authentication form with three views:

- **Sign In**: Email/password login
- **Sign Up**: Registration with password confirmation
- **Forgot Password**: Password reset email

**Props**:

```typescript
const { supabase }: { supabase: SupabaseClient } = $props();
```

**Validation**:

- Passwords must be at least 6 characters
- Sign up requires password confirmation match
- All fields required

### `book.svelte`

**File**: [`src/lib/components/book.svelte`](../src/lib/components/book.svelte)

Card component for displaying book information.

**Props**:

```typescript
const {
	book,
	children
}: {
	book: Omit<Book, 'id'>; // title, author, image
	children?: Snippet; // Optional slot for extra content
} = $props();
```

**Usage**:

```svelte
<Book {book} />

<!-- With extra content (e.g., like/dislike indicator) -->
<Book {book}>
	<p class="text-xl">{book.willRead ? '👍' : '👎'}</p>
</Book>
```

### `nav-item.svelte`

**File**: [`src/lib/components/nav-item.svelte`](../src/lib/components/nav-item.svelte)

Navigation link with active state styling.

**Props**:

```typescript
const {
	href, // Route path (e.g., '/', '/feed')
	path, // Current URL pathname for active detection
	children
}: {
	href: string;
	path: string;
	children: Snippet;
} = $props();
```

**Active state**: Applies `bg-green-50 text-green-900` when `path === href`

## Services

### BookService

**File**: [`src/lib/service/book/service.ts`](../src/lib/service/book/service.ts)

Handles all book-related API operations.

**Methods**:

```typescript
class BookService {
	constructor(supabase: SupabaseClient);

	// Get a random book recommendation
	async getRandomBook(): Promise<Book>;

	// Get all viewed books for current user
	async getViewed(): Promise<ViewedBook[]>;

	// Mark a book as liked (will read)
	likeBook(id: number): Promise<void>;

	// Mark a book as disliked (won't read)
	dislikeBook(id: number): Promise<void>;
}
```

**Types**:

```typescript
// src/lib/service/book/types.ts
type Book = {
	id: number;
	author: string;
	title: string;
	image: string;
};

type ViewedBook = Book & {
	willRead: boolean;
};
```

### Session & Supabase Contexts

**Files**:

- [`src/lib/service/session.ts`](../src/lib/service/session.ts)
- [`src/lib/service/supabase.ts`](../src/lib/service/supabase.ts)

Provide Supabase client and session state via Svelte context.

```typescript
// Initialize in +layout.svelte
const supabase = $state(defaultClient);
supabaseCtx.set(supabase);

const session = $state({ session: null });
sessionCtx.set(session);

// Listen for auth changes
onMount(() => {
	supabase.auth.onAuthStateChange((_, s) => {
		session.session = s;
	});
});
```

## Context Pattern

**File**: [`src/lib/util/context.ts`](../src/lib/util/context.ts)

Generic wrapper around Svelte's context API for type-safe dependency injection.

```typescript
class Context<T> {
	constructor(key: string);

	set(v: T): void; // Call in parent component
	get(): T; // Call in child components
}
```

**Usage**:

```typescript
// Define context
export const bookCtx = new Context<BookService>('book-service');

// Set in layout
bookCtx.set(new BookService(supabase));

// Get in page
const books = bookCtx.get();
```

## Styling

Uses **Tailwind CSS 4** with the `@tailwindcss/vite` plugin.

**Configuration**: [`src/app.css`](../src/app.css)

```css
@import 'tailwindcss';

@font-face {
	font-family: 'Ubuntu';
	src: url('/fonts/Ubuntu/Ubuntu-Regular.ttf');
}

@theme {
	--font-sans: 'Ubuntu';
}
```

**Color scheme**: Green-based palette for interactive elements:

- `bg-green-50` / `hover:bg-green-50` - Hover states
- `text-green-900` - Active/selected text
- `border-green-300` - Button borders

**Layout**:

- Fixed left sidebar navigation (`w-75`)
- Main content area with centered content
- Responsive card layouts for book display
