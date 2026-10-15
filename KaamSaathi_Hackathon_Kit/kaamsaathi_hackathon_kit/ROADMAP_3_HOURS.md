# Three-hour execution roadmap (180 minutes)

This is a strict timebox, not a promise that every optional feature will fit. If time is lost, cut optional items in `FEATURES.md`.

| Clock | Duration | Owner/tool | Deliverable / exit condition |
|---|---:|---|---|
| 00–08 | 8 min | Human + Antigravity | Inspect repo, run app or create minimal starter, record run command. |
| 08–23 | 15 min | Stitch | One coherent screen set and design direction; stop when usable. |
| 23–35 | 12 min | Claude design | One refinement pass, prioritize worker clarity and Work Promise Card. |
| 35–115 | 80 min | Antigravity | Build app shell, Find Work, details, Work Promise Card, My Work, safety, support, and voice helper UI. |
| 115–140 | 25 min | Antigravity | Wire actions, filters, local persistence and supported voice intents/fallback. |
| 140–155 | 15 min | Human + Antigravity | Run `TEST_CHECKLIST.md`; fix critical issues before asking for polish. |
| 155–167 | 12 min | Claude reviewer | Review actual screenshots; give at most three fixes. Skip if core journey is broken. |
| 167–175 | 8 min | Antigravity | Apply only low-risk fixes and retest the main journey. |
| 175–180 | 5 min | Human | Freeze changes, prepare starting screen and demo notes. |

## Stage gates

### At minute 35
Design direction is finished. Do not return to repeated design generation.

### At minute 115
All required screens exist and the app runs. If not, reduce scope immediately and prioritize the main journey.

### At minute 140
The main job flow works. Do not start new features after this point.

### At minute 155
Begin final review. If core interactions are broken, use Antigravity to fix rather than doing the Claude polish pass.

### At minute 175
Freeze the build except for a catastrophic last-minute issue.
