# API Reference

## Overview

BookMatch uses Supabase Edge Functions for backend API endpoints. All endpoints require authentication via JWT in the `Authorization` header.

**Base URL**: `{SUPABASE_URL}/functions/v1`

**Authentication**: Include `Authorization: Bearer {token}` header with Supabase JWT.

## Endpoints

### Get Book Recommendation

Returns a personalized book recommendation for the authenticated user.

**Endpoint**: `POST /recommend`

**Authentication**: Required

**Request**: No body required

**Response** (200 OK):

```typescript
{
	id: number; // Book ID (index into famous books)
	title: string; // Book title
	author: string; // Author name
	image: string; // Cover image URL
}
```

**Error Responses**:

| Status | Description                                           |
| ------ | ----------------------------------------------------- |
| 401    | Unauthorized - missing or invalid JWT                 |
| 500    | Internal error - "all books viewed" or database error |

**Example**:

```bash
curl -X POST 'https://your-project.supabase.co/functions/v1/recommend' \
  -H 'Authorization: Bearer YOUR_JWT_TOKEN' \
  -H 'Content-Type: application/json'
```

```json
{
	"id": 42,
	"title": "The Great Gatsby",
	"author": "F. Scott Fitzgerald",
	"image": "https://example.com/covers/gatsby.jpg"
}
```

**Algorithm Details**:

- If user has viewed all books → returns 500 error
- If user has fewer than 2 liked books → random unviewed book
- If user has 2+ liked books → most similar unviewed book to a random liked book

---

### Get Viewed Books

Returns all books the user has swiped through with their like/dislike status.

**Endpoint**: `POST /all-books`

**Authentication**: Required

**Request**: No body required

**Response** (200 OK):

```typescript
Array<{
	id: number; // Book ID
	title: string; // Book title
	author: string; // Author name
	image: string; // Cover image URL
	willRead: boolean; // true = liked, false = disliked
}>;
```

**Error Responses**:

| Status | Description                           |
| ------ | ------------------------------------- |
| 401    | Unauthorized - missing or invalid JWT |
| 500    | Internal error - database error       |

**Example**:

```bash
curl -X POST 'https://your-project.supabase.co/functions/v1/all-books' \
  -H 'Authorization: Bearer YOUR_JWT_TOKEN' \
  -H 'Content-Type: application/json'
```

```json
[
	{
		"id": 42,
		"title": "The Great Gatsby",
		"author": "F. Scott Fitzgerald",
		"image": "https://example.com/covers/gatsby.jpg",
		"willRead": true
	},
	{
		"id": 17,
		"title": "1984",
		"author": "George Orwell",
		"image": "https://example.com/covers/1984.jpg",
		"willRead": false
	}
]
```

---

## Data Types

### Book

```typescript
type Book = {
	id: number;
	title: string;
	author: string;
	image: string;
};
```

### ViewedBook

```typescript
type ViewedBook = Book & {
	willRead: boolean;
};
```

### BookQuote (External API)

Used on the home page, fetched from external quote API.

```typescript
type BookQuote = {
	quote: string;
	book: string;
	author: string;
};
```

## Frontend Service Methods

The `BookService` class wraps these API calls:

### `getRandomBook()`

Fetches a book recommendation.

```typescript
const book = await bookService.getRandomBook();
// Returns: Book
```

### `getViewed()`

Fetches all viewed books.

```typescript
const books = await bookService.getViewed();
// Returns: ViewedBook[]
```

### `likeBook(id: number)`

Records a book as liked.

```typescript
await bookService.likeBook(42);
// Inserts { book_id: 42, will_read: true }
```

### `dislikeBook(id: number)`

Records a book as disliked.

```typescript
await bookService.dislikeBook(17);
// Inserts { book_id: 17, will_read: false }
```

## CORS

All endpoints include CORS headers for cross-origin requests:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: authorization, x-client-info, apikey, content-type
```

OPTIONS requests are handled automatically and return `200 OK`.

## Rate Limiting

Rate limiting is configured per the Supabase project settings. Default limits:

- Sign in/sign up: 30 per 5 minutes per IP
- Token refresh: 150 per 5 minutes per IP
- Email sent: 2 per hour

## Error Handling

Edge functions return errors as JSON:

```json
{
	"error": "Error message here"
}
```

The `serve()` wrapper in `_shared/server.ts` handles:

- Uncaught exceptions (returns 500)
- CORS preflight requests
- Authentication context setup
