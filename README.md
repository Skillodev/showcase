# Showcase

Public write-ups of products I'm building, most of whose source is private. Each section says what the product is, who it's for and where it stands.

Built by [Emmanuel Pius](https://github.com/Skillodev), agent engineer and founder at [Savilinks Technology](https://savilinks.com).

| Product | Status | What it is |
|---|---|---|
| [Spikora + Kernora](#spikora--kernora) | In progress | YouTube automation agent and the n8n workflow engine underneath it |
| [Techne](#techne) | Near MVP | Learning platform built around live classes and 1:1 mentoring |
| [taiLOR](#tailor) | Near MVP | Flutter mobile app for tailors |
| [SabiSTEM.ai](#sabistemai) | In development | AI-powered STEM education platform for African learners |
| [Ohun](#ohun) | Planned | AI training-data platform for African languages |
| [Agensi skill packs](#agensi-skill-packs) | Live | SKILL.md packs for YouTube production |

AgentFence has [its own repo](https://github.com/Skillodev/agentfence).

---

## Spikora + Kernora

**Status:** in progress. Internal tools for a closed team, with commercial plans later.

**Spikora** is a YouTube production agent. It takes a video from research through script, visuals, voiceover and render into a review pack, and then waits for a human to approve it.

- **Review gate:** reviewers score each video 1 to 10, and it only passes if every reviewer scores 8 or higher. Anything lower comes back with notes.
- **Human in the loop:** nothing is published without a person approving it.
- **Team workflow:** finished packs land in shared storage with an alert to the team for review.

**Kernora** is the engine underneath: a secure, production-grade n8n-based workflow and agent engine that Spikora and other products build on.

**Stack:** n8n, Docker, LLM agents, TypeScript.

---

## Techne

**Status:** near MVP.

A learning platform for trainees and mentees, built around **live classes and 1:1 mentoring** rather than recorded video. The name comes from the Greek *techne*, meaning craft: the idea is to teach the underlying craft of technology, not just tools.

- Live sessions with a one-click join for enrolled learners
- Course and cohort management
- Admin dashboard for enrolment, payments tracking and reporting
- Separate dashboards for partner institutions
- Apple HIG-inspired interface

**Stack:** TypeScript, Node.js, PostgreSQL.

---

## taiLOR

**Status:** near MVP. Landing page: [taila.app](https://taila.app)

A Flutter mobile app for tailors, built to help them present their work and reach customers, starting with tailors in Abuja.

**Stack:** Flutter, Dart.

---

## SabiSTEM.ai

**Status:** in development. Prototype built, mobile app in progress.

An AI-powered STEM education platform for African learners. The brand is voice-first and premium, designed to feel made for the people using it.

**Stack:** mobile, AI.

---

## Ohun

**Status:** planned.

An AI training-data and annotation platform for Nigerian and African AI products, starting with four languages: Yoruba, Hausa, Igbo and Pidgin. Most AI models are weak in these languages because the data is thin. Ohun is meant to help close that gap with quality human-annotated data.

---

## Agensi skill packs

**Status:** live on [Agensi.io](https://agensi.io).

SKILL.md packs that turn an AI coding agent into a YouTube production studio: research, script, voiceover, visuals, thumbnails and a review gate.

- **Free pack:** [yt-studio-standalone](https://github.com/Skillodev/yt-studio-standalone) on GitHub, also listed on Agensi as [Produce YouTube Pack, a $0/mo local AI studio](https://agensi.io/skills/produce-youtube-pack-0-mo-local-ai-studio). A full pack with a long video, two Shorts, two thumbnails and a review gate.
- **Pro pack:** [Yt Studio Multi Channel Pro](https://agensi.io/skills/yt-studio-multi-channel-pro). Adds multi-voice selection and per-niche rulebooks.

---

## Contact

[Portfolio](https://v0-emmanuel-pius-portfolio.vercel.app/) · [LinkedIn](https://linkedin.com/in/emmanuelpiusharuna) · [Email](mailto:infoemmanuelpius@gmail.com)
