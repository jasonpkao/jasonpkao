# Hi, I'm Jason Kao 👋

Project manager with **9 years in financial services** (asset management, investor relations, governance and cross-team delivery), now moving into **applied AI**. I build AI tools for my own work in personal projects: I design the workflow, the guardrails and the review steps, and build the code together with AI coding agents.

## Projects

| Project | What it is |
|---|---|
| [**ai-assistant-team**](https://github.com/jasonpkao/ai-assistant-team) | Five Discord bots (manager, research, events, developer, reviewer) in isolated Docker containers; Codex CLI for coding and independent code review; merges to `main` need my approval in Discord. |
| [**ai-meeting-notetaker**](https://github.com/jasonpkao/ai-meeting-notetaker) | Self-hosted n8n workflow: meeting audio → Mistral transcription with speaker labels → structured summary and action items → Notion; v2 FastAPI server for chunked uploads. |
| [**newsletter-speed-reader**](https://github.com/jasonpkao/newsletter-speed-reader) | n8n + a small CrewAI/FastAPI agent that summarises allowlisted email newsletters twice a day into a searchable Notion database, de-duplicated by message ID. |
| [**ai-prospecting-crm**](https://github.com/jasonpkao/ai-prospecting-crm) 🚧 | *Work in progress.* AI-assisted B2B outbound research and drafting with human review at every step, plus a small two-user CRM. |

## Tools I've actually used in these projects

n8n · Python · FastAPI · CrewAI · Docker Compose · systemd · Discord bots · OpenAI Codex CLI · Mistral API (Voxtral) · Notion API · Cloudflare Workers / D1 · MCP (a small tool server for a GitHub gatekeeper)

## How I work with AI

- Write down the goal, acceptance criteria and what a human must approve *before* building.
- Keep secrets away from the AI and the bots; give agents the narrowest access that works.
- Treat AI output as a draft: summaries, research and outreach are checked by a person.

---

**中文簡介**：9 年金融業經驗的專案經理，正轉往 AI 應用開發。在個人專案中親手打造 AI 工具：由我設計流程、權限與審核關卡，程式與 AI coding agent 協作完成。
