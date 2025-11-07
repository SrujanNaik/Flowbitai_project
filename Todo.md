Perfect — we will **start Step 1: Monorepo Creation + Install dependencies on Arch Linux**.

I will give you:

✅ CLI commands (Arch Linux compatible)
✅ Required packages
✅ Directory structure
✅ Commands to generate the Turborepo + Next.js + backend API app

---

# ✅ Step 1 — Setup Environment (Arch Linux)

### 1. Install essentials

Run:

```bash
sudo pacman -Syu git nodejs npm docker docker-compose python python-pip
```

### 2. Install **pnpm** (recommended over npm/yarn)

```bash
sudo npm install -g pnpm
```

### 3. Enable Docker and add user to docker group

```bash
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

⚠️ Re-login your terminal so docker group applies.

### 4. Install TurboRepo (global)

```bash
pnpm add -g turbo
```

---

## ✅ Step 2 — Create project folder (Monorepo)

```bash
mkdir flowbit-analytics
cd flowbit-analytics
```

---

## ✅ Step 3 — Initialize Turborepo

```bash
pnpm create turbo@latest .
```

Choose:

```
? Which template would you like to use → Custom
```

This creates a base monorepo.

---

## ✅ Step 4 — Create apps and services folders

```bash
mkdir -p apps/web apps/api services/vanna data
```

---

## ✅ Step 5 — Create Frontend (Next.js + Tailwind + TS)

Inside project root:

```bash
cd apps/web
pnpm create next-app@latest .
```

When prompted:

| Option        | Choose |
| ------------- | ------ |
| Typescript    | ✅ Yes  |
| App Router    | ✅ Yes  |
| TailwindCSS   | ✅ Yes  |
| ESLint        | ✅ Yes  |
| Src directory | ❌ No   |
| Import alias  | ✅ Yes  |

Your frontend folder is now ready.

---

## ✅ Step 6: Install shadcn/ui

Inside `apps/web/`:

```bash
pnpm dlx shadcn-ui init
```

Then install required components later using:

```bash
pnpm dlx shadcn-ui add button card input table dialog tabs
```

---

## ✅ Step 7: Create Backend API (Express + TypeScript)

From monorepo root:

```bash
cd apps/api
pnpm init -y
pnpm add express cors dotenv
pnpm add -D typescript ts-node @types/node @types/express
```

Generate TypeScript config:

```bash
pnpm tsc --init
```

---

## ✅ Backend starter files

Create:

```
apps/api/src/server.ts
```

Paste:

```ts
import express from "express";
import cors from "cors";
import dotenv from "dotenv";
dotenv.config();

const app = express();
app.use(cors());
app.use(express.json());

app.get("/", (req, res) => {
  res.json({ message: "API running..." });
});

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => console.log(`🚀 API running at port ${PORT}`));
```

Create **package.json scripts** in `apps/api/package.json`:

```json
"scripts": {
  "dev": "ts-node src/server.ts"
}
```

---

## ✅ Vanna AI microservice placeholder

Create:

```
services/vanna/server.py
```

Paste:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def ping():
    return {"status": "vanna-ai-ready"}
```

Install FastAPI + uvicorn:

```bash
cd services/vanna
pip install fastapi uvicorn
```

Run it:

```bash
uvicorn server:app --reload --port 8000
```

---

## ✅ **Turborepo root config**

In project root, `turbo.json` should look like:

```json
{
  "pipeline": {
    "dev": {
      "dependsOn": [],
      "cache": false
    }
  }
}
```

In root `package.json` add workspaces:

```json
{
  "private": true,
  "workspaces": [
    "apps/*",
    "services/*"
  ],
  "devDependencies": {
    "turbo": "latest"
  }
}
```

---

## ✅ Run Turbo (frontend + backend concurrently)

From project root:

```bash
pnpm turbo run dev
```

Expected output:

```
apps/api: API running at port 4000
apps/web: Ready on http://localhost:3000
```

---

# 📁 Final Directory Structure (after Step 1)

```
flowbit-analytics/
├── apps/
│   ├── web/             # Next.js + Tailwind + shadcn/ui
│   └── api/             # Express.js backend (Prisma later)
├── services/
│   └── vanna/           # FastAPI microservice
├── data/
│   └── Analytics_Test_Data.json
├── turbo.json
└── package.json
```

---

### ✅ Step 1 Completed.

> At this point, you have a working monorepo with frontend + backend running together.

---

## 🚀 Ready for Step 2?

Step 2 will be:

* Install Prisma
* Create schema based on your JSON dataset
* Seed PostgreSQL with IT

Just reply:

👉 **"Step 2"**

and I will generate:

* Prisma schema based on your actual dataset fields
* Seed script to ingest JSON → PostgreSQL
* Docker Compose file for database setup

Let’s move!

