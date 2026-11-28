# WhadooNotes-restApi

REST API backend for the WhadooNotes app: a Node.js service providing authentication, notes, and todos endpoints with email utilities.

## Features

- Auth endpoints with tokens (`routes/auth.js`, `models/token.js`)
- Notes CRUD (`routes/notes.js`, `models/note.js`)
- Todos CRUD (`routes/todos.js`, `models/todo.js`)
- Users (`routes/users.js`, `models/user.js`)
- Email sending utility (`utils/sendEmail.js`)

## Tech Stack

- Node.js + Express
- Data layer in `db.js` (see `models/` for schemas)

## Installation

```bash
npm install
```

## Running

```bash
node index.js
# or
nodemon index.js
```

## API Routes

| Route | Description |
|---|---|
| `/auth` | Register, login, token handling |
| `/notes` | Notes CRUD |
| `/todos` | Todos CRUD |
| `/users` | User endpoints |

## License

No license declared.
