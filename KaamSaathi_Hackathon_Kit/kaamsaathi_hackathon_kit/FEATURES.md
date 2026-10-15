# Features and scope lock

## P0 — must work in the demo

### 1. Find Work
- Show a small set of realistic sample jobs for different trades.
- Every card shows trade/job, pay amount and pay unit, area, work duration/hours and payment timing where applicable.
- Search/filter controls must affect results, not be decorative.
- Use “No jobs match this choice” with a reset action when empty.

### 2. Job details and Work Promise Card
- Opening a card displays the same job data used in the list.
- Before acceptance, clearly show amount, whether pay is per day/task, hours, locality, duration and expected payment date/terms.
- Provide clear “Accept this work” and “Go back” actions.
- Explain that this is a saved demo summary, not a legally enforced guarantee.

### 3. My Work
- Accepting a job adds it to My Work.
- Saved jobs stay saved while navigating and after refresh if localStorage is available.
- The details must remain consistent with the original listing.

### 4. Saathi voice helper
- Visible, inviting microphone action labelled with text (not a microphone icon alone).
- Language options: Marathi, Hindi and English, with honest indication of what the browser supports.
- When supported and permitted, speech recognition fills/transmits the spoken phrase into the local intent handler.
- Understand a limited set of useful spoken requests and carry out an actual app action: show a trade's jobs, explain a payment term, open Support, show My Work, or show safety guidance.
- Speak the response with browser speech synthesis when available.
- Show the recognized words and assistant response in text.
- Include stop/cancel listening, clear listening indicator, microphone-denied/error state and text-entry fallback.
- Never turn on the microphone automatically. Never store audio or send it to a service in this prototype.

### 5. Safety warning and report
- Have one fictional sample listing that triggers a transparent demo warning, e.g. it requests an unexplained upfront recruitment fee.
- Explain the signal, give “Avoid this job” and “Report listing” actions.
- A warning is not proof that someone is a criminal. Do not label the employer a confirmed fraudster.

### 6. Worker Support
- Compact resource section with document checklist/help contacts or relevant scheme information researched and sourced before inclusion.
- If a resource cannot be verified before the deadline, mark it “Demo resource—verify before use” or omit its factual eligibility claims.

### 7. Quality
- Responsive mobile-first layout, accessible controls, working navigation, meaningful empty/success/error states.
- No broken main buttons.

## P1 — only after P0 works

- Onboarding/edit profile for trade, experience, availability and locality.
- Marathi/Hindi translation of all core screens (not just the welcome screen).
- Voice requests such as “मला electrician चं काम दाखवा”, “माझं काम कुठे आहे?”, “payment date म्हणजे काय?” with sensible intent handling.
- Basic employer job-post form, only if it can be done without risking P0.

## Explicitly defer

- Production backend/database/authentication.
- Real job posting or real employer identity checks.
- Real payments, chat, notifications, maps or GPS tracking.
- Unrestricted generative AI, unless a working approved API endpoint already exists and integration is safe within the time limit.
- Complex agent orchestration, additional UI frameworks, extensive animation, analytics and full admin dashboards.
- Invented scheme data, fake verification seals, fake testimonials, fabricated user counts or claims that real work was secured.

## Scope cut order if behind

1. Employer side and profile editing.
2. Extra languages beyond one well-tested local language plus English.
3. Animation and decorative visuals.
4. Additional sample resources.

Do not cut the Find Work → Details → Accept → My Work journey, transparent terms, the safety example, the basic Saathi interaction, or final testing.
