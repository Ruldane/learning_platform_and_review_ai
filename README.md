<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F1C,50:0E5E55,100:2BB3A0&height=240&section=header&text=Tremplin&fontSize=72&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=Your%20learning%20and%20career%20platform%2C%20run%20by%20AI%20agents%20on%20your%20own%20machine&descSize=19&descAlignY=58&descColor=E3F6F2" width="100%" alt="Tremplin: a learning and career platform run by AI agents" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=2BB3A0&center=true&vCenter=true&width=760&height=46&lines=A+Council+of+agents+designs+your+program.;A+Lesson+Factory+writes+and+fact-checks+every+lesson.;Your+notes+become+the+memory+of+your+tutors.;Agents+propose.+You+decide.;Everything+runs+on+your+computer." alt="A Council of agents designs your program. A Lesson Factory writes and fact-checks every lesson. Agents propose, you decide." /></a>

<p>
<img src="https://img.shields.io/badge/LangGraph-agents-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/FastAPI-async-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
<img src="https://img.shields.io/badge/Qdrant-vectors-DC244C?style=for-the-badge" alt="Qdrant" />
<img src="https://img.shields.io/badge/MCP-server-6C63FF?style=for-the-badge" alt="MCP server" />
<img src="https://img.shields.io/badge/Docker-local--first-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker, local-first" />
</p>

<p>
<a href="https://github.com/Ruldane/resume-studio"><img src="https://img.shields.io/badge/Works_with-Resume_Studio-0E5E55?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Works with Resume Studio" /></a>
</p>

**[What it does](#-what-tremplin-does) · [A look inside](#-a-look-inside) · [Tremplin + Resume Studio](#-tremplin--resume-studio) · [How it works](#%EF%B8%8F-how-everything-works) · [Setup](#setup) · [MCP](#mcp-access-for-claude-code-and-codex) · [Development](#development)**

</div>

---

Tremplin is a local learning and career platform powered by AI agents. It runs in Docker
and uses a React interface, a FastAPI backend, SQLite, and Qdrant. You can run it as a
personal workspace or enable Google sign-in to share an installation with a few people.

You give it a goal. A **Council** of agents debates how to get there and proposes a program. A **Lesson Factory**
researches, writes and fact-checks every lesson. Tutors, quizzes, a sandboxed IDE, a daily podcast and spaced review
turn the program into a habit, and everything you learn becomes **evidence** you can use when you apply for a job.
Agents do the legwork; every decision that matters waits for you.

<div align="center">

| 🤖 **36** | 🎭 **39** | 🧩 **73** | 🔌 **411** | ⏰ **15** | 🧪 **1,291** |
|:---:|:---:|:---:|:---:|:---:|:---:|
| agent workflows (LangGraph) | agent roles with their own prompts | features, one folder each side | MCP actions with access levels | scheduled jobs | test files, plus 62 Playwright journeys |

</div>

See the [product specification](SPEC.md), [decision log](DECISIONS.md) (300+ recorded decisions), and
[implementation plans](docs/superpowers/plans/) for details. For moving to another
computer or restoring a backup, see the
[installation and migration guide](docs/INSTALLATION-ET-MIGRATION.md).

---

## ✨ What Tremplin does

<table>
<tr>
<td width="33%" valign="top">

### 🎓 Learn

- **Learning Council** turns a goal and your availability into a program proposal you can change or approve.
- **Lesson Factory** writes every lesson from 3–6 sources it kept, then checks it.
- Quizzes, flashcards with **spaced review**, a Tutor, a professor in each lesson, a daily **podcast** and a **book**
  of your program.
- **Skills map** and **knowledge galaxy** show what you know and what is missing.

</td>
<td width="33%" valign="top">

### 🛠️ Practise

- A **Python IDE** whose code runs in an isolated container without network access.
- An agent writes exercises, reviews your code and **proposes** fixes you accept or refuse.
- **Projects**, missions, on-call incident drills, code trials and system-design sessions.
- A **portfolio** and proof packets collect the evidence of what you built.

</td>
<td width="33%" valign="top">

### 🚀 Get hired

- Import a **résumé or LinkedIn profile** into a master profile.
- Save **job postings**, compare them with your skills and plan the gaps.
- Tailor an **application kit**, face a simulated **hiring committee**, practise **interviews**.
- A **market radar** and a daily brief keep you on track.

</td>
</tr>
</table>

---

## 📸 A look inside

<p align="center">
  <img src="docs/readme/program-week.png" width="100%" alt="A six-week program, week 1 laid out day by day: each task has its type, its duration and a done criterion, within the week's time cap.">
  <br><sub><b>A program, week by week.</b> Every task is placed on a day that has room for it, and the week stays under its time cap.</sub>
</p>

<table>
<tr>
<td width="50%" valign="top">
<img src="docs/readme/quiz.png" alt="A module quiz with multiple-choice questions on prompts and structured output.">
<br><sub><b>A quiz per module.</b> 80% validates the skill; a miss adds reviews to your schedule.</sub>
</td>
<td width="50%" valign="top">
<img src="docs/readme/posting-gap.png" alt="A job posting compared with the profile: a match score and, for each required skill, the week of the program that covers it.">
<br><sub><b>A posting against your skills.</b> Each gap shows the program week that covers it, or can be added to it.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="docs/readme/applications.png" alt="The application tracking board with columns from To apply to Withdrawn, a response rate and an average response time.">
<br><sub><b>Applications tracking.</b> A board by status, response rate, response time and follow-ups due.</sub>
</td>
<td width="50%" valign="top">
<img src="docs/readme/mcp-access.png" alt="The MCP access page: one switch turns all access on or off, then the local relay and the tokens.">
<br><sub><b>MCP access.</b> One switch for everything, scoped tokens, and a history you can undo.</sub>
</td>
</tr>
</table>

<sub>Captured on the end-to-end test server, with fake providers and invented data: the profile, Northwind Robotics and
the other companies are fictional.</sub>

---

## 🤝 Tremplin + Resume Studio

[**Resume Studio**](https://github.com/Ruldane/resume-studio) is Tremplin's sister project: an evidence-led CV and
application studio where every change the AI proposes to a tailored CV must cite a confirmed fact. The two apps stay
separate and talk through **Tremplin's MCP server**, with a token you create in Tremplin and scope yourself.

- **What you learn becomes evidence.** Resume Studio reads your Tremplin learning record (quizzes, study sessions,
  programs) and turns it into *proposed* claims. You confirm each one before it can appear in a CV. A program in
  progress is worded as "currently following", never as mastery, and rows that came from your CV are skipped so
  nothing is counted twice.
- **What a job asks for becomes a learning plan.** When an application shows missing skills, Resume Studio sends the
  posting to your Tremplin, relaunches the gap analysis and asks Tremplin to plan the top missing skills. Tremplin
  proposes; you confirm the plan in Tremplin.
- **Nothing leaves for an employer.** Both directions only touch your own two apps.

```mermaid
flowchart TB
    subgraph T["🎓 Tremplin — learn"]
        direction LR
        TL["Quizzes · study sessions · programs"]
        TP["Postings + gap analysis"]
        TG["Learning plan<br/>for the missing skills"]
        TP --> TG
    end
    subgraph R["📄 Resume Studio — apply"]
        direction LR
        RE["Evidence claims<br/>(you confirm each one)"]
        RA["Application<br/>requirement matching"]
        RC["Tailored CV + letter<br/>every change cites a claim"]
        RE --> RC
        RA --> RC
    end
    TL -- "MCP · skill_transfer_list_proofs" --> RE
    RA -- "MCP · postings_write_posting<br/>gap_plan_missing_skills" --> TP
    TG -. "you learn, the record grows" .-> TL

    classDef t fill:#0E5E55,stroke:#2BB3A0,color:#fff
    classDef r fill:#3B2F8F,stroke:#8B85FF,color:#fff
    class TL,TP,TG t
    class RE,RA,RC r
```

The loop closes on its own: apply → discover a gap → learn it in Tremplin → the new learning comes back to Resume
Studio as evidence → the next CV is stronger, and every line of it is still true.

---

## ⚙️ How everything works

### 🏗️ The pieces

Everything runs on your computer. The browser talks to one FastAPI backend, which holds
the business rules and stores your workspace in SQLite. Qdrant stores the vectors that make
your documents searchable, and a local Ollama instance computes them with the `bge-m3`
model. Code you run in the IDE goes to a separate sandbox container with no network access.
The same backend also serves the MCP endpoint (`/mcp`) used by Claude Code and Codex. A
small relay, installed outside Docker, connects the parts that live on your computer.

```mermaid
flowchart LR
    Browser["🖥️ Browser<br/>React 19 · TanStack Query"] <-->|"HTTP + WebSocket"| API["⚡ FastAPI backend<br/>routers → services → repositories"]
    MCPClient["🤖 Claude Code · Codex<br/>Resume Studio"] <-->|"MCP + scoped token"| API
    API --> SQLite[("🗄️ SQLite<br/>your workspace")]
    API --> Qdrant[("🧭 Qdrant<br/>search vectors")]
    API --> Ollama["🦙 Ollama<br/>bge-m3 embeddings"]
    API --> Sandbox["📦 IDE sandbox<br/>no network"]
    API --> LLM["🧠 Model providers<br/>or played steps"]
    API --> Search["🔎 SearXNG · Brave<br/>Gotenberg"]
    Relay["🔁 Relay on your computer"] -->|"Brain sync + played steps"| API

    classDef core fill:#0E5E55,stroke:#2BB3A0,color:#fff
    classDef store fill:#1F2937,stroke:#2BB3A0,color:#fff
    class API core
    class SQLite,Qdrant store
```

### 🔄 The learning loop

```mermaid
flowchart TB
    Goal(["🎯 Goal + availability"]) --> Council["🏛️ Learning Council<br/>debates and proposes"]
    Council --> Choice{"👤 You choose,<br/>edit or ask again"}
    Choice -->|"another round"| Council
    Choice -->|"approve"| Factory["🏭 Lesson Factory<br/>writes + verifies each lesson"]
    Factory --> Study["📚 Lessons · quizzes · flashcards<br/>IDE · podcast · book"]
    Study --> Skills["🗺️ Skills map + evidence"]
    Skills --> Replan["🔁 Replan when life happens"]
    Replan --> Study
    Skills --> Career["🚀 Postings · gaps · applications"]
    Career -->|"missing skills"| Goal

    classDef human fill:#B45309,stroke:#F59E0B,color:#fff
    class Choice human
```

### 🏛️ Inside the Learning Council

The Moderator frames your goal and asks you to confirm the framing (first checkpoint). The Scout researches sources
and spots practitioners worth following. Four debaters (Strategist, Practitioner, Scout and Skeptic) argue in rounds,
the Scribe writes the prerequisites and the minutes, and the Strategist turns them into proposals. You choose one,
edit it, or ask for another round (second checkpoint).

```mermaid
flowchart TB
    F["🎙️ Moderator<br/>frames the goal"] --> C1{"👤 Checkpoint 1<br/>framing OK?"}
    C1 --> S["🔭 Scout<br/>plan · search · read · judge"]
    S --> D["💬 Debate rounds<br/>Strategist · Practitioner · Scout · Skeptic"]
    D --> M["📝 Scribe<br/>prerequisites + minutes"]
    M --> P["♟️ Strategist<br/>program proposals"]
    P --> C2{"👤 Checkpoint 2<br/>your choice"}
    C2 -->|"another round"| D
    C2 -->|"chosen"| Out(["📅 Program"])

    classDef human fill:#B45309,stroke:#F59E0B,color:#fff
    class C1,C2 human
```

### 🏭 Inside the Lesson Factory

For each module of an approved program, the Scout keeps 3 to 6 sources, the Writer drafts only from them, and the
Verifier runs deterministic checks (structure, citations, copied passages) before a model checks the claims. Two
revisions at most: then the lesson is published or marked as failed, never quietly shipped.

```mermaid
flowchart LR
    B(["📦 Module brief"]) --> SC["🔭 Scout<br/>search · read · judge"]
    SC --> PK{"3–6 sources kept?"}
    PK -->|"none"| FAIL["❌ Marked as failed"]
    PK -->|"yes"| W["✍️ Writer<br/>drafts from the sources only"]
    W --> V["🔍 Verifier<br/>1. deterministic checks<br/>2. model checks the claims"]
    V -->|"compliant"| PUB["✅ Published"]
    V -->|"problems, revisions < 2"| W
    V -->|"still failing"| FAIL
    PUB --> N(["➡️ Next module"])
    FAIL --> N

    classDef ok fill:#047857,stroke:#34D399,color:#fff
    classDef ko fill:#9F1239,stroke:#FB7185,color:#fff
    class PUB ok
    class FAIL ko
```

### 💼 The career pipeline

```mermaid
flowchart LR
    CV["📄 Résumé or LinkedIn"] --> Cap["cv_capture<br/>master profile"]
    Post["🔗 Job posting<br/>link or text"] --> Gap["gap_analysis<br/>skills vs requirements"]
    Cap --> Gap
    Radar["📡 market_radar"] --> Post
    Gap --> Kit["application_kit<br/>CV · letter · answers"]
    Said(["💬 I applied to X yesterday"]) --> Intake["application_intake<br/>you confirm the record"]
    Intake --> Track["📌 Application tracking<br/>reminders · stats"]
    Kit --> Track
    Kit --> Review["cv_review"]
    Kit --> Committee["hiring_committee<br/>4 personas · 2 rounds · vote"]
    Kit --> Interview["interview<br/>practice and debrief"]
    Gap -->|"missing skills"| Learn(["🎓 back to the learning loop"])

    classDef agent fill:#3B2F8F,stroke:#8B85FF,color:#fff
    class Cap,Gap,Intake,Kit,Review,Committee,Interview,Radar agent
```

The hiring committee is a good example of the house style: four personas read the CV against the offer, speak in a
fixed rotation over two rounds and vote. Code, not a model, decides the speaking order and the verdict (majority; a
tie gives "maybe"), and the committee makes at most 17 model calls.

### 🚦 What happens when you launch a workflow

Each workflow (the Council, the Lesson Factory, a résumé review, an interview) is a graph
of agents. When you launch one, the backend creates a session, returns its id at once, and
runs the graph in the background. Each agent asks for a model of a given tier (`fast`,
`standard`, `strong`, or `vision`) and the backend resolves it from your settings. Progress,
sources, and costs stream to the browser over a WebSocket. When the graph needs a decision,
it pauses and waits for you; nothing is approved on your behalf. Results and the session
history are saved in your workspace, so you can close the tab and come back.

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant API as ⚡ Backend
    participant Graph as 🕸️ Agent graph
    participant Model as 🧠 Model
    You->>API: Launch a workflow
    API-->>You: session_id (immediately)
    API->>Graph: Run in the background
    loop Each agent step
        Graph->>Model: Prompt for the agent's tier
        Model-->>Graph: Answer (checked against a schema)
        Graph-->>You: Progress, sources, costs over WebSocket
    end
    Graph-->>You: Question or approval needed
    Note over Graph: Paused on a checkpoint.<br/>Close the tab, come back later.
    You->>Graph: Your decision
    Graph-->>You: Result saved in your workspace
```

### 🎭 Who runs the agents

The **Who runs the agents** menu chooses where the model answers come from, globally or for
a single launch:

- **Use my settings**: each agent uses the model chosen for its tier in
  **Settings > Models and keys**, with your Claude, OpenAI, or GLM key.
- **Claude API**, **OpenAI API**, or **GLM API**: every agent of the launch uses that
  provider.
- **Claude Code (MCP)** or **Codex (MCP)**: the steps are *played*. Tremplin prepares each
  agent's brief and waits. The relay checks Tremplin every two minutes, starts the client in
  the background (`claude -p --model sonnet` by default), and the client answers through
  `agents_play_brief` and `agents_play_submit`. The client uses its own subscription, so the
  launch costs nothing in Tremplin. Tremplin still checks every answer and keeps the
  approvals for you.

```mermaid
sequenceDiagram
    autonumber
    participant T as ⚡ Tremplin
    participant R as 🔁 Relay
    participant C as 🤖 Claude Code / Codex
    T->>T: Graph reaches a played step,<br/>writes the agent's brief
    loop every 2 minutes
        R->>T: Anything to play?
    end
    R->>C: Start claude -p in the background
    C->>T: agents_play_brief
    T-->>C: Brief, sources, output schema
    C->>T: agents_play_submit
    T->>T: Validate the answer,<br/>resume the graph
    Note over T: Approvals still wait for you
```

See [relay/README.md](relay/README.md) to install and pair the relay.

### 🔌 The MCP server: Tremplin as a toolbox for your agents

Tremplin is also an **MCP server**. Claude Code, Codex and Resume Studio connect to `http://127.0.0.1:8000/mcp` and get
**411 actions** across the features: read your progress, add a job posting, prepare a program and its quizzes, run code
in the IDE, launch a workflow and follow it, or *play* the agents of a workflow with their own model.

**What an agent can do with it**

| | Examples |
|---|---|
| 📖 Read | your programs, lessons, quiz attempts, skills map, postings, applications, costs, the Brain |
| ✍️ Prepare | a learning goal, a program and its quizzes, a job posting, an IDE exercise, notes and fix proposals |
| 🚀 Launch | any workflow (`graph_<name>` or a feature route such as `postings_add_posting`), then follow it with `sessions_get_session` |
| 🎭 Play | each agent step of a workflow with its own model (`agents_play_brief` → `agents_play_submit`), at no cost in Tremplin |
| 🧪 Practise | read an exercise, run code in the sandbox, propose a fix tied to the file's SHA-256 so you review it |

**How a call works.** There is no second API behind MCP. Each tool is declared next to its feature (`mcp.py`) and maps
to a real route of the app: the call becomes **the same HTTP request the interface sends**, made in-process under the
token's identity. Same validation, same per-account isolation, same business rules.

```mermaid
sequenceDiagram
    autonumber
    participant C as 🤖 Claude Code · Codex<br/>Resume Studio
    participant E as 🔌 /mcp endpoint
    participant G as 🛂 Gate
    participant D as 📮 Dispatcher
    participant A as ⚡ The app's own route
    C->>E: tools/call + Bearer tmcp_…
    E->>G: master switch on? token valid,<br/>in scope, not expired? limits?
    G-->>C: 401 · 403 · 429 retry_after
    G->>D: allowed
    alt Level 1 · read
        D->>A: internal request
    else Level 2 · write you can undo
        D->>A: internal request, every row change recorded
    else Level 3 · needs you
        D->>D: file a "To confirm" request<br/>(nothing is sent yet)
        D-->>C: pending_confirmation
    end
    A-->>D: response
    D-->>C: {ok, data, notice}<br/>web text fenced as untrusted, keys masked
```

**The four access levels.** Every action declares one, and you choose the scope, the access mode (read-only by
default) and the expiry (1, 7, 30 or 90 days) of each token. The master switch is off until you turn it on.

```mermaid
flowchart LR
    L1["1️⃣ Read<br/>answers at once"] --> L2["2️⃣ Write you can undo<br/>from the MCP history"] --> L3["3️⃣ 'To confirm' request<br/>you approve within 24 h"] --> L4["4️⃣ App only<br/>sign-in · keys · models · tokens"]
    classDef l1 fill:#047857,stroke:#34D399,color:#fff
    classDef l2 fill:#0E5E55,stroke:#2BB3A0,color:#fff
    classDef l3 fill:#B45309,stroke:#F59E0B,color:#fff
    classDef l4 fill:#9F1239,stroke:#FB7185,color:#fff
    class L1 l1
    class L2 l2
    class L3 l3
    class L4 l4
```

- **Level 2 undo is real.** While a level 2 call runs, every row it adds, changes or deletes is recorded with its state
  before and after. Undo restores them in one transaction, only if each row is still as the call left it; otherwise it
  refuses with a 409 and writes nothing.
- **Level 3 waits for you.** Deleting, sending, writing to the master profile, answering a quiz, rating a flashcard or
  submitting work opens a **To confirm** request with a full preview. Nothing happens before your click.
- **Level 4 never goes through MCP.** Sign-in, API keys, model settings, tokens and pairing stay in the app.
- **Untrusted text stays data.** Fields that come from the web or a third party (postings, page extracts) are wrapped
  in `<donnee_non_fiable>` fences that a trapped text cannot close, and any key-like string is masked.
- **Limits per token**: 60 calls and 10 writes per minute, 1,000 calls and 100 writes per rolling 24 hours, 20 level 3
  requests a day, 2 code runs per minute, and 30 workflow launches per account per day.
- **Nothing slips through.** A coverage test reads the real routes and graphs of the app: each one is declared with its
  action and level, or excluded with a reason. A new route without an MCP decision fails the test suite.

Connect Claude Code in one line, with a token created in **Settings > MCP access**:

```bash
claude mcp add --transport http tremplin http://127.0.0.1:8000/mcp --header "Authorization: Bearer tmcp_…"
```

The [MCP guide](docs/mcp/AGENTS.md) is written for the agent itself: rules of conduct, levels, limits, how to play a
workflow and how to propose a fix in the IDE.

### 🧠 The Brain: how your notes are connected

The Brain makes your own notes and documents (for example an Obsidian vault) part of
Tremplin's memory. You declare folders on the **Brain** page and connect the sync relay.
The backend never opens your disk: it only checks the folder names lexically. The relay
reads the folders on your computer, skips technical folders (`.git`, `.obsidian`, and the
exclusions you set), and sends new or changed Markdown, text, PDF, Word, and code files to
the backend with its own token. The backend indexes them: it extracts the text, computes
vectors with `bge-m3`, and stores them in Qdrant under your account. A note you edit or
delete is replaced or removed at the next sync, and older versions stop being searched.

```mermaid
flowchart LR
    Folders["📁 Folders on your computer"] --> Relay["🔁 Sync relay"]
    Relay -->|"Changed files, own token"| Sync["⚡ Backend: Brain sync"]
    Sync --> Index["Text extraction +<br/>bge-m3 vectors"]
    Index --> Qdrant[("🧭 Qdrant, per account")]
    Qdrant --> Librarian["📚 Ask the Brain (librarian)"]
    Qdrant --> Tutor["🎓 Learning conversations,<br/>podcast, book"]
    Qdrant --> Galaxy["🌌 Knowledge galaxy and Memory"]
```

The indexed notes are then used across the app:

- **Ask the Brain** opens a conversation with the librarian, who answers from your
  documents and cites them.
- Learning conversations, the podcast, and the book bring in your most relevant active
  notes (up to five per request) as study material.
- The **Knowledge galaxy** links your notes to your skills and shows the gaps of your
  current program; every note stays readable in **Memory**.

The Brain page shows the relay status: connected when the relay has called in the last ten
minutes, with the import progress and an estimate for the remaining files.

### ⏰ While you sleep

Fifteen scheduled jobs keep the workspace alive without a single click: the **daily brief** and the **daily podcast**,
**lessons due** and **reminders**, the **weekly review**, **skill snapshots**, the **market radar**, a monthly
**ATS refresh** (a research session on how applicant tracking systems read a CV), the **reading stack**, **lesson updates** when sources change, **project briefs**, your own
**routines**, the **book** refresh, and housekeeping for vectors and MCP tokens.

### 🧱 Built to stay honest

- **One folder per feature, on both sides**, with matching names; a new feature is one folder plus one line in each
  registry. Import contracts are enforced by import-linter in the pre-commit hooks: features never reach into another feature's internals.
- **Contract first**: the backend and the frontend share only `contracts/openapi.json`; frontend types are generated
  from it.
- **Every table is scoped to its owner** and every route has a two-user isolation test.
- **Tests never call a real model**: scripted models and fake providers, including in the Playwright journeys.
- **Plain code where an answer must not vary**: revision caps, debate rounds, verdicts, daily launch limits.

---

## Setup

- Docker and Docker Compose **2.24 or later** for optional `env_file` entries. Check
  with `docker compose version`.
- For backend development, [uv](https://docs.astral.sh/uv/) with uv-managed Python 3.12.
- For frontend development, Node.js 22 or later and pnpm (`corepack enable`).

```bash
cp .env.example .env    # Add one LLM key now or enter it later in the app.
docker compose up -d
# Open http://localhost:5173
```

One provider key is enough (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or `ZAI_API_KEY`).
`BRAVE_API_KEY` is optional. The remaining settings in `.env.example` have defaults
and let you change ports, use a host Ollama instance, or enable Google sign-in.

- On first startup, Docker builds the images and downloads the `bge-m3` embedding
  model (about 1.2 GB). Run `docker compose logs -f ollama-init` to watch the download.
  The app responds during the download, and the initialization service exits when finished.
- First-run setup covers service health and model download progress, what leaves the
  computer, API key verification, optional résumé and LinkedIn profile import, and
  availability. It appears once per workspace. The public
  `GET /api/v1/health/embedding` endpoint returns `present`, `percent` (0–100), and a
  message. If the model is missing, the backend requests a single download from Ollama.
- Check the indicator in the browser or run `curl -s http://localhost:8000/api/v1/health`.
  The response is `"status": "ok"` when the database, four services, and at least one
  LLM key are available. `"degraded"` lists what is missing.
- In **Settings > Models and keys**, you can enter keys that take precedence over
  those in `.env`. Tremplin encrypts them in `app_data` and shows their last four
  characters.
- `docker compose down` stops the app and keeps `app_data`, `qdrant_data`, and
  `ollama_data`. Adding `-v` deletes those volumes and their contents.

### Change the published ports

The interface (5173), API (8000), and Qdrant (6333) publish on `127.0.0.1`. If a port is
in use, set the corresponding value in `.env`.

```dotenv
FRONTEND_PORT=5174
BACKEND_PORT=8001
QDRANT_PORT=6335
```

Run `docker compose up -d --build` afterward. The frontend gets the API address at
build time. The backend's default allowed origin follows `FRONTEND_PORT` and accepts
both `localhost` and `127.0.0.1`. For other origins, set the full comma-separated
list, for example `CORS_ORIGIN=http://localhost:5174,http://localhost:4173`.

### Use host Ollama on macOS

Docker cannot access the GPU on macOS. To use Ollama on your Mac, uncomment
`OLLAMA_BASE_URL=http://host.docker.internal:11434` in `.env` and run `ollama pull bge-m3`
on the host. The `ollama-init` service downloads into the container's Ollama instance.

### Configuration

| Variable | Purpose | Default |
| --- | --- | --- |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `ZAI_API_KEY` | LLM provider keys | Empty |
| `BRAVE_API_KEY` | Optional Brave web search | Empty |
| `AUTH_MODE` | `local` workspace or `google` sign-in | `local` |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth client | Empty |
| `ALLOWED_EMAILS` | Accounts allowed to sign in | Empty |
| `GOOGLE_REDIRECT_URI`, `FRONTEND_URL` | OAuth callback and browser URL | Follow app ports |
| `OLLAMA_BASE_URL` | Address of the Ollama instance | `http://ollama:11434` |
| `ZAI_BASE_URL` | Z.ai API address | `https://api.z.ai/api/paas/v4/` |
| `LLM_CALL_DEADLINE_S` | Model call deadline in seconds | `600` |
| `WEB_RENDER_FALLBACK` | Gotenberg fallback for the web reader | `true` |
| `FRONTEND_PORT`, `BACKEND_PORT`, `QDRANT_PORT` | Loopback ports | `5173`, `8000`, `6333` |
| `CORS_ORIGIN` | Allowed frontend origins | Follows `FRONTEND_PORT` |

## Google sign-in

Local mode opens a single workspace without a sign-in screen. Google mode gives each
person a workspace. To enable it, create a project in the
[Google Cloud console](https://console.cloud.google.com) and configure Google Auth
Platform as follows.

1. Set the audience to **External**, enter the app name and support address, and
   request the `openid`, `email`, and `profile` scopes. While the app is in testing,
   add each account as a test user.
2. Create an OAuth client for a **Web application**. Set the JavaScript origin to
   `http://localhost:5173` and the redirect URI to
   `http://localhost:8000/api/v1/auth/google/callback`. Use your configured ports.
   The redirect URI must match `GOOGLE_REDIRECT_URI` exactly.
3. Configure the installation in `.env`.

   ```dotenv
   AUTH_MODE=google
   GOOGLE_CLIENT_ID=<client ID>
   GOOGLE_CLIENT_SECRET=<client secret>
   ALLOWED_EMAILS=camille@example.org,dominique@example.org
   # GOOGLE_REDIRECT_URI=http://localhost:8000/api/v1/auth/google/callback
   # FRONTEND_URL=http://localhost:5173
   ```

   Set the two URLs explicitly if you use a different host or HTTPS. The defaults
   already follow `BACKEND_PORT` and `FRONTEND_PORT`.

4. Run `docker compose up -d` and open **http://localhost:5173** with your configured
   port. The session cookie belongs to `localhost`. The agent WebSocket needs that
   cookie and the frontend's `Origin` header, including for clients outside the browser.

Tremplin compares comma-separated accounts in `ALLOWED_EMAILS` without regard to case
or surrounding spaces. The backend refuses to start with an empty list in Google
mode. Use a list of named accounts to share keys from `.env`. With `ALLOWED_EMAILS=*`,
any Google account can connect, so let each person enter their own keys in the app.
To revoke access, remove an address and restart the backend. The app checks the list
at sign-in and on each request.

Sign-in uses the authorization code flow with PKCE. The 30-day session cookie is
`HttpOnly`, `SameSite=Lax`, and `Secure` when the callback uses HTTPS. Workspace
rows, vectors, and files are scoped to their owner. Keys entered through the interface
belong to the account that entered them.

Browsers send cookies to the same host across ports. While signed in to Tremplin on
`localhost`, open only trusted applications on that host. Use HTTPS for public hosting.

### Keep an existing local workspace

The first Google account to sign in from a named allowlist can either take over the
existing local workspace or start with an empty one. Taking it over assigns the same
workspace to the Google account. Choosing an empty workspace leaves the original data
available in local mode. The offer closes as soon as the first Google account is
created, even if that account is later deleted. A wildcard allowlist disables the offer.

After a takeover, returning to `AUTH_MODE=local` reuses your data if the database has
just one account. With multiple accounts, local mode opens a new empty workspace. Use
Google mode to reach the workspace you took over.

## Export or delete your data

Open **Settings > My data**.

- **Export all my data** downloads `tremplin-export-YYYYMMDD.zip` with a
  `manifest.json` containing the timestamp and counts, one JSON file per table,
  and the files you imported. It excludes keys, recomputable vectors, and agent
  checkpoints.
- **Delete everything** removes your rows, vectors, files, and session checkpoints
  after you enter the confirmation word shown in the app. Local mode returns you to
  first-run setup. Google mode removes the account and returns you to sign-in. Keys in
  `.env` stay available. If vector storage is unavailable, you can retry deletion.

## What leaves your computer

| Data | Destination |
| --- | --- |
| Prompts, which may include your résumé or profile | Your chosen model provider |
| Search queries | Search engines queried through SearXNG or Brave |
| Database, vectors, uploaded files, and embeddings | Local services |

Testing an API key and listing models call the provider with that key. In Google mode,
Google handles sign-in and shares your name and email with Tremplin. Ollama downloads
`bge-m3` once from its registry. Tremplin removes names, addresses, and phone numbers
from outgoing search queries.

## Costs

Qdrant, Ollama embeddings, SearXNG, and Gotenberg run locally. The model provider bills
for its calls, and Brave is optional. The **Costs** screen groups estimates by day,
feature, agent, and model over 7, 30, or 90 days. The agent log shows each call's model,
token count, duration, and estimated cost. Estimates use the prices in
`backend/app/providers/llm/model_prices.json` at the time of the call. You can choose
models by tier or configure them per agent.

## MCP access for Claude Code and Codex

The local MCP server listens at `http://127.0.0.1:8000/mcp`. In **Settings > MCP access**,
enable the server and create a token with the scope, access mode, and expiration you
want. The [MCP guide](docs/mcp/AGENTS.md) covers setup, permissions, and limits. To
print the tool levels, run `uv run python -m scripts.mcp_levels` from `backend/`.

## Development

```bash
# Run from the repository root for hot reload.
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

Compose pins the versions of its seven services in `docker-compose.yml` (D30).
If a Windows build reports “additional privileges requested”, see
[AGENTS.md](AGENTS.md) for the direct Docker build commands.

### Backend

```bash
cd backend
uv sync
uv run pytest
uv run ruff check . && uv run ruff format --check .
uv run python -m mypy app
uv run lint-imports
uv run python -m scripts.export_openapi
```

To run without Docker, set a local data directory and apply the migrations first.

```bash
mkdir -p data && export DATA_DIR=./data
uv run alembic upgrade head
uv run uvicorn --factory app.main:create_app --reload
```

### Frontend

```bash
cd frontend
pnpm install
pnpm dev
pnpm test && pnpm lint && pnpm typecheck && pnpm build
pnpm gen:api && pnpm gen:api:check
```

### Quality checks and end-to-end tests

```bash
uv run --project backend python -m pre_commit install
uv run --project backend python -m pre_commit run --all-files
```

From `frontend/`, `pnpm e2e` runs the four local-mode Playwright journeys (Council,
résumé, applications, and daily use). The Google-mode journey uses
`playwright.auth.config.ts` and covers sign-in, local workspace takeover, setup,
isolation, export, and deletion. Tests use the real application with fake providers
and scripted models. The fake Google identity provider accepts any test address, so
the test server binds only to a loopback interface in Google mode.

## Upgrade an installation

```bash
git pull
docker compose up -d --build
```

Upgrades keep volumes and settings. The backend runs `alembic upgrade head` before
serving requests. Check `docker compose logs backend` for migration failures.
Back up your data with `docker compose cp backend:/data ./tremplin-backup`.
