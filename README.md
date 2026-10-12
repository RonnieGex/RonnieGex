<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/katalis-flame-64.png">
  <img src="assets/katalis-flame-ink-64.png" width="36" height="36" alt="Katalis">
</picture>

## Francisco García Cervantes

Applied AI and solutions engineer in Mexico City. I build and run the systems behind a company's commercial operation (CRM, publishing, messaging, email and payments), with AI where it pays off. Founder of Katalis.

### What I'm building

- **[Cited](https://github.com/RonnieGex/cited)**, open source under Apache-2.0. It answers a business's customers from the business's own documents, and every answer shows where it came from. It runs on a page, in a website widget or by voice, and plugs into agents over MCP: [Hermes](https://github.com/RonnieGex/hermes-cited) and [DeepSeek Harness](https://github.com/RonnieGex/dsh-cited).
- **Katalis Responde**, the retrieval system in production behind the Construye book. It answers by text and by voice with citations to the exact passage, under a time budget per question, with an hourly external monitor.
- **The Katalis suite** (private, in production). A CRM that is also the identity provider (OIDC) for every app, social publishing wired to the CRM, comment-to-DM with tracked WhatsApp links, and email. Three open-source codebases integrated around one identity and one business model.
- **[Katalis Construye](https://construye.katalishq.com)**, a finance product for small businesses: a 32-chapter web book (taxes, e-invoicing, the true cost of an employee, pricing) and 18 calculators that run on the business's own numbers.
- **[Katalis Lab](https://lab.katalishq.com)** and **[Katalis Clinic](https://clinic.katalishq.com)**, software for dental labs and clinics.

### How I work

I direct coding agents instead of writing most of the code by hand. Every change starts from an approved spec (OpenSpec) and its tests. One agent implements, a different one reviews it adversarially and fixes what it finds, and nothing ships without a gate from a clean clone, secret scanning and my sign-off.

<img src="assets/claude-color.svg" width="16" height="16" alt=""> Claude Code &nbsp;&nbsp; <picture><source media="(prefers-color-scheme: dark)" srcset="assets/codex_dark.svg"><img src="assets/codex_light.svg" width="16" height="16" alt=""></picture> Codex &nbsp;&nbsp; <img src="assets/deepseek-color.svg" width="16" height="16" alt=""> DeepSeek

### Before software

Since 2019 I have brought digital dentistry to clinics and labs in Mexico. I was CTO and Country Manager of FirstFit Mexico, I train on exocad and Medit, and I have trained and certified 140 doctors. My background is industrial and transportation design (IAAD).

### Stack

TypeScript, Next.js, NestJS, Prisma, PostgreSQL, Redis, Python, FastAPI, Docker, Cloudflare Workers, ElevenLabs voice agents and GoHighLevel.

[LinkedIn](https://www.linkedin.com/in/fmgc) · Spanish and English
