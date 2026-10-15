# KaamSaathi – Progress

Last updated: 2026-10-15 · Status: working prototype (demo data, no backend)

## Done
- [x] Language-first flow: 9 languages (English, Hindi, Marathi hand-translated; Gujarati, Tamil, Telugu, Bengali, Kannada, Punjabi partly translated)
- [x] Account creation (mobile + demo OTP), personal details, video introduction (record/upload or skip)
- [x] Work page: trade filter, distance filter (2 km / 5 km / 10 km / 10 km+), Available-today switch, quick apply
- [x] Promise Card with escrow banner, Safety / Map / Listen tabs, More details
- [x] Employment receipt (worker + employer names and phones, start/end dates, total) with Print / Save as PDF
- [x] My Work (Saved / Booked / Done), shift screen, overtime approval (₹950 + 1.5h × ₹120 = ₹1,130), SOS
- [x] Saathi voice assistant: floating mic on every page, speech recognition, spoken replies, typed fallback, AI fallback (Claude-hosted version only)
- [x] Help hub: Check a job, My documents (upload/view/replace/delete), Work assessment (wait 3 days) with 7 scheme flashcards and scheme detail pages, Reach us + voice complaint
- [x] Settings: profile, my work and receipts, language switch, log out
- [x] Responsive website layout, premium navy / violet / gold theme, no dark mode

## Checked
- Scripted checks: all screens render in all 9 languages; onboarding, filters, documents, schemes and complaints behave as expected; every text label has an English version.
- NOT yet checked in a real browser: microphone, real file uploads, real printing.

## Not built yet
- [ ] Payout and cash voucher, multi-day payout, paid success
- [ ] Disputes (status, offer, hearing, outcome)
- [ ] Review / rating, work record slip
- [ ] Scam-warning and report-sent screens, finish-with-code
- [ ] Results map, scheme/document detail pages beyond the 7 flashcards

## Known limits
- Demo only: OTP accepts any 4 digits, employer phone and helpline are placeholders.
- Documents, videos, receipts and complaints are kept in the browser session only (lost on reload).
- AI answers and auto-translation of untranslated text work only on the Claude-hosted version; elsewhere untranslated text shows in English.
- Scheme amounts and rules were written from memory – verify on official sites before real use.
- Language translations for the six newer languages need a native-speaker review.

## Next steps
1. Test mic, upload and print in Chrome and on a phone.
2. Build payout and disputes screens.
3. Add a backend (real OTP, document storage, saved receipts, payments).
