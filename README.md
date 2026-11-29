# 🧠 EduMorph — AI-Powered Personalized Learning Platform

EduMorph is an intelligent, AI-driven web platform designed to make learning more **interactive, personalized, and engaging**.

It uses the Hugging Face API to generate explanations, summaries, and learning material based on user input. If Hugging Face is not reachable, the backend falls back to a built-in local explainer.

## 🚀 Features

- 🧠 **AI-Powered Learning:** Generate explanations and study content using NLP models.
- 📝 **Text Summarization:** Convert long notes or paragraphs into concise summaries.
- 💬 **Chat-style Interface:** Interact with the AI naturally through text input.
- 🎭 **Teacher personas:** einstein, cartoon, ironman — each explains in a different style.
- ⚡ **Fast & Modern UI:** Built using React + Vite for smooth and responsive performance.
- 🔧 **Modular Architecture:** Easy to extend, debug, and integrate new features.

## 🧩 Project Structure

```
Edumorph/
├── Backend/     # Express server, POST /api/generate, port 5000
└── Frontend/    # React + Vite app
```

## ▶️ Run it

You need Node.js. Run the backend first, then the frontend, in two terminals.

**Backend**

```bash
cd Backend
npm install
npm start
```

The backend runs on port 5000. It reads these optional environment variables:

- `HUGGINGFACE_API_KEY` — your Hugging Face key. Without it, Hugging Face is still tried without a key, and the local explainer is used if that fails.
- `HUGGINGFACE_MODEL` — default is `google/flan-t5-large`
- `PORT` — default is `5000`

**Frontend**

```bash
cd Frontend
npm install
npm run dev
```

Open the Vite URL it prints, usually http://localhost:5173. Send a topic and a persona, the frontend calls `POST /api/generate` with `{ persona, topic }` and shows the returned text.

## 🛠️ Tech Stack

- Backend: Node.js, Express, CORS, node-fetch
- Frontend: React 18, Vite, framer-motion
- AI: Hugging Face Inference API (`google/flan-t5-large` by default)
