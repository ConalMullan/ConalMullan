### Hi, I'm Conal 👋

I run production infrastructure with AI agents, and I build the guardrails that make that safe.

I'm Head of Operations at [Digital Samba](https://www.digitalsamba.com), a GDPR-first WebRTC video platform, working remotely from Donegal, Ireland 🇮🇪. I've spent 25 years keeping servers alive, from Intel's EMEA estate to the real-time video fleet I look after now, on bare metal and four providers. These days most of that work goes through Claude Code.

**What I work on**

Most of it lives in private repos at work: the fleet code, the agent runtime, the compliance tooling. What I can share is further down.

- 🏗️ **Fleet as code.** A platform whose config only ever lived on the servers, moved into OpenTofu, Ansible and SOPS/age without changing anything first: nothing was managed until it rendered byte-identical to what was running. Every change is staged, checked on the host and diffed before it goes live. CI gates on lint, the byte-identical render and no plaintext secrets, and a drift check catches anything edited by hand. The fortnightly platform release runs from the repo.
- 🤖 **Agent-run operations.** One repo that an agent operates: inventory, incidents, release runbooks and compliance evidence, all in git, synced to a KPI dashboard by hooks.
- 🛟 **Reliability you've actually tested.** Disaster recovery on a second cloud that starts from cold in about 15 minutes and costs nothing while dormant. Redis failover drills. Monitoring that pages less (alert noise cut by about 58%) and catches the checks that have quietly died.
- 🔐 **Zero-trust and compliance as code.** A self-hosted WireGuard mesh, with public SSH closed on production, and MCP servers that answer ISO 27001 evidence questions directly.
- 🛡️ **Agents with guardrails.** A self-hosted runtime for always-on agents with signed human approvals, protection against self-approval, and blind A/B evals before any model change.
- 🎙️ **Real-time voice and video agents.** STT → LLM → TTS → GPU lip-sync, joining live WebRTC calls, with barge-in.

**Open source I created and maintain**

| Project | What it does |
|---|---|
| [**agent-video-toolkit**](https://github.com/digitalsamba/agent-video-toolkit) ![stars](https://img.shields.io/github/stars/digitalsamba/agent-video-toolkit?style=flat-square) | A side project: tell your coding agent what video you want: it writes the script and generates the voiceover, music and visuals, then renders the MP4 on open-source models that cost cents. |
| [**embedded-api-mcp-server**](https://github.com/digitalsamba/embedded-api-mcp-server) | Hosted MCP server (167 tools, OAuth sign-in) that lets AI assistants create rooms, manage recordings and run live sessions on a real-time video API. |
| [**digital-samba-skill**](https://github.com/digitalsamba/digital-samba-skill) | Agent Skill that teaches coding agents to build video-call integrations correctly (API, SDK, JWT patterns). |
| [**ralph-builder**](https://github.com/digitalsamba/ralph-builder) | Autonomous Claude Code loops: an interview turns your project into a PRD of atomic tasks, then a loop runs Claude with fresh context each round, verifying each task, until it's done. |

**Stack I reach for**

Infra: `OpenTofu` · `Ansible` · `SOPS/age` · `Docker` · `Prometheus` · `Grafana` · `WireGuard/Headscale` · `ZFS` · `Linux` on bare metal, AWS, Scaleway and Exoscale<br>
AI: `Claude Code` · `MCP` · `Python` · `TypeScript/Node` · `Modal`<br>
Real-time: `WebRTC` · `Janus` · `TURN` · `Remotion`

**Elsewhere**

[LinkedIn](https://www.linkedin.com/in/conal-mullan/)

<sub>Views here are my own. Liverpool fan, for my sins. ⚽</sub>
