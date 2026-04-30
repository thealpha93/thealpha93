# Hi, I'm Aakash 👋

Lead Software Engineer & Solutions Architect based in Auckland, NZ.  
I build distributed systems, data pipelines, and AI-native infrastructure — and I like doing it in the open.

---

## 🔨 What I'm working on

- **[VecLite](https://github.com/thealpha93/VecLite)** — client-side vector search that scales. Rust/WASM powered, 100k vectors in 400ms, entirely in the browser. No server. No API keys. No data leaves the device.
- **IoT telemetry at scale** — Go + Kafka + TimescaleDB pipeline handling 16K msg/s
- **LLM-native tooling** — agentic workflows, RAG pipelines, MCP servers
- **DevSecOps patterns** — security-first architecture from day one, not bolted on at the end

---

## 🌟 Featured: VecLite

> Client-side vector search that scales. Rust/WASM powered — works where pure JS breaks down.

```ts
import { VecLite } from 'veclite'

await VecLite.init()
const db = new VecLite({ dimensions: 1536 })

db.upsert([{ id: 'doc1', vector: embedding, metadata: { category: 'science' } }])

const results = db.search({ vector: queryEmbedding, topK: 5 })
// 100k vectors. 400ms. Zero server.
```

[![npm](https://img.shields.io/npm/v/veclite?style=flat-square)](https://www.npmjs.com/package/veclite)
[![CI](https://github.com/thealpha93/VecLite/actions/workflows/ci.yml/badge.svg)](https://github.com/thealpha93/VecLite/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](https://opensource.org/licenses/MIT)

→ **[Check it out](https://github.com/thealpha93/VecLite)** · PRs and issues welcome · v0.4 coming soon with `veclite/rag`

---

## 🤝 Open to

- **Contributing** to OSS projects in Go, TypeScript, or Rust — especially distributed systems, data infra, or AI tooling
- **Collaborators** on VecLite and other projects — PRs, issues, and ideas are genuinely welcome
- **Mentoring** engineers navigating the jump from mid to senior, or into architecture
- **Building together** — if you have an interesting problem, let's talk

---

## 🛠 I work mostly in

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

---

## 📊 GitHub Stats

![Aakash's GitHub stats](https://github-readme-stats.vercel.app/api?username=thealpha93&show_icons=true&theme=dark&hide_border=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=thealpha93&layout=compact&theme=dark&hide_border=true)

---

## 🌐 More about me

If you want the full picture — past work, case studies, and what I'm thinking about —  
→ [scalewithaakash.pages.dev](https://scalewithaakash.pages.dev)

Or just say hi: **tmaakash143@gmail.com**
