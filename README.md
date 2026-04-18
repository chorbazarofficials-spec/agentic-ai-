# ChorBazar Agentic AI

A production-grade, agentic AI system for Shopify stores. This project provides a reasoning assistant that can search products, answer support queries, create orders, send emails, and escalate to admins—all via a secure, embeddable chat widget.

## Features
- 🧠 Multi-step ReAct agent loop (true reasoning, not just a chatbot)
- 🔎 Semantic product search (Pinecone vector DB)
- 🛒 Shopify Storefront & Admin API integration
- 📧 Email notifications (Gmail App Password)
- 🚨 Escalation logic for complex cases
- 💬 Embeddable chat widget (floating bubble)
- 🗄️ Session memory and intent tracking
- 🔐 Secure backend (no secrets exposed to frontend)

## Tech Stack
- TypeScript (strict)
- Next.js (API & UI)
- Pinecone (vector search)
- Shopify APIs
- OpenRouter (LLM)
- Gmail (nodemailer)

## Setup
1. **Clone the repo:**
   ```sh
   git clone <your-repo-url>
   cd ChorBazar Agentic AI
   ```
2. **Install dependencies:**
   ```sh
   npm install
   ```
3. **Configure environment:**
   - Copy `.env.example` to `.env` and fill in all required secrets (Shopify, Pinecone, Gmail, OpenRouter, etc).
4. **Run locally:**
   ```sh
   npm run dev
   ```
5. **Deploy:**
   - Deploy to Vercel, Netlify, or your preferred host.
   - Use the public URL for your embed script.

## Embedding the Widget
Paste this in your Shopify theme (before `</body>` or in the footer):
```html
<script src="https://www.chorbazar.pk/embed.js"></script>
```

## Security
- Never commit your `.env` file or secrets to a public repo.
- Keep your repository private.
- All sensitive operations are backend-only.

## Customization
- Update the chat bubble color, size, or position in `widget/widget.js`.
- Extend agent tools or logic in `/tools` and `/agent`.

## License
MIT
