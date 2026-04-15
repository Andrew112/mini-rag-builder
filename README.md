# Mini RAG Builder

An interactive, single-file RAG (Retrieval-Augmented Generation) pipeline demo built for the Ubiquity Systems Digital AI Bootcamp — Module 02.

Students paste any document, ask a question, and watch every stage of the RAG pipeline execute live: chunking, retrieval scoring, context window construction, and LLM-generated answers.

## What it covers

- Document ingestion and sentence-level chunking
- Configurable chunk size and its effect on retrieval quality
- Keyword-based similarity scoring (simplified cosine similarity stand-in)
- Top-K chunk retrieval and context window assembly
- Grounded LLM generation via the Anthropic API

## How to run locally

No build step required. Just open `index.html` in a browser.

```bash
open index.html
# or
python3 -m http.server 3000
# then visit http://localhost:3000
```

Enter your Anthropic API key in the field at the top. The key is never stored — it only exists in your browser session.

## Deploy to GitHub Pages

1. Push this repo to GitHub (see instructions below)
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch → main → / (root)**
4. Your app will be live at `https://<your-username>.github.io/<repo-name>`

## Project structure

```
mini-rag-builder/
└── index.html      # entire app — no dependencies, no build step
└── README.md
```

## Tech

- Vanilla HTML/CSS/JS — zero dependencies
- Anthropic Messages API (`claude-sonnet-4-20250514`)
- Dark mode supported via `prefers-color-scheme`
