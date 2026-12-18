# Smart Interview Platform

A React and Express application for interview practice and career preparation. The platform includes mock interviews, AI-generated questions and feedback, resume analysis and generation, job recommendations, career coaching, learning roadmaps, and interview history.

## Requirements

- Node.js and npm
- MongoDB (local or hosted)
- A Groq API key for AI-powered features

## Setup

### 1. Configure the backend

In `server`, create a `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
GROQ_API_KEY=your_groq_api_key
PORT=5000
```

Keep `.env` private; do not commit real credentials.

Install dependencies and start the API:

```bash
cd server
npm ci
npm start
```

The API listens on `http://localhost:5000`. Visiting `/` returns a basic health response. MongoDB must be available for database-backed functionality.

### 2. Start the frontend

In a second terminal:

```bash
cd client
npm ci
npm start
```

Open `http://localhost:3000`. The frontend is configured to call the API at `http://localhost:5000`.

## Available scripts

Run these commands from `client`:

| Command | Description |
| --- | --- |
| `npm start` | Start the React development server |
| `npm test` | Run the frontend tests |
| `npm run build` | Create a production frontend build |

Run `npm start` from `server` to start the Express API.

## Project structure

```text
client/   React frontend
server/   Express API, MongoDB models, routes, and datasets
```

Uploaded resume files are stored under `server/uploads` during local development. Treat uploaded documents as private user data.
