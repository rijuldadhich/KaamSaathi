# KaamSaathi — Hackathon Build Kit

**Purpose:** a short, practical source of truth for building the Artemis 2026 prototype for **“Beyond the Waiting Line.”**

## Start here

1. Open the existing KaamSaathi project in Antigravity. Do not replace a working repository.
2. Give the main coding agent `AGENTS.md`, `PROJECT.md`, `FEATURES.md`, `PROJECT_PROGRESS.md`, `DESIGN_SYSTEM.md`, `VOICE_ASSISTANT.md`, and `ROADMAP_3_HOURS.md`.
3. Run the app before changing anything. Record the result in `PROJECT_PROGRESS.md`.
4. Use Stitch for the first visual direction, then Claude for one focused design refinement.
5. Give the approved screens/references and the implementation instructions in `docs/agents/ANTIGRAVITY_IMPLEMENTER.md` to Antigravity.
6. Update `PROJECT_PROGRESS.md` at each milestone. One agent owns the code at a time.

## Project files

- `PROJECT.md` — problem, audience and product promise.
- `FEATURES.md` — required, optional and explicitly deferred scope.
- `PROJECT_PROGRESS.md` — live checklist and handoff log; update it during the hackathon.
- `AGENTS.md` — shared rules, task ownership and no-go actions.
- `ROADMAP_3_HOURS.md` — strict 180-minute plan.
- `DESIGN_SYSTEM.md` — visual direction and inclusive UX rules.
- `VOICE_ASSISTANT.md` — voice-first helper behavior, supported intents and fallbacks.
- `DATA_AND_STATE.md` — mock-data fields and front-end state expectations.
- `TEST_CHECKLIST.md` — definition of done.
- `DEMO_SCRIPT.md` — short live-demo story.
- `docs/agents/` — tool/role-specific prompts.
- `.agents/skills/` — reusable focused implementation skills. These are ordinary Markdown guidance files; explicitly attach/read them if your agent platform does not auto-discover this folder.

## Three-hour decision rule

A fully production-ready employment platform and unrestricted generative voice AI are **not** realistic promises for three hours. The target is an honest, polished prototype: voice input when browser support allows it, spoken output when available, a set of useful conversational intents, a text fallback, and working demo data. Do not claim real employer verification, real-world job placement, payments, or open-ended AI capabilities that are not implemented.
