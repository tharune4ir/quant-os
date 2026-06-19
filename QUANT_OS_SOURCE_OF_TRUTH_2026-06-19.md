# QUANT OS — ARCHITECTURAL BLUEPRINT & SOURCE OF TRUTH
**Document Version**: 1.0.0  
**Effective Date**: June 19, 2026  
**Status**: Institutional Grade  

---

## 1. PROJECT EXECUTIVE SUMMARY & PHILOSOPHY

### 1.1 Core Purpose & Pivot
**Quant OS** is a high-performance spatial learning environment and quantitative knowledge graph designed to help professionals master Credit Risk, Financial Engineering, and Data Science. Traditional linear lists or folder structures fail to convey the complex, cross-disciplinary connections between banking regulations (e.g., Basel III), math formulas (e.g., Expected Loss), and machine learning pipelines. 

Quant OS solves this by converting flat, plain-text Markdown Zettelkasten files (`brain/*.md`) into a real-time, 2D physics-based interactive neural map and an organized dashboard grid.

```mermaid
graph LR
    Sub1[Basel III Regulatory Rules] <--> Sub2[Expected Loss Modeling]
    Sub2 <--> Sub3[Probability of Default PD]
    Sub3 <--> Sub4[Machine Learning Classifiers]
    
    style Sub1 fill:#f97316,stroke:#fff,stroke-width:1px,color:#fff
    style Sub2 fill:#22d3ee,stroke:#fff,stroke-width:1px,color:#050505
    style Sub3 fill:#22d3ee,stroke:#fff,stroke-width:1px,color:#050505
    style Sub4 fill:#f97316,stroke:#fff,stroke-width:1px,color:#fff
```

### 1.2 Design Philosophy: "Deep Void" Clinical Aesthetic
To eliminate cognitive fatigue and promote analytical concentration, Quant OS enforces a strict "Deep Void" layout, using dark elements with neon accents, custom grid systems, and subtle transitions:
- **True Void Black** (`#050505`): Wraps the entire canvas viewport.
- **Slightly Blue Void** (`#02040c`): Provides the body backdrop.
- **Glass Hull Panels** (`rgba(2, 4, 12, 0.7)` with `backdrop-filter: blur(12px)`): Standard card overlay design.
- **Electric Accent Cyan** (`#22d3ee`): Highlights status indicators and focus nodes.
- **Subtle Cyan Glint Border** (`rgba(34, 211, 238, 0.08)`): Delimits glass hulls.

#### Background Cyber Grid Formula
The ambient background is computed via a stacked gradient system that overlays a micro grid (16px) and a macro grid (64px) with a radial top lighting glow:
```css
body {
  background-color: #02040c;
  background-image: 
    linear-gradient(rgba(34, 211, 238, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(34, 211, 238, 0.03) 1px, transparent 1px),
    linear-gradient(rgba(34, 211, 238, 0.01) 1px, transparent 1px),
    linear-gradient(90deg, rgba(34, 211, 238, 0.01) 1px, transparent 1px),
    radial-gradient(circle at 50% 0%, rgba(30, 58, 138, 0.5) 0%, #02040c 75%);
  background-size: 64px 64px, 64px 64px, 16px 16px, 16px 16px, 100% 100%;
}
```

### 1.3 Cognitive Cluster Spectrum
Colors represent different layers of quantitative and analytical mastery:
1. **Cluster 01 — Overview** (White badge: `#ffffff`): Maps system coordinates, master maps of content (MOC), and landing directories.
2. **Cluster 02 — Foundations** (Warm Orange badge: `#f97316`): Focuses on mathematical theories, core statistical rules, and regulations.
3. **Cluster 03 — Portfolio Projects** (Electric Cyan badge: `#22d3ee`): Highlights advanced, practical quantitative projects.

---

## 2. PRODUCTION DEPENDENCIES

The exact software and visualization libraries utilized by Quant OS are lock-specified as follows:

| Package Group | Dependency Name | Lock Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Core Framework** | `next` | `16.1.6` | React Server Components, App Router |
| | `react` | `19.2.3` | UI Core Library |
| | `react-dom` | `19.2.3` | DOM Rendering Engine |
| | `typescript` | `^5.9.3` | Static Type Checker |
| **Styling** | `tailwindcss` | `^4` | Utility styling compiler |
| | `@tailwindcss/postcss`| `^4` | PostCSS processing for CSS imports |
| | `@tailwindcss/typography`| `^0.5.19` | Markdown article prose styling |
| | `clsx` | `^2.1.1` | Conditional class joining |
| | `tailwind-merge` | `^3.5.0` | Conflict-free class overriding |
| | `framer-motion` | `^12.36.0` | Fluid canvas/grid animations |
| **Graph engine** | `react-force-graph-2d`| `^1.29.1` | HTML5 D3 Canvas physics graph |
| **Markdown Pipeline**| `gray-matter` | `^4.0.3` | Frontmatter metadata extraction |
| | `next-mdx-remote` | `^6.0.0` | Dynamic MDX compiler and rendering |
| | `katex` | `^0.16.38` | Math equations typography layouts |
| | `rehype-katex` | `^7.0.1` | AST compilation for KaTeX math |
| | `rehype-pretty-code` | `^0.14.3` | Syntax highlighter parser |
| | `remark-math` | `^6.0.0` | Remark parsing of math syntax |
| | `remark-gfm` | `^4.0.1` | GitHub Flavored Markdown support |
| | `remark-breaks` | `^4.0.0` | Line break parser |
| | `shiki` | `^4.0.2` | Code block tokenizer |
| **AI Integration** | `ai` | `^6.0.116` | Vercel AI SDK |
| | `@ai-sdk/google` | `^3.0.43` | Google Gemini API Bridge |
| | `@ai-sdk/react` | `^3.0.118` | React chat triggers and state hooks |

---

## 3. DATABASE SCHEMAS & DATA PIPELINE

Quant OS utilizes a **headless, zero-latency filesystem database model** using standard markdown documents. This eliminates database hosting costs and keeps documentation close to code in Git.

### 3.1 Zettelkasten Document Frontmatter Schema
Each Markdown note in the `brain/` directory starts with a YAML frontmatter block that defines its metadata:
```typescript
export interface NoteFrontmatter {
  title: string;          // Main visible title of the node
  date: string;           // ISO format: YYYY-MM-DD
  cluster: string;        // Grouping: '01 — Overview', '02 — Foundations', or '03 — Portfolio Projects'
  progress?: number;      // 0 to 100 reading/mastery completeness percentage
  tags?: string[];        // Array of tag names
  links?: string[];       // Explicit outbound links (deprecated in favor of Wikilinks)
  graph_exclude?: boolean;// If true, excludes this node from the force graph visualization
}
```

### 3.2 Data Ingestion & Build Pipeline
The Markdown file parser in `src/lib/markdown.ts` converts the raw filesystem contents into application states:

```mermaid
graph TD
    A[brain/*.md Files] -->|fs.readdirSync| B[Filter .md files]
    B -->|gray-matter| C[Extract frontmatter + rawContent]
    C -->|convertWikilinks| D[Convert [[concept]] to markdown links]
    D -->|getBacklinks| E[Scan all other notes for incoming mentions]
    E -->|getGraphData| F[Generate D3 nodes & links structure]
```

---

## 4. SYSTEM ENGINES & ALGORITHMS

### 4.1 Physics-Based D3 force graph Simulation
Implemented in `src/components/GraphView.tsx`, the force simulation configures central node anchoring and layout stability settings:
- **Central Node Anchoring**: The MOC node (`Analytics-Quant-Track-Overview`) is locked at coordinate $(0, 0)$ via physics hooks to anchor the visual graph:
  $$\text{If } n.id = \text{"Analytics-Quant-Track-Overview"} \implies n.fx = 0, n.fy = 0$$
- **Simulation Cooldown**: Avoids UI lag and frame drops by using precise physics values:
  - `cooldownTicks = 120` (Calculates exactly 120 simulation frames)
  - `d3AlphaDecay = 0.02` (Gradual decay rate for movement stabilization)
  - `d3VelocityDecay = 0.3` (Simulation friction coefficient to stop nodes from sliding forever)

### 4.2 Math-Safe Wikilink Parsing Algorithm
To prevent LaTeX symbols ($ or $$) from being incorrectly parsed as wikilink delimiters (`[[concept]]`), the converter in `src/lib/markdown.ts` splits content using a regex pattern, processes only non-math blocks, and then joins them back together:
```typescript
function convertWikilinks(markdown: string): string {
  const mathBlockPattern = /(\$\$[\s\S]*?\$\$|\$[^$]*?\$)/g;
  const parts = markdown.split(mathBlockPattern);

  for (let i = 0; i < parts.length; i++) {
    // Process only plain-text parts (even indices)
    if (i % 2 === 0) {
      parts[i] = parts[i].replace(
        /\[\[([^\]|]+?)(?:\|([^\]]+?))?\]\]/g,
        (_match, target: string, display?: string) => {
          const cleanTarget = target.trim().replace(/\.md$/i, '');
          const slug = cleanTarget.replace(/\s+/g, '-');
          const label = (display ?? cleanTarget).trim();
          return `[${label}](/notes/${slug})`;
        }
      );
    }
  }
  return parts.join('');
}
```

### 4.3 Cumulative Mastery Progress sync
The home dashboard computes a total metric of overall system progress by reducing all note progress numbers in real-time:
$$\text{OS Sync} = \frac{\sum_{i=1}^N \text{progress}_i}{N}$$
This progress bar is displayed with a glowing visual effect in the dashboard layout.

### 4.4 Secure RAG Assistant Endpoint
The RAG pipeline in `src/app/api/chat/route.ts` reads all files in `brain/` at runtime and packages them into a strict system prompt for Google Gemini:
1. **Clearance Check**: The UI (`VianAIChat.tsx`) locks inputs behind a password field. Typing `del26` unlocks client access.
2. **Context Compilation**: Reads all documents and maps them to a template:
   ```text
   --- Document: Probability-of-Default.md ---
   [File content here]
   ```
3. **Prompt Boundaries**: Enforces strict instructions for the LLM:
   > "You must answer the user's questions strictly and exclusively using the information provided in the knowledge base below. If the user asks a question that is not covered in the knowledge base, you must politely reply: 'I am highly restricted to the Analytics & Quant Track knowledge base. I cannot answer outside queries.'"

---

## 5. FRONTEND NAVIGATION & PAGES

```text
quant-os/src/
├── app/
│   ├── layout.tsx         # Global wrapper: Sidebar, Mobile Header, and chatbot integration
│   ├── page.tsx           # Primary dashboard viewport
│   ├── globals.css        # CSS variable tokens and math scrolling overrides
│   └── notes/[slug]/
│       └── page.tsx       # Detail markdown parser & properties view
```

### 5.1 layout.tsx
- Loads Google Fonts (`Geist Sans` and `Geist Mono`).
- Wraps the entire layout inside an OS Shell structure.
- Integrates the desktop/mobile sidebar along with the floating Vian AI widget.

### 5.2 page.tsx
- Ingests all notes and graph structures server-side.
- Renders glowing background elements (ambient orbs) positioned in a fixed layer behind all other content (`z-index: 0`).
- Hydrates the client-side `HomeDashboard` inside a `Suspense` container.

### 5.3 notes/\[slug\]/page.tsx
- **Obsidian Properties Panel**: Renders metadata keys (Cluster, Date, Tags, Links count) along with an animated reading progress bar.
- **Redundant Title Removal**: Strips the first H1 header element (`# Heading`) in the markdown file using regex to prevent duplicate titles.
- **Math Compilation Safety**: Escapes raw HTML entities and compiler-unsupported symbols like `<` followed by a number to avoid AST compile errors:
  ```typescript
  const safeContent = contentWithoutHeader.replace(/<(\d)/g, '< $1');
  ```
- **Linked Mentions Grid**: Uses `getBacklinks()` to query references to this file from other notes and displays them as clean, responsive navigation links.

### 5.4 Sidebar.tsx
- Renders the avatar profile badge ("Analytics & Quant Track").
- **Live Search**: Filters titles using a case-insensitive search.
- **Collapsible Drawer**: Uses a CSS transition wrapper to slide between desktop (18rem width collapse) and mobile draw layouts.

### 5.5 GraphView.tsx
- Dynamically loads `react-force-graph-2d` client-side only (`ssr: false`) to prevent pre-rendering crashes.
- Uses the HTML5 Canvas 2D context to draw glowing node circles, custom labels, and highlights on hover.
- Offers manual zoom, zoom-out, and reset controls on the bottom-right.

### 5.6 UniverseGrid.tsx
- Arranges notes into clean, structured card lists.
- Implements Framer Motion layout transitions for entry animations.
- Cards animate their border colors and translate slightly upwards on mouse hover.

### 5.7 VianAIChat.tsx
- Positioned in a high overlay layer (`z-[100]`).
- Includes a toggle trigger, password authentication, and custom bubble styling for user/assistant messages.

---

## 6. DEVELOPER OPERATIONS RUNBOOK

### 6.1 Local Setup

1. **Install Node.js**: Ensure Node.js version 20.x or higher is installed.
2. **Install Dependencies**:
   ```bash
   npm install
   ```
3. **Environment Setup**: Create a `.env.local` file in the project root:
   ```env
   GOOGLE_GENERATIVE_AI_API_KEY=your_gemini_api_key_here
   ```

### 6.2 Development Commands

- **Start Local Server**:
  ```bash
  npm run dev
  ```
  Opens the site on [http://localhost:3000](http://localhost:3000).

- **Synchronize Metadata & Links**:
  ```bash
  # Normalizes dates and sets default progress metrics
  node fix_dates.js
  
  # Updates wikilinks formatting and target names
  node fix_links.js
  ```

- **Production Build**:
  ```bash
  npm run build
  ```

- **Run Production Bundle Locally**:
  ```bash
  npm run start
  ```

### 6.3 Build & Deployment checklist

1. **Vercel Deployment**: Link the GitHub repository to Vercel. Next.js App Router configurations will be auto-detected.
2. **Environment Variable**: Ensure `GOOGLE_GENERATIVE_AI_API_KEY` is added in Vercel's settings.
3. **Verification**: After build:
   - Verify that the D3 physics graph initializes correctly.
   - Confirm that KaTeX equations render properly in note details.
   - Enter `del26` in the AI terminal to confirm the RAG chatbot is functional.
