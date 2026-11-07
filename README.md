# Votum API

The REST API behind **Votum (IdeaDrop)**, a platform for sharing and browsing startup ideas. It handles user accounts, JWT authentication and idea management.

Frontend repository: [votum](https://github.com/alagiehafigue/votum)

## Tech Stack

- Node.js with Express 5
- MongoDB with Mongoose
- JWT with `jose` (HS256)
- Password hashing with `bcryptjs`
- `cookie-parser`, `cors`, `dotenv`

## Features

- Register and log in with email and password
- Passwords hashed with bcrypt before saving
- Short-lived access tokens plus a 30-day refresh token stored in an `httpOnly` cookie
- Token refresh endpoint to restore a session
- Full CRUD for ideas, with protected write routes
- Validation for required fields and for invalid IDs
- Central error handler that hides stack traces in production
- 404 fallback for unknown routes

## Getting Started

```bash
git clone https://github.com/alagiehafigue/votum-api.git
cd votum-api
npm install
```

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_secret
PORT=8000
NODE_ENV=development
```

Run the server:

```bash
npm run dev     # restarts on file changes
npm start       # plain start
```

The API runs on http://localhost:8000.

## API Reference

### Auth

| Method | Route | Body | Description |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | `name`, `email`, `password` | Create an account and return tokens |
| POST | `/api/auth/login` | `email`, `password` | Log in and return tokens |
| POST | `/api/auth/logout` | none | Clear the refresh cookie |
| POST | `/api/auth/refresh` | none (uses cookie) | Return a new access token and the user |

### Ideas

| Method | Route | Access | Description |
| --- | --- | --- | --- |
| GET | `/api/ideas` | Public | List ideas, newest first. Use `?_limit=3` to limit results |
| GET | `/api/ideas/:id` | Public | Get a single idea |
| POST | `/api/ideas` | Protected | Create an idea |
| PUT | `/api/ideas/:id` | Protected | Update an idea |
| DELETE | `/api/ideas/:id` | Protected | Delete an idea |

Protected routes expect the header `Authorization: Bearer <accessToken>`.

Example request body for creating an idea:

```json
{
  "title": "Local Farm Box Subscription",
  "summary": "Weekly produce delivery from nearby farms.",
  "description": "A subscription service that connects households with farms nearby.",
  "tags": ["food", "subscription"]
}
```

`tags` can be an array or a comma-separated string.

## Data Models

**User**: `name`, `email` (unique, lowercase), `password` (hashed, minimum 6 characters), timestamps.

**Idea**: `title`, `summary`, `description`, `tags`, `user` (reference to User), timestamps.

## Project Structure

```
config/db.js              MongoDB connection
data-import/ideas.json    Sample ideas
middleware/               Auth guard and error handler
models/                   User and Idea schemas
routes/                   authRoutes and ideaRoutes
utils/                    Token generation and JWT secret
server.js                 App entry point
```

## Roadmap

- [ ] Attach each idea to its author and restrict edits to the owner
- [ ] Add voting
- [ ] Add input validation with Zod
- [ ] Add automated tests
- [ ] Deploy to a hosting platform

## Author

**Alagie Hafigue Bah**
GitHub: [@alagiehafigue](https://github.com/alagiehafigue)
