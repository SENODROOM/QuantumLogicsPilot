# Automation Agent Prompt

```
# 1️⃣ Install all project‑level tools
npm install                     # uses root package.json (lines 5‑11)

# 2️⃣ Install backend dependencies
npm install --prefix backend    # reads backend/package.json (lines 2‑15)

# 3️⃣ Install frontend dependencies
npm install --prefix frontend   # reads frontend/package.json (lines 5‑18)

# 4️⃣ Set up environment variables
cp .env.example .env            # described in README.md line 12

# 5️⃣ Start both servers together (concurrently)
npm run dev                     # runs the "dev" script from root package.json (lines 5‑9)
```

**What each step does**

1. Installs the root tools (ESLint, Prettier, concurrently, etc.).
2. Installs Express, CORS, dotenv, mongoose for the API server.
3. Installs React, Axios and related libraries for the UI.
4. Copies the example environment file so the backend and frontend know which ports to use.
5. Launches the backend (`backend/server.js`) and the React dev server at the same time.
