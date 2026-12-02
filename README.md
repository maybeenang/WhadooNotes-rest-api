# WhadooNotes-restApi

REST API backend for the **WhadooNotes** mobile application, built with Node.js, Express, MongoDB (Mongoose), JWT authentication, and Nodemailer OTP email verification.

## Features

- User registration, email OTP verification, and JWT authentication (`routes/users.js`, `routes/auth.js`)
- Password hashing with `bcrypt` and complexity validation via `joi-password-complexity`
- Notes CRUD with pin, color, archive, and soft-delete flags (`routes/notes.js`, `models/note.js`)
- Todos CRUD with completion and soft-delete flags (`routes/todos.js`, `models/todo.js`)
- Optional SMTP OTP delivery via `nodemailer` (`utils/sendEmail.js`)

## Tech Stack

- Node.js + Express
- MongoDB + Mongoose
- JSON Web Tokens (`jsonwebtoken`) + `bcrypt` + `joi`
- Nodemailer

## Installation

```bash
npm install
cp .env.example .env
```

Configure `DB_URL`, `JWTPRIVATEKEY`, `SALT`, and optional `EMAIL_*` settings in `.env`.

## Running

```bash
npm start
# or
nodemon index.js
```

## API Routes

| Route | Description |
|---|---|
| `POST /api/users` | Register user & create OTP verification token |
| `GET /api/users/:id/verify/:token` | Verify account via OTP and initialize empty Notes/Todos collections |
| `POST /api/auth` | Authenticate user and issue JWT token |
| `GET /api/notes/:userId`, `POST /api/notes`, `PUT /api/notes` | Read, create, update, archive, or soft-delete notes |
| `GET /api/todos/:userId`, `POST /api/todos`, `PUT /api/todos` | Read, create, toggle, or soft-delete todos |

## License

ISC (per `package.json`).
