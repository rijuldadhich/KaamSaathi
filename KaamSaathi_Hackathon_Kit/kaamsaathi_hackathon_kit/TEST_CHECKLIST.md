# Definition of done — manual test checklist

Test in the actual running app. Mark complete only after checking the behavior, not because the code was written.

## Core job journey

- [ ] App starts and the correct local run command is documented.
- [ ] Find Work is understandable without an explanation.
- [ ] Cards show pay units, locality and hours/duration.
- [ ] Search/filters change the visible jobs.
- [ ] Selecting a job opens the correct details.
- [ ] Work Promise Card terms match the original job card.
- [ ] Accepting a job gives a clear confirmation.
- [ ] Accepted job appears in My Work.
- [ ] Saved jobs appear in the saved area.
- [ ] Refresh does not break state; localStorage fallback works if storage is unavailable.

## Saathi voice helper

- [ ] Microphone starts only after a deliberate tap.
- [ ] Listening indicator and stop/cancel button are visible.
- [ ] Recognised words are shown as text.
- [ ] A supported “find trade” request filters/shows the correct jobs.
- [ ] A My Work request navigates to My Work.
- [ ] A payment explanation request returns a simple accurate response.
- [ ] A help/safety request navigates or provides guidance.
- [ ] Spoken response works where speech synthesis is supported; visible text response always exists.
- [ ] Unsupported browser, denied permission and no-speech states do not crash the app.
- [ ] Typing a request works when microphone support is unavailable.
- [ ] No audio is stored or sent remotely.

## Trust and support

- [ ] Flagged sample job clearly explains the reason for the warning.
- [ ] Copy does not state that a warning proves fraud.
- [ ] Report action gives visible feedback.
- [ ] Support information has checked sources or an honest demo/unverified label.
- [ ] No fake verified badges, real placement claims or fake payment confirmations.

## Visual and inclusive quality

- [ ] Mobile viewport: no horizontal overflow or clipped actions.
- [ ] Buttons and interactive elements are large enough to tap.
- [ ] Text and button contrast are readable.
- [ ] Navigation labels are understandable.
- [ ] Icons have labels where needed; colour is not the only status cue.
- [ ] Back/cancel actions work.
- [ ] Empty and error states are friendly and provide a next step.
- [ ] Reduced-motion preference is respected where animation exists.

## Final release

- [ ] Main journey rehearsed from a known starting state.
- [ ] No critical console/compile errors that block the demo.
- [ ] Known issues noted in `PROJECT_PROGRESS.md`.
- [ ] Build frozen before presentation.
