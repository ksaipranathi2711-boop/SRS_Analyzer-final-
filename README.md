# AI-Powered Software Requirement Analyzer using RAG (website prototype)
Files: index.html, style.css, script.js. Needs internet for PDF.js and fonts.

## Deploy
Drag this zip onto https://app.netlify.com/drop, then sign up to claim the site.

## Run locally
    py -m http.server 8000
Open http://localhost:8000

## Notes
- Accounts and documents are stored only in each visitor's browser (demo login, not secure).
- Outside Claude, summaries are basic extractive summaries (no AI model).
- RAG, embeddings, FAISS, Flask and MySQL are not part of this prototype yet.
