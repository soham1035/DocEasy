# DocEasy

DocEasy is an AI-assisted JavaScript learning platform that turns official documentation into a guided learning flow. Instead of dropping users into raw docs, it walks them through concepts, checks understanding with quizzes, gives code-output challenges, and offers a contextual doubt assistant.

Live demo: https://doc-easy-alpha.vercel.app

## Why this project exists

Most beginners struggle with documentation because it is accurate but not always beginner-friendly. DocEasy bridges that gap by keeping the learning experience grounded in MDN content while packaging it into a cleaner product flow:

- learn one topic at a time
- unlock the next topic only after practice
- ask doubts inside the exact concept, quiz, or challenge context
- keep explanations tied to documentation instead of generic chatbot guesses

## What recruiters should know quickly

- Problem solved: makes technical documentation easier to learn from
- End user: beginner to intermediate JavaScript learners
- Core value: combines structured learning UX with documentation-grounded AI responses
- Deployment: frontend on Vercel, backend served separately through FastAPI
- Focus area: product thinking, frontend UX, API design, and AI prompt grounding

## Product flow

1. User lands on a guided JavaScript roadmap.
2. Each lesson opens in three stages: `Concept -> Quiz -> Challenge`.
3. The concept tab explains the topic using curated lesson content.
4. The quiz tab requests one multiple-choice question from the backend.
5. The challenge tab requests one output-prediction coding task.
6. The doubt panel lets the user ask follow-up questions with lesson context attached.
7. Progress is saved in `localStorage`, and the next topic unlocks after success.

## How the algorithm works

This project uses a lightweight retrieval-plus-generation flow:

1. A learner picks a JavaScript topic such as `closures` or `hoisting`.
2. The backend maps that topic to MDN-derived chunked documentation stored in `backend/data/chunks.json`.
3. For quizzes, challenges, and doubts, the backend retrieves a small set of topic-matched chunks.
4. Those chunks are inserted into a strict prompt that tells the LLM to use only the provided context.
5. Groq generates either:
   - one multiple-choice quiz
   - one code-output challenge
   - one beginner-friendly answer to a doubt
6. The frontend evaluates the learner's answer, shows explanation feedback, and updates progress.

In simple terms: DocEasy does not ask the model to teach JavaScript from memory alone. It first fetches relevant documentation snippets, then asks the model to explain or generate practice from that grounded context.

## Architecture

### Frontend

- React 19
- Vite
- React Router
- Framer Motion
- Tailwind CSS

Main responsibilities:

- lesson navigation and roadmap UX
- quiz and challenge submission flow
- doubt panel chat UI
- local progress tracking

### Backend

- FastAPI
- Groq API
- JSON-based MDN chunk store

Main responsibilities:

- generate quiz content
- generate challenge content
- answer topic-specific doubts
- enforce prompt constraints around the retrieved context

## API overview

- `POST /quiz`: returns a single multiple-choice question for a topic
- `POST /challenge`: returns a single output-prediction coding challenge
- `POST /doubt`: returns a contextual explanation for the learner's question

## Project structure

```text
DocEasy/
|-- frontend/        # React app
|-- backend/         # FastAPI app
|-- backend/data/    # MDN-derived learning data
```

## Local setup

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Optional environment variable:

```bash
VITE_API_URL=http://127.0.0.1:8000
```

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Required environment variable:

```bash
GROQ_API_KEY=your_key_here
```

## Topics currently covered

- Variables
- Data Types
- Functions
- Scope
- Closures
- Hoisting
- `this` keyword
- Arrays and Objects
- Event Loop
- Promises and Async/Await

## Strong points of the build

- Clear learning progression instead of open-ended chat only
- Context-aware tutoring tied to the learner's current tab
- Documentation-grounded prompt design
- Clean, modern UI with animated lesson flow
- Separation between frontend UX and backend generation services

## Current limitations

- Retrieval is topic-filtered and lightweight, not a full semantic vector search pipeline
- Progress is stored locally in the browser, not in a user account
- The project is currently focused on JavaScript topics only

## Demo link

https://doc-easy-alpha.vercel.app
