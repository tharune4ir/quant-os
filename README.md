# 🌌 Quant OS
### *The Clinical-Grade Spatial Learning Environment for Quantitative Risk and Financial Engineering*

Quant OS is a premium, interactive personal dashboard that maps complex financial engineering, machine learning, and banking regulatory concepts into a beautiful, physics-based "Deep Void" workspace.

![Quant OS UI Showcase](public/ui-showcase.png)

---

## 💡 The Problem & The Solution

### The Problem
Quantitative finance concepts are highly complex and deeply interconnected. Trying to learn regulatory constraints (like Basel III guidelines) alongside mathematical risk equations (like Expected Loss models) using standard nested folders or flat documents leads to high cognitive load and fragmented learning. You lose sight of the relationships between the theories and their practical code implementations.

### The Solution
Quant OS resolves this by translating a raw, flat Markdown Zettelkasten (`brain/` directory) into a dynamic, 2D physics-based neural map and an interactive clinical grid. This spatial layout allows you to visually identify and trace connections between disparate financial concepts instantly, dramatically reducing cognitive fatigue.

---

## ✨ Key Features

* 🧠 **D3 Physics-Based Knowledge Graph**: Explore your notes as a living neural network. Nodes adjust dynamically using force-directed physics, highlighting interconnected concepts on hover.
* 🎛️ **Tabbed Spatial Dashboard**: Easily switch between the **Graph** view (interactive network), the **Grid** view (full catalog card index), and the **Portfolio** view (filtered for advanced recruiter review projects).
* 📑 **Obsidian-Style Properties Panel**: Every detail note includes a metadata panel displaying the concept's active cluster, date, tags, and incoming backlink references.
* 📊 **Live Mastery Progress Sync**: Tracks your reading progress across each note. The system computes a cumulative **OS Sync** percentage across the entire knowledge base to visually map your overall track mastery.
* 📐 **KaTeX Mathematical Rendering**: Native support for compiling complex LaTeX equations (Probability of Default, Modern Portfolio Theory, etc.) into gorgeous, horizontally-scrollable math notation.
* 🔒 **Vian AI Chatbot terminal**: A floating, password-protected RAG assistant locked behind code `del26`. Restricts responses strictly to the ingested portfolio vault, ensuring zero hallucination.

---

## 🎨 The "Deep Void" Aesthetic

Quant OS is built with a clinical visual philosophy to maximize cognitive focus and eliminate distraction:
- **True Void Black** background (`#050505` / `#02040c`) with a subtle cyber-grid pattern.
- **Glassmorphic panels** featuring Gaussian blurs and glowing borders.
- **Color-coded cluster badges** representing:
  - ⚪ **Cluster 01 — Overview** (Brilliant White): Master index pages.
  - 🟠 **Cluster 02 — Foundations** (Warm Orange): Math, stats, and regulations.
  - 🔵 **Cluster 03 — Portfolio Projects** (Electric Cyan): Deep quant projects.

---

## 🛠️ Technical Details & Getting Started

For a comprehensive, production-grade technical blueprint of the architecture, database schema, data flow pipelines, and design token details, please refer to the main **[Architectural Blueprint & Source of Truth](./QUANT_OS_SOURCE_OF_TRUTH_2026-06-19.md)**.

### Quick Start (Local Run)

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Configure Environment**:
   Create a `.env.local` file in the root directory and add your Gemini API key:
   ```env
   GOOGLE_GENERATIVE_AI_API_KEY=your_gemini_api_key_here
   ```

3. **Start the Development Server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your web browser.

4. **Verify Metadata & Links (Optional)**:
   ```bash
   node fix_dates.js   # Normalizes metadata dates and progress values
   node fix_links.js   # Standardizes internal wikilink mappings
   ```

---
*Developed by tharungajula — 2026*