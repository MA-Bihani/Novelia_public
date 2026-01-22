# Novelia: Local-First AI Creative Writing Environment

![Status](https://img.shields.io/badge/Status-MVP_Complete-success)
![Stack](https://img.shields.io/badge/Stack-Electron_React_TypeScript-blue)
![AI](https://img.shields.io/badge/AI-Ollama_Local_RAG-orange)
![License](https://img.shields.io/badge/License-MIT-green)

**Novelia** is a privacy-focused, AI-enhanced desktop application designed for long-form creative writing. Unlike cloud-based tools, Novelia runs entirely offline, leveraging local LLMs (Large Language Models) to provide context-aware suggestions, style mimicry, and narrative continuation without your data ever leaving your device.

Inspired by tools like *Scrivener* and *Final Draft*, but built for the AI era.

---

## 🚀 Key Features

*   **🚫 100% Offline & Private:** Runs on your local hardware using Ollama. No subscription fees, no data snooping.
*   **🧠 Local RAG (Retrieval Augmented Generation):** Upload PDF/Docx files to the "Inspiration" bank. The AI reads your lore, character sheets, and notes to provide context-accurate suggestions.
*   **✍️ Dual AI Modes:**
    *   **Continue:** Generates the next paragraph based on your current chapter flow.
    *   **Rewrite:** Highlights text to improve grammar, description, or tone.
*   **🎨 Dynamic Style Engine:** Instruct the AI to write in specific styles (e.g., "Dark Fantasy", "Hemingway", "Noir") via a simple UI dropdown.
*   **📚 Project Management:** Robust file-system management for multiple Books and Chapters (saved as standard `.txt` files in your Documents folder).

---

## 🛠️ Technical Case Study

### 1. Core Architecture
The application utilizes a **Hybrid Desktop Architecture** where the UI and the AI Orchestration layer are decoupled but run within the same local runtime.

*   **Frontend (Renderer):** Built with **React** and **TypeScript**, utilizing **TipTap** (headless ProseMirror) for the rich-text editing engine.
*   **Backend (Main):** Node.js via **Electron**. Handles file system I/O and acts as the bridge to AI services.
*   **AI Bridge:** A custom IPC (Inter-Process Communication) layer connects the frontend to the local **Ollama** API.

### 2. The Engineering Challenge: Local RAG Pipeline
The most complex logic implemented was the **Memory System**. Standard local models have limited context windows and cannot "read" an entire reference library. I engineered a local ingestion pipeline using **LangChain** and **LanceDB**.

**The Algorithm:**
1.  **Ingestion:** Extracts text from uploaded files (`.pdf`, `.docx`) using `pdf-parse`/`mammoth`.
2.  **Chunking:** Splits text via `RecursiveCharacterTextSplitter` (1000 chars, 200 overlap) to preserve semantic boundaries.
3.  **Embedding:** Converts chunks into 768-dimensional vectors using `nomic-embed-text`.
4.  **Retrieval:** Performs an in-process cosine-similarity search to inject relevant lore into the system prompt *before* generation.

```typescript
// Core RAG Logic (Snippet)
async search(query: string) {
  const db = await lancedb.connect(dbPath)
  const tbl = await db.openTable('documents')
  
  // 1. Convert user prompt to vector
  const queryVector = await embeddings.embedQuery(query)

  // 2. Perform semantic search
  const results = await tbl.vectorSearch(queryVector)
    .limit(5)
    .toArray()
  
  // 3. Return augmented context to the LLM
  return results.map(r => `[Source: ${r.source}]\n${r.text}`).join('\n\n')
}
```

### 3. Tech Stack
*   **Runtime:** Electron (Electron-Vite)
*   **Languages:** TypeScript, React, Node.js
*   **AI Engine:** Ollama (Mistral v0.3 / Llama 3.1)
*   **Vector Database:** LanceDB (Embedded, Serverless)
*   **Orchestration:** LangChain.js
*   **Styling:** TailwindCSS
*   **Icons:** Lucide React

### 4. Final Output & Performance
The resulting application acts as a "Privacy-First Scrivener."
*   **Zero Latency:** By removing cloud API calls, text generation occurs on-device. On an Apple Silicon M2, inference speeds average **40-50 tokens/second**.
*   **Contextual Awareness:** The application successfully demonstrates the ability to read proprietary text files (e.g., world-building lore) and answer questions about them correctly, proving the offline RAG pipeline works.
*   **Data Portability:** Projects are saved as open-format text files in the user's Documents folder, ensuring no vendor lock-in.

---

## 💻 Getting Started

### Prerequisites
1.  **Node.js** (v18+)
2.  **Ollama** ([Download here](https://ollama.com))

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/YOUR_USERNAME/novelia.git
    cd novelia
    ```

2.  **Install Dependencies**
    *Note: We use legacy-peer-deps to resolve LangChain/React version conflicts.*
    ```bash
    npm install --legacy-peer-deps
    ```

3.  **Download AI Models**
    Run these commands in your terminal to fetch the brains:
    ```bash
    ollama pull mistral
    ollama pull nomic-embed-text
    ```
    *(Optional: For better instruction following on high-end machines, pull `llama3.1`)*

4.  **Run the App**
    ```bash
    npm run dev
    ```

---

## 📖 Usage Guide

1.  **Create a Book:** Click `+ New Book` in the sidebar. This creates a dedicated folder in your `Documents/Novelia Projects` directory.
2.  **Write:** Use the central rich-text editor. Content auto-saves when switching chapters.
3.  **Get AI Help:**
    *   **Rewrite Mode:** Select text and click the `Rewrite` button to polish prose, fix grammar, or change the tone.
    *   **Continue Mode:** Place cursor at the end and click `Continue` to generate the next paragraph based on the flow of the story.
    *   **Style Selector:** Use the dropdown to enforce a specific voice (e.g., "Dark Fantasy", "Hemingway", "Noir").
4.  **Add Lore (RAG):** Click the `+` button next to **"Inspiration"** to upload PDFs or Text files about your world. The AI will now know facts contained in those files and use them during generation.

---

## 🔮 Future Roadmap
- [ ] Export to PDF/ePub format.
- [ ] Character Bible UI (Dedicated tab for character traits).
- [ ] Speech-to-Text integration for dictation.
- [ ] Mac/Windows One-Click Installers (.dmg / .exe).

---

**Author:** [Amine Bihani]
**License:** MIT