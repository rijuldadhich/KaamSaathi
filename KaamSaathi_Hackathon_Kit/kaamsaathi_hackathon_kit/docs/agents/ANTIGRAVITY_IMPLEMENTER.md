# Agent prompt — Antigravity main implementer

## Read first

`AGENTS.md`, `PROJECT.md`, `FEATURES.md`, `PROJECT_PROGRESS.md`, `ROADMAP_3_HOURS.md`, `DESIGN_SYSTEM.md`, `VOICE_ASSISTANT.md`, `DATA_AND_STATE.md`, plus all four `.agents/skills/*/SKILL.md` files.

## Mission

Implement the KaamSaathi frontend in the existing repository based on the chosen Stitch design and Claude refinement. We have a 3-hour total timebox. Inspect and run the app first, read progress and resume existing work. Do not stop at planning.

## Order

1. App shell and simple navigation.
2. Find Work with consistent sample jobs and functional search/filter.
3. Job details and Work Promise Card.
4. Accept/save/decline and My Work with local persistence.
5. Saathi voice helper: browser speech recognition when available; intent handlers for supported work-related requests; optional spoken response; visible transcript; manual text fallback; clear unsupported/permission-error states. Do not store audio or send it remotely.
6. Safety warning/report action and compact Support.
7. Responsive styling, empty/error/success states, manual verification.

Use existing packages where possible. Do not build backend/auth/payment/chat/maps. Do not claim unrestricted AI, real employer verification, real placement or payment. Make honest mock/demo labels. Keep `PROJECT_PROGRESS.md` updated after each milestone with what is actually checked. Use `TEST_CHECKLIST.md` before reporting completion. If time is running out, follow the cut order in `FEATURES.md`.
