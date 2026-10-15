# Agent operating rules — read before doing work

## Required reading

Every agent must read:
1. `PROJECT.md`
2. `FEATURES.md`
3. `PROJECT_PROGRESS.md`
4. `AGENTS.md`

Design/coding agents must also read `DESIGN_SYSTEM.md`. Anyone implementing or reviewing voice must read `VOICE_ASSISTANT.md` and `.agents/skills/voice-assistant/SKILL.md`. The main coding agent must read `ROADMAP_3_HOURS.md`, `DATA_AND_STATE.md`, `.agents/skills/inclusive-mobile-ux/SKILL.md`, `.agents/skills/frontend-demo/SKILL.md`, and `.agents/skills/trust-and-safety/SKILL.md`.

## One owner for code

- **Stitch:** generate design references; does not edit the repository.
- **Claude design pass:** refine design references/spec only; does not independently edit the application code.
- **Antigravity Main Implementer:** sole owner of app code during implementation.
- **Claude Reviewer:** read-only review of actual screenshots/code; suggests at most three high-impact fixes.
- **Antigravity Fixer:** same project owner applies chosen fixes and retests.
- **Trae:** emergency backup only if Antigravity cannot run/build in the first 10 minutes. Never let two agents edit the same working tree at once.

## Required workflow

1. Inspect existing files and run the app before editing.
2. Check `PROJECT_PROGRESS.md` and resume from the recorded status. Do not redo completed work.
3. Make small, testable changes. Prefer working features over long plans.
4. After each milestone, update `PROJECT_PROGRESS.md` with completed items, test evidence, current blocker and next action.
5. If stuck for more than five minutes, state the blocker and take the simplest viable fallback.
6. Never say a feature works without actually checking it.
7. Before completion, run the app and follow `TEST_CHECKLIST.md`.

## Do not do these things

- Do not stop at analysis, planning, wireframes or a TODO list. Implement.
- Do not overwrite or restructure the existing project without evidence it is necessary.
- Do not add a backend, database, authentication or API integration for the MVP.
- Do not install a package or MCP server just because it might be useful.
- Do not use browser/desktop automation, deploy, delete user files or expose secrets without explicit permission.
- Do not add keys, passwords or `.env` contents to source control or logs.
- Do not create fake user statistics, testimonials, verified employers, completed payments or real job-placement claims.
- Do not enable microphone access automatically, record audio, or send speech externally in this demo.
- Do not create more than one alternative design after Claude's single refinement.
- Do not allow optional styling to delay the main user flow or leave no time for testing.

## Definition of done

The required P0 features in `FEATURES.md` are implemented to the extent feasible within the timebox; main interactions are manually checked; UI is usable on mobile; sample/voice capabilities are described honestly; progress and known issues are recorded. If a P0 item must be cut, record the reason rather than pretending it is done.
