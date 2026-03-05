## Vedis – Hands‑On System Architecture Lab

Vedis turns system design and AI engineering into a playable learning lab.  
You drag components onto a canvas, wire them together like real production systems, and earn XP as you complete architecture puzzles. A global leaderboard tracks XP, levels, and tracks completed across the platform.

![Vedis](images/Vedis.png)

---

For years I’ve been using Notion as my second brain — every AI idea, system design breakdown, and architecture sketch lived there as static pages.  
When I exported my workspace I ended up with **2,739 markdown notes** — including full curricula that looked roughly like:

```mermaid
flowchart TD
  A["Track 1 — Foundations & Building Blocks"] --> B["Level 1: Request → Cache → DB"]
  A --> C["Level 2: Load Balancer → App Server → DB Replica"]
  A --> D["Level 3: Message Queue → Worker → Object Store"]

  classDef note fill:#f5f0e8,stroke:#555,color:#111;
  class A,B,C,D note;
```

Vedis is what happens when those static notes stop being just text.  
Each bullet point and level row became a **playable game level**:

```mermaid
flowchart LR
  subgraph Static_Note["Static Note (Markdown)"]
    N1["Level: 'LLM Request-Response'"]
    N2["Components: Prompt, Tokenizer, Embedder, LLM, Decoder, Response"]
    N3["Hint: 'Prompt → Tokenizer → Embedder → LLM → Decoder → Response'"]
  end

  subgraph Game_Level["Interactive Level (Vedis Canvas)"]
    P["User Prompt 💬"] --> T["Tokenizer ✂️"]
    T --> E["Embedder 📊"]
    E --> L["LLM 🧠"]
    L --> Dd["Decoder 🎲"]
    Dd --> R["Text Response ✅"]
  end

  Static_Note --> Game_Level
```

The left side used to live as static markdown; the right side is what you drag, connect, and verify in the browser. The same curriculum text now drives level metadata, unlock rules, and the AI explanations you see when you finish a puzzle.

---

### Live URLs

- **Frontend (Netlify)**: `https://vedis.netlify.app`

![Vedis](images/Vedis-demo2.gif)

---

### Core Experience

- **Bookshelf → Newspaper → Game**
  - Start on the bookshelf, choose a domain.
  - Newspaper view shows tracks and levels as an old‑school engineering chronicle.
  - Click “Build Module” to enter the interactive canvas and complete the architecture puzzle.

- **Architecture Canvas**
  - Drag components (APIs, queues, databases, services, etc.) onto the canvas.
  - Connect outputs to inputs; each connection has pre‑written feedback.
  - When you hit **Verify**, the backend streams an AI explanation of your design.

- **Progress & XP**
  - Each completed level awards XP (e.g., 100 XP per level).
  - XP and progress drive the leaderboard and profile stats.

- **Leaderboard / Profile**
  - Shows total XP, levels completed, tracks completed.
  - Includes filters for Global, Domain, and Track leaderboards.

---

### Screenshots

**Bookshelf (choose a domain)**

![Bookshelf](images/Bookshelf.png)

**Tracks + newspaper curriculum**

![Tracks](images/Tracks.png)

**Pick a level**

![Level](images/Level.png)

**Interactive game canvas**

![Game](images/Game.png)

**Instant feedback (correct / wrong wiring)**

![Correct](images/Correct.png)

![Wrong](images/Wrong.png)

---

## AI System Architecture Lab — Full Curriculum
### Track Overview & Dependency Map

```
Track 1: Foundations           ──────────┐
Track 2: Prompt Engineering    ──┐       │
Track 3: RAG Systems           ◄─┤       │
Track 4: Agent Systems         ◄─┼───────┤
Track 5: Multi-Agent Systems   ◄─┘       │
Track 6: Protocols (MCP/A2A)   ◄─────────┤
Track 7: Fine-Tuning & Alignment         │
Track 8: Evaluation & Testing  ◄─────────┤
Track 9: Guardrails & Safety   ◄─────────┤
Track 10: Infrastructure & Ops ◄─────────┘
Track 11: Specialization Patterns
Track 12: Capstone Projects
```

## # System Design Lab — Full Curriculum
### Track Overview & Dependency Map

```
Track 1:  Foundations & Building Blocks       ──────────┐
Track 2:  Networking & Communication          ──┐       │
Track 3:  Storage & Data Models               ◄─┤       │
Track 4:  Caching & CDN                       ◄─┤       │
Track 5:  Databases & Data Stores             ◄─┼───────┤
Track 6:  Distributed Systems Core            ◄─┘       │
Track 7:  Message Queues & Streaming                    │
Track 8:  Microservices Architecture          ◄─────────┤
Track 9:  Security & Authentication                     │
Track 10: Observability & Reliability         ◄─────────┤
Track 11: Cloud Infrastructure & DevOps                 │
Track 12: Data Processing & Pipelines         ◄─────────┘
Track 13: Real-World System Designs (Intermediate)
Track 14: Real-World System Designs (Advanced)
```

---

### What This Repo Contains

- **`vedis-fe/` – Frontend**
  - Vite + React single‑page app
  - Bookshelf view for choosing domains (AI Engineering, System Design, etc.)
  - Curriculum “newspaper” view listing all tracks and levels
  - Interactive architecture canvas (drag‑and‑drop components, verify with AI)
  - Leaderboard / profile page with XP, levels, and tracks stats

- **`vedis-be/` – Backend**
  - Node + Express API
  - Prisma ORM targeting **Neon PostgreSQL**
  - Endpoints for curriculum, levels, progress, leaderboard, and user stats
  - Firebase Admin integration for secure auth and user sync

---

### High‑Level Architecture

- **Frontend**
  - React SPA built with **Vite**.
  - State for view routing (`bookshelf | newspaper | game | leaderboard`) managed in `App.jsx`.
  - Uses **Firebase Client SDK** for auth and retrieves an ID token for secure API calls.
  - Caches curriculum per domain in `localStorage`:
    - `vedis_curriculum_<domainId>` holds track + level structure.
    - On subsequent visits, UI renders instantly from cache, then refreshes progress.
  - Offline progress:
    - If saving progress fails, completed `levelId`s are stored in
      `vedis_offline_progress_<userId>`.
    - When the browser comes back online, these are synced to the backend and cleared.

- **Backend**
  - Express app in `vedis-be/index.ts`.
  - **Prisma models**:
    - `User` – maps Firebase UID to internal cuid, holds `totalXP`.
    - `Domain`, `Track`, `Stage`, `Level` – define the curriculum.
    - `UserProgress` – `(userId, levelId, completed, completedAt)`.
  - Key routes:
    - `POST /api/user/sync` – upserts user profile from Firebase, returns internal user id.
    - `GET /api/domains` – bookshelf list.
    - `GET /api/curriculum?domainId=...` – tracks + levels for a domain.
    - `GET /api/levels/:id` – full level definition (components, connections, hints).
    - `POST /api/progress` – mark level completed, increment XP.
    - `GET /api/progress/:userId` – list of completed level IDs.
    - `GET /api/user/stats/:userId` – XP + levels + tracks for profile/leaderboard.
    - `GET /api/leaderboard` – top users by XP (optionally filtered by domain/track).
    - `POST /api/canvas-explain` – forwards canvas state to NVIDIA‑powered LLM for
      streamed explanations.


---

Music by <a href="https://pixabay.com/users/the_mountain-3616498/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=487009">Dmitrii Kolesnikov</a> from <a href="https://pixabay.com/music//?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=487009">Pixabay</a>