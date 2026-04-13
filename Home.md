# BookMatch

A book discovery application that helps users find interesting books to read through a swipe-style interface with personalized recommendations.

## Features

- **Book Discovery**: Swipe-style interface to like/dislike book recommendations
- **Personalized Recommendations**: Algorithm-based suggestions using similarity scores from liked books
- **Viewed History**: Track all books you've swiped through with like/dislike status
- **User Authentication**: Secure sign up, sign in, and password reset via Supabase Auth
- **Random Quotes**: Home page displays random book quotes

## Tech Stack

| Layer              | Technology                                     |
| ------------------ | ---------------------------------------------- |
| Frontend Framework | [SvelteKit 5](https://svelte.dev/docs/kit)     |
| Styling            | [Tailwind CSS 4](https://tailwindcss.com/docs) |
| Backend            | [Supabase](https://supabase.com/docs)          |
| - Database         | PostgreSQL (via Supabase)                      |
| - Authentication   | Supabase Auth                                  |
| - Edge Functions   | Deno (Supabase Edge Runtime)                   |
| Deployment         | [Netlify](https://docs.netlify.com/)           |
| Package Manager    | [pnpm](https://pnpm.io/)                       |

## Quick Links

- [Architecture](Architecture.md) - System design and data flow
- [Frontend Guide](Frontend-Guide.md) - SvelteKit routes, components, and services
- [Backend Guide](Backend-Guide.md) - Supabase setup and edge functions
- [Development](Development.md) - Local development setup
- [API Reference](API-Reference.md) - Edge function endpoints
