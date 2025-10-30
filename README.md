# ✨ Cadmus Software Engineer Homework Task

A **real-time collaborative text editor** built using **ProseMirror (TipTap)** with a **React + TypeScript** frontend and a **Node.js + Express + Prisma + PostgreSQL** backend.
This project showcases **live multi-user document editing, conflict resolution**, and **persistent synchronization** — built for the **Cadmus Software Engineer Homework Task**.

---

## ⚙️ Overview

- 🧱 **Architecture**: Full-stack monorepo (managed by pnpm)
- ⚛️ Frontend: React + TipTap + TailwindCSS
- 🟩 Backend: Node.js + Express + Prisma + PostgreSQL
- 🐳 Deployment: Docker + Docker Compose

---

## 🧠 Key Features

- ⚡ **Real-time Collaboration**: Smooth live updates and multi-user editing.
- 🧰 **Rich Editor Toolbar**: Formatting, links, undo/redo, and keyboard shortcuts.
- 🧮 **Dynamic Word Count**: Live updates for word and character stats.​
- 🔍 **Filter Views**: Toggle between content filters while writing.
- ♻️ **Reset Document**: Start fresh instantly with one click.
- ♿ **Accessible by Design**: Keyboard navigation and markdown-friendly.

---

## 🧩 Tech Stack

**🎨 Frontend**

```
| Technology              | Description                    |
| ----------------------- | ------------------------------ |
| ⚛️ React + TypeScript   | UI & component logic           |
| 🎨 Tailwind CSS         | Styling framework              |
| 🧠 TipTap (ProseMirror) | Rich-text collaborative editor |
| 💅 Lucide Icons         | Modern icon system             |
| ⚡ Vite                 | Dev & build tool               |
| 🧰 ESLint + Prettier    | Linting and formatting         |
```

**🖥️ Backend**

```
| Technology           | Description                |
| -------------------- | -------------------------- |
| 🟩 Node.js + Express | API & server framework     |
| 🗂️ Prisma ORM        | Database modeling          |
| 🐘 PostgreSQL        | Persistent storage         |
| 🔁 Nodemon           | Hot reload for development |
| 🧱 ts-node           | TypeScript runtime         |

```

**🧪 Dev Tools**

```
| Tool                 | Description                  |
| -------------------  | ---------------------------- |
| 📦 pnpm              | Monorepo & workspace manager |
| 🐳 Docker            | Containerization             |
| ✨ ESLint + Prettier | Code style enforcement       |
| ⚡ Vite              | Fast frontend builds         |

```

## 🧮 Project Structure

```
Cadmus Software Engineer Homework Task/
├── client/           # Frontend app (React + TipTap)
│   ├── src/
│   ├── public/
│   └── vite.config.ts
│
├── server/           # Backend app (Express + Prisma)
│   ├── src/
│   ├── prisma/
│   └── .env
│
├── docker-compose.yml
├── pnpm-workspace.yaml
├── package.json
└── README.md


```

---

## 🌍 Environment Setup

**🧾 Client .env**

```env
VITE_API_BASE_URL=http://localhost:4000
VITE_COLLAB_BASE=/collab
```

**🔐 Server .env**

```env
PORT=4000

POSTGRES_USER=your_db_user
POSTGRES_PASSWORD=your_db_password
POSTGRES_DB=your_db_name
POSTGRES_HOST=localhost
POSTGRES_PORT=5438

DATABASE_URL="postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_DB}?schema=public"

```

---

## 🚀 Getting Started

### 💡 All commands below should be executed from the root of the project.

### 🐳 Option 1: Run with Docker

```bash
docker compose up
```

### 📦 Option 2: Install Dependencies

```bash
pnpm install
pnpm run build:prisma
```

### 🧠 Option 3: Run Manually (with pnpm workspaces)

## Start backend:

```bash
pnpm --filter server dev
```

## Start frontend:

```bash
pnpm --filter client dev
```

App will be live at:  
👉 **Frontend**: `http://localhost:3000`  
👉 **Backend**: `http://localhost:4000`

---

## 🧑‍💻 Development Notes

**🧩 Monorepo Architecture**

- Managed by pnpm workspaces for unified dependency control.
- Client and Server act as isolated packages with shared linting and TypeScript config.

**🧠 Type Safety & Tooling**

- Full end-to-end type safety via TypeScript.
- ESLint + Prettier maintain consistent style across codebases.

**🔁 Collaboration Logic**

- Built on ProseMirror Collaboration Plugin for real-time conflict resolution.
- Each client maintains its own version and clientId for synchronized editing.

**🛠️ Future Enhancements**

- 🔒 Add JWT Authentication for real multi-user sessions.
- 🧪 Add testing suites with Vitest/Jest and Supertest.

---

## 🧪 Development Environment Used

| Tool    | Version      |
| ------- | ------------ |
| Node.js | v20.19.0     |
| PNPM    | v10.14.0     |
| Docker  | v28.1.1      |
| OS      | Ubuntu 23.04 |

## 🖼️ Snapshots

![📊 Dashboard Preview](/assets/app-dashboard.png)

## Working demo

![🎬 Working Demo](/assets/app-dashboard.gif)

```
🏁 Built with ❤️ using React, TipTap, Node.js, Prisma, and Docker.
```
