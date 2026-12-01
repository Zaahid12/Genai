# GenAI: AI Website Builder

Describe what you want, choose a format, and get code generated with the Gemini API.

## Features

- Text prompt to code
- Output options: HTML + CSS + JS, React, Angular and Next.js
- Live preview for the HTML option (other options show the code)

## Built with

- **Frontend:** React, Vite, React Router
- **Backend:** Node.js, Express
- **AI:** Gemini API (`@google/generative-ai`)

## Run locally

### Backend

```bash
cd backend
npm install
cp .env.example .env   # then add your own Gemini API key to .env
npm start
```

The server uses port 5000 unless `PORT` is set. Never commit your `.env` file.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Connecting a local frontend to a local backend

The code currently points to the hosted setup:

- `frontend/src/pages/ChatBot.jsx` calls the hosted backend URL. For local work, change it to `http://localhost:5000/api/ai/generate`.
- `backend/index.js` allows requests only from the hosted frontend. For local work, add your Vite address (usually `http://localhost:5173`) to the CORS `origin` list.
