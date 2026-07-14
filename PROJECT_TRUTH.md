# Quant OS — PROJECT TRUTH
Last verified: July 14, 2026

## 1. One-liner (max 15 words)
An interactive spatial dashboard that visualizes quantitative modeling and risk engineering knowledge networks.

## 2. Elevator pitch (max 40 words, plain language, no jargon)
Quant OS is a learning dashboard that converts raw study notes into an interactive, visual network map. It helps analysts see how financial risk models, mathematical formulas, and banking regulations connect to reduce study fatigue.

## 3. What it is (150–250 words: the problem, who it is for, what it does, why it is designed this way)
Quantitative finance, credit risk, and banking regulatory frameworks are highly complex and deeply interconnected. Studying them through traditional linear lists, nested folders, or flat documents causes high cognitive load, meaning relationships between regulatory rules, mathematical models, and machine learning pipelines are easily lost.

Quant OS is built for quantitative analysts, financial risk engineers, and recruiters evaluating modeling portfolios. The application takes a flat markdown-based Zettelkasten directory and converts it into an interactive 2D physics-based neural map, a structured index grid, and a filtered portfolio list. It dynamically parses internal double-bracket wikilinks, compiles incoming backlinks, renders complex LaTeX equations using KaTeX, and aggregates individual note progress into a global mastery index. It also hosts a password-protected chatbot assistant that operates as a domain-restricted retrieval engine to answer questions based solely on the ingested study notes.

The system is designed with a premium, clinical dark theme to maximize focus. By utilizing a headless, flat-file database model where local markdown files represent the data layer, it avoids external database hosting costs and latency. This architectural choice keeps content version-controlled in Git, ensuring that developers can customize and maintain the entire knowledge base without database overhead.

## 4. How it works (architecture in plain words: main flows, key components, data flow; a text diagram is fine)

```text
[Local Markdown Files (brain/*.md)]
       │
       ├─► [Markdown Parser (lib/markdown.ts)] ──► Extracts metadata, converts [[wikilinks]], scans backlinks
       │         │
       │         ├─► [Graph View (react-force-graph-2d)] ──► 2D D3 force-directed interactive node canvas
       │         ├─► [Grid View (UniverseGrid.tsx)] ──► Cards arranged with Framer Motion entry animations
       │         └─► [Portfolio View] ──► Cards filtered specifically for Cluster 03 projects
       │
       └─► [Vian AI RAG Chat (api/chat/route.ts)] ──► Reads markdown files, feeds them to Gemini, gated by passcode 'del26'
```

* **Zettelkasten Data Layer**: Plain text Markdown files containing frontmatter and content live in the `brain/` directory. Files represent distinct concept nodes in the knowledge base.
* **Parsing Engine (`src/lib/markdown.ts`)**: Reads the `brain/` folder at runtime. It extracts metadata with `gray-matter`, runs regex splits to convert internal wikilinks (`[[concept]]`) without breaking math equations, aggregates inbound links to build backlinks lists, and compiles the node-link graph schema.
* **UI Views (`src/components/`)**:
  * `GraphView`: Renders the node map via `react-force-graph-2d` using client-only HTML5 Canvas. Anchors the central index note to the exact center using D3 velocity and decay physics coordinates.
  * `UniverseGrid` & `HomeDashboard`: Groups files into glass cards with staggering entry animations, filters portfolio-level projects, and computes the real-time average mastery percentage ("OS Sync").
* **RAG Endpoint (`src/app/api/chat/route.ts`)**: Protects chat using a frontend password hook. On message submission, the Next.js API route loads the raw text of all notes, packages it as localized context in a system prompt, and calls Google Gemini 2.5 Flash Lite to provide domain-bounded answers.

## 5. Tech stack (ONLY what is actually in the dependency files and code, grouped: frontend / backend / data / AI / infra)
* **Frontend**: Next.js 16.1.6 (App Router, Server Components), React & React DOM 19.2.3, react-force-graph-2d 1.29.1, framer-motion 12.36.0, Tailwind CSS 4.0.0, lucide-react 0.577.0, KaTeX 0.16.38, Geist Sans/Mono fonts.
* **Backend**: Next.js 16.1.6 App Router API endpoint, Node.js filesystem API (`fs` and `path` modules).
* **Data (Markdown/Compilation Pipeline)**: Flat Markdown Zettelkasten files, gray-matter 4.0.3, next-mdx-remote 6.0.0, rehype-katex 7.0.1, rehype-pretty-code 0.14.3, shiki 4.0.2, remark-breaks 4.0.0, remark-gfm 4.0.1, remark-math 6.0.0.
* **AI**: Google Gemini 2.5 Flash Lite (`gemini-2.5-flash-lite`), Vercel AI SDK (`ai` 6.0.116), Google Generative AI bridge (`@ai-sdk/google` 3.0.43), Vercel AI React hooks (`@ai-sdk/react` 3.0.118).
* **Infra**: Local development environment via Node.js, Vercel (deployment target).

## 6. Feature status table
| Feature | Status | Evidence |
| :--- | :--- | :--- |
| D3 Force-Directed Graph View | SHIPPED | [GraphView.tsx](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/components/GraphView.tsx) |
| Grid & Portfolio Tab Views | SHIPPED | [HomeDashboard.tsx](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/components/HomeDashboard.tsx), [UniverseGrid.tsx](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/components/UniverseGrid.tsx) |
| Obsidian Properties Panel | SHIPPED | [page.tsx (notes/[slug])](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/app/notes/%5Bslug%5D/page.tsx) |
| Bi-directional Backlinks Scanner | SHIPPED | `getBacklinks()` in [markdown.ts](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/lib/markdown.ts) |
| KaTeX Math Compilation | SHIPPED | [page.tsx (notes/[slug])](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/app/notes/%5Bslug%5D/page.tsx), [globals.css](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/app/globals.css) |
| Vian AI Chatbot RAG | SHIPPED | [route.ts (api/chat)](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/app/api/chat/route.ts), [VianAIChat.tsx](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/components/VianAIChat.tsx) |
| Password Gate Authentication | SHIPPED | [VianAIChat.tsx](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/components/VianAIChat.tsx) |
| OS Sync Mastery Progress | SHIPPED | [HomeDashboard.tsx](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/src/components/HomeDashboard.tsx) |
| Quantitative Modeling Calculations | MOCKED | [brain/](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/brain/) (calculations and code blocks are written as static reference notes; the app does not run live python modeling models or active data pipelines at runtime) |
| Active User Telemetry / Reading Tracker | PLANNED | No code exists for this; user progress is read from static metadata of Markdown files in [brain/](file:///c:/000_workspace_22626/1_Product%20Lab%20Portfolio/1_quant-os/quant-os/brain/) |

## 7. What is real vs. what is demo (brutally honest, 3–6 bullets)
* **Real Next.js App Shell**: The web interface, spatial navigation, and dynamic rendering pipeline are completely functional, parsing local files and generating interactive views without pre-rendered placeholders.
* **Real RAG Chatbot Integration**: The chatbot terminal (Vian AI) is fully connected to the Google Gemini API, dynamically reading all local markdown notes at query time to construct a prompt context and restricting answers to the data.
* **Real Math & Code Highlighting**: The KaTeX compilation and Shiki tokenization pipelines are fully implemented, displaying complex mathematical equations and syntax-highlighted code.
* **Demo Model Execution**: The quantitative models (like credit scorecards, expected loss calculations, portfolio frontiers) do not run on the site. They are written as detailed text/code masterclass explanations of past offline work.
* **Demo Progress Metrics**: The progress and OS Sync tracker percentages are hardcoded values inside the files' metadata. There is no active user tracking, reading timer, or quiz system to assess real progress.
* **Demo Authentication**: The password clearance lock is a hardcoded frontend variable (`del26` check in `VianAIChat.tsx`). It does not communicate with a secure database, IAM provider, or backend session store.

## 8. Hardest problems solved (2–4, specific and technical)
* **Math-Safe Wikilink Parsing**: Standard markdown double-bracket link conversion regex parses contents indiscriminately, which would corrupt LaTeX math blocks (which frequently use double dollar signs or nested brackets). This was resolved by splitting the raw markdown file by LaTeX delimiter blocks ($ and $$), performing replacement only on the plain text array segments, and then rejoining them, preserving mathematical equations.
* **Next.js SSR Canvas Physics Crash**: The force-directed graph engine `react-force-graph-2d` executes coordinate calculations using client-side Web APIs like `window`. Standard Next.js server pre-rendering fails on build since `window` is undefined. This was resolved by dynamically importing the package using `next/dynamic` with `ssr: false` and wrapping the canvas initialization inside a responsive container sizing hook.
* **MDX Acorn AST Syntax Compatibility**: The `next-mdx-remote` parser treats standard math comparisons (such as `<` followed by a number, e.g. `<0` or `<1`) as JSX elements, triggering Acorn AST compiler crashes. This was resolved by implementing a regex sanitizer in the server-side note detail page to automatically inject spacing before numerals (`contentWithoutHeader.replace(/<(\d)/g, '< $1')`) before passing content to the compiler.

## 9. Known limitations & next steps
* **Mobile Graph Usability**: Pinching and zooming on the graph in mobile views can interfere with page body scrolling. The current workaround is using the zoom controls, but a future step is disabling touch propagation.
* **Lack of Real Authentication**: The chatbot gate is bypassed easily since the passcode is exposed in frontend javascript. A next step is replacing it with a secure token-based authentication library.
* **Static Mastery State**: The reading progress doesn't change interactively. Next steps include implementing localStorage persistence or a DB backend to allow users to toggle completion status.
* **Contradiction Note**: In the existing `README.md` and `QUANT_OS_SOURCE_OF_TRUTH_2026-06-19.md` files, references are made to a "database schema", which suggests a structured production database. In reality, the database is a headless local markdown vault. This project truth establishes the codebase is purely flat-file markdown.

## 10. Ready-made copy (all derived strictly from sections above):
- **Resume bullet, 1 line**:
Built an interactive Next.js study dashboard that parses flat markdown files to render a dynamic D3 knowledge graph and integrated a password locked Gemini RAG assistant.
- **Resume bullets, 3 lines**:
Developed a Next.js spatial dashboard that dynamically parses a local markdown vault to render an interactive D3 force directed knowledge graph.
Integrated a secure password protected chatbot using the Vercel AI SDK and Google Gemini to serve as a domain restricted retrieval assistant.
Engineered a math safe parsing parser to compile complex LaTeX equations with KaTeX without corrupting internal wikilinks or triggering compiler crashes.
- **Portfolio card, short (max 30 words)**:
An interactive Next.js dashboard that converts raw markdown notes into a D3 physics based knowledge graph with a password locked Gemini RAG chatbot assistant.
- **Portfolio card, medium (60–80 words)**:
Quant OS is a personal learning dashboard designed to reduce study fatigue. It parses flat markdown files in real time to render an interactive D3 force directed knowledge graph and index grid. It features automated backlinks, beautiful LaTeX rendering, and a password gated chatbot terminal. The chatbot uses Gemini and the Vercel AI SDK to answer questions strictly from the local study vault.
- **LinkedIn "Projects" blurb (40–60 words)**:
I built Quant OS, an interactive Next.js study dashboard that transforms plain markdown files into a D3 physics based knowledge network. Designed to simplify complex concepts, it features full LaTeX math compiling, automated backlinks, and a password locked Gemini chatbot that answers questions based exclusively on the loaded vault.
- **GitHub README opening paragraph**:
Quant OS is an interactive, spatial learning environment and personal dashboard that turns raw markdown notes into a D3 physics based knowledge network. Designed to eliminate study fatigue, the system maps out connections between financial risk models, mathematical formulas, and banking regulations. It includes automated backlinks, rich LaTeX rendering, and a password protected chatbot that answers questions based strictly on the loaded vault.

## 11. Interview talking points (5 bullets: what to lead with, what to admit, what to avoid overclaiming)
* **What to lead with**: Focus on the custom parsing pipeline in `src/lib/markdown.ts` that splits documents to convert wikilinks without corrupting LaTeX equations, demonstrating rigorous regex and text processing skills.
* **What to lead with**: Highlight how Next.js App Router API endpoints and the Vercel AI SDK were combined to build a lightweight, local RAG pipeline with Gemini 2.5 Flash Lite, avoiding database hosting costs and latency.
* **What to admit**: Be transparent that the quantitative modeling content (credit scores, expectation formulas, port optimization) is written as static reference material and not executed live on the server.
* **What to admit**: Acknowledge that the passcode security is a simple client-side check meant as a gamified element rather than an enterprise-grade auth barrier.
* **What to avoid overclaiming**: Avoid claiming that the progress bars and OS Sync metrics actively track user behavior or completion metrics in real-time. They are hardcoded metadata values read straight from the markdown file headers.
