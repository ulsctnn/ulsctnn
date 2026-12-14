# Hi, I'm Ulaş 👋

**Full-Stack Developer** · founder of [HypTech Studio](https://hyptech.studio) · Antalya, Turkey
EU citizen, open to remote roles in the EU and on-site/hybrid roles in Turkey.

I build production web applications end to end with **TypeScript, React, Next.js, Node.js and PostgreSQL**, and AI systems in **Python**. Since 2025 I've shipped 7 production sites and apps for clients in healthcare, insurance, travel, construction, hospitality and creative industries, usually in about 10 days, each scoring 100/100 on Lighthouse SEO.

---

## ⭐ Featured: [Lore](https://github.com/ulsctnn/lore)

**Permission-aware RAG over a company's internal knowledge.** Ask questions across Notion, Slack and Google Drive and get streamed answers with citations, built only from documents you're allowed to read.

- **Access control enforced twice:** an ACL filter in every retrieval query, and PostgreSQL row-level security with restrictive policies underneath
- **Hybrid retrieval:** pgvector (HNSW) + full-text search, Reciprocal Rank Fusion, cross-encoder reranking
- **Measured, not claimed:** 51-question golden dataset across 16 personas, a CI gate on permission leakage, generated eval reports

| Retrieval config | Recall@5 | MRR | Permission leakage |
|---|---|---|---|
| vector only | 0.963 | 0.894 | 0 |
| full-text only | 0.935 | 0.811 | 0 |
| **hybrid (RRF)** | **1.000** | **0.940** | **0** |

`Python` `FastAPI` `PostgreSQL` `pgvector` `Celery` `Redis` `Next.js` `TypeScript` `Docker` `GitHub Actions`

---

## 🛠️ Client work

| Project | What | Stack | |
|---|---|---|---|
| **ExpressVisa** | Visa application platform: 11-language application wizard, admin panel, encrypted applicant data, email verification, CI with tests | Next.js, TypeScript, Supabase, Vitest | [live](https://expressvisa.app) |
| **Dr. Hasan Celep** | Medical clinic website in 5 languages on Cloudflare Workers, KVKK-compliant | Next.js, next-intl, OpenNext | [live](https://drhasancelep.com) |
| **Noir Tattoo Studio** | Multilingual portfolio and booking site with a server-side contact API and bot protection | Next.js, next-intl, Resend, hCaptcha | [live](https://noirtattoostudio.com) · [code](https://github.com/ulsctnn/noirtattoo) |
| **Önal Sigorta** | Corporate site for an insurance agency founded in 1975: service catalogue, JSON-LD, legal pages | Next.js (static export), Tailwind | [live](https://onalsigorta.net) · [code](https://github.com/ulsctnn/onalsigorta) |
| **Deniz Tattoos** | Artist portfolio in 3 languages with lightbox gallery and WhatsApp booking | Next.js, Framer Motion | [live](https://www.deniztattoos.com) · [code](https://github.com/ulsctnn/deniztattoo) |
| **Dinç Yatırım İnşaat** | Bilingual construction company site with project portfolio | React, Vite, i18next, EmailJS | [live](https://dincyatiriminsaat.com) · [code](https://github.com/ulsctnn/dincyatiriminsaat) |
| **HypTech Studio** | My studio's site: prerendered React, geo-aware language routing at the edge, Three.js hero | React, Vite, Cloudflare Workers | [live](https://hyptech.studio) · [code](https://github.com/ulsctnn/hyptech) |

## 🧪 Other projects

- **[TradeMaster](https://github.com/ulsctnn/TradeMaster)** · real-time forex signal dashboard (Python, Flask, SQLite)
- **[JavaAi](https://github.com/ulsctnn/JavaAi)** · AI-assisted Java quiz and learning app (Python, Flask)
- **[ulascetinweb](https://github.com/ulsctnn/ulascetinweb)** · personal portfolio with a FastAPI backend and admin panel
- **Lumos G7XCam** · cross-platform camera app with real-time filters (React Native, Expo, Vision Camera, Skia), in progress

---

## 🧰 Tech stack

[![Stack](https://skillicons.dev/icons?i=ts,js,python,react,nextjs,nodejs,fastapi,flask,postgres,supabase,redis,docker,githubactions,tailwind,vite,threejs,vercel,netlify,cloudflare)](https://skillicons.dev)

| | |
|---|---|
| **Frontend** | React, Next.js (App Router), React Native, Expo, Tailwind CSS, Framer Motion, GSAP, Three.js |
| **Backend** | Node.js, Express, FastAPI, Flask, REST APIs, JWT, Celery |
| **Data** | PostgreSQL, pgvector, Supabase, Row-Level Security, SQLAlchemy, Redis, SQLite, MySQL |
| **AI** | RAG, hybrid search, embeddings, reranking, LLM evaluation, Claude API, Ollama |
| **DevOps** | Docker, GitHub Actions, Vercel, Netlify, Cloudflare Workers |
| **Also worked with** | Go (Gin), Angular, Java, PHP |

## 📫 Contact

[ulascetinbusiness@gmail.com](mailto:ulascetinbusiness@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ula%C5%9F-%C3%A7etin-2462a0305/) · [hyptech.studio](https://hyptech.studio)
