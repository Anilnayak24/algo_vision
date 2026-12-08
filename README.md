# AlgoVision AI - Interactive Algorithm Learning Platform

**AlgoVision AI** is a modern, developer-focused algorithm learning platform where users can paste JavaScript code or select standard algorithms, instrument the AST in real time, and visually inspect executions step by step.

## 🚀 Key Features

- **Split-Screen Code Playground**:
  - Embedded Monaco code editor with real-time execution line highlighting
  - Live animated vertical bars for sorting algorithms (comparisons, swaps, pivots, sorted states)
  - Interactive element row with dynamic pointers (`low`, `mid`, `high`) for searching algorithms
  - Variable inspector displaying runtime variable tables and mutation updates
  - Call stack inspector capturing recursion depth and function invocation frames
  - Timeline scrubbing bar and full playback controls (Play, Pause, Step Next/Prev, Restart, Speeds: 0.25x to 4x)
- **Babel AST Instrumentation**:
  - Real JavaScript code instrumentation using `@babel/parser` and `@babel/traverse`
  - Injection of trace monitors that snapshot memory states at every single step
  - Real execution (zero simulated or faked states)
- **Security Sandbox**:
  - Pre-execution AST validation rejecting dangerous identifiers (`process`, `require`, `eval`, `child_process`, `fs`, `Function`)
  - Execution inside Node's isolated `node:vm` context with strict timeouts (2500ms) and step bounds (3,000 steps)
- **AI Pedagogical Narration**:
  - Beginner-friendly breakdowns for every step: *What happened?*, *Why did it happen?*, *Which variables changed?*, *What happens next?*
  - Support for Google Gemini 1.5 and OpenAI models
  - Built-in, high-performance local heuristic fallback engine when external API keys are omitted
- **Interactive Quiz Mode**:
  - Pauses execution and dynamically asks *"What happens next?"*
  - Multiple-choice options with confetti animations upon correct selection and explanatory answers
- **Empirical Complexity Benchmarker**:
  - Measures comparisons, swaps, assignments, and execution duration across varying input sizes ($N \in [10, 25, 50, 100, 200, 350]$)
  - Interactive SVG charts contrasting measured operation counts with theoretical Big-O bounds ($O(n^2), O(n \log n), O(n), O(\log n)$)
- **Prisma ORM & SQLite Persistence**:
  - Stores execution history, metrics, and quiz scores
  - Configurable for PostgreSQL or zero-config local SQLite (`file:./dev.db`)

---

## 📁 Project Directory Structure

```
AI_Code_Analyser/
├── package.json                   # Root workspace scripts & concurrently launcher
├── README.md
├── server/
│   ├── package.json               # Express, Babel, Prisma, VM dependencies
│   ├── .env                       # Environment variables
│   ├── .env.example               # Example environment variables
│   ├── prisma/
│   │   ├── schema.prisma          # Database schema (User, Execution, QuizAttempt)
│   │   └── dev.db                 # SQLite database file
│   └── src/
│       ├── index.js               # Express application entrypoint
│       ├── engine/
│       │   ├── templates.js       # 7 core supported algorithm templates
│       │   ├── instrumenter.js    # Babel AST parser, validator & transformer
│       │   ├── runner.js          # VM execution sandbox & precision tracer
│       │   └── complexity.js      # Multi-size empirical complexity benchmarker
│       ├── services/
│       │   ├── aiService.js       # Gemini, OpenAI & local heuristic narration
│       │   └── db.js              # Prisma client instance & default user seeding
│       └── routes/
│           ├── execution.js       # POST /api/execute
│           ├── templates.js       # GET /api/templates
│           ├── analysis.js        # POST /api/analysis/benchmark
│           ├── ai.js              # POST /api/ai/explain-step, GET /api/ai/overview/:id
│           ├── quiz.js            # POST /api/quiz/generate, POST /api/quiz/submit
│           ├── history.js         # GET, DELETE /api/history
│           └── auth.js            # GET /api/auth/user
└── client/
    ├── package.json               # React, Vite, Tailwind, Monaco, Framer Motion
    ├── vite.config.js             # Vite config with API proxy
    ├── tailwind.config.js         # Dark developer-theme palette
    ├── postcss.config.js
    ├── index.html
    └── src/
        ├── main.jsx               # React entrypoint
        ├── App.jsx                # Application shell with tab routing
        ├── index.css              # Custom scrollbars & Monaco line highlights
        ├── services/
        │   └── api.js             # Full frontend API client
        └── components/
            ├── layout/
            │   ├── Sidebar.jsx    # Primary navigation sidebar
            │   └── Header.jsx     # Top workspace header & status indicators
            ├── dashboard/
            │   └── Dashboard.jsx  # Welcome hero, stats, recent executions
            ├── playground/
            │   └── CodePlayground.jsx # Split editor + visualizer workspace
            ├── visualizer/
            │   ├── VisualizerCanvas.jsx  # Animated bars & searching array
            │   ├── Controls.jsx          # Playback & timeline slider
            │   ├── VariableInspector.jsx # Live variable key-value table
            │   ├── CallStackInspector.jsx# Recursion depth frames
            │   └── AINarrationCard.jsx   # Step-by-step AI explanation card
            ├── complexity/
            │   └── ComplexityAnalyzer.jsx # Empirical SVG charts vs Big-O
            ├── quiz/
            │   └── QuizCenter.jsx        # Step prediction challenge
            ├── library/
            │   └── AlgorithmLibrary.jsx  # Algorithm catalog & filter cards
            └── settings/
                └── Settings.jsx          # AI engine & sandbox settings
```

---

## 🛠️ Installation Commands

Run in the project root:

```bash
# 1. Install root, server, and client dependencies
npm run install:all

# 2. Initialize Prisma database
cd server && npx prisma db push && cd ..
```

---

## ⚙️ Environment Variables

Defined in `server/.env` (and documented in `server/.env.example`):

```env
PORT=5000
DATABASE_URL="file:./dev.db" # Default zero-config SQLite, or postgresql://...
GEMINI_API_KEY=""           # Optional: Google Gemini API key for AI narration
OPENAI_API_KEY=""           # Optional: Alternative OpenAI API key
NODE_ENV="development"
```

> **Note**: If `GEMINI_API_KEY` and `OPENAI_API_KEY` are not set, the platform will automatically run its built-in **Local Heuristic Narration Engine**, providing complete step explanations and quizzes with zero configuration.

---

## 💻 Local Development Command

To start both the backend server and frontend client concurrently:

```bash
npm run dev
```

- **Frontend Client**: [http://localhost:5173](http://localhost:5173)
- **Backend API Server**: [http://localhost:5000](http://localhost:5000)

Alternatively, you can run them separately:

```bash
# Start backend server with native file watching
npm run dev:server

# Start frontend client with Vite HMR
npm run dev:client
```
