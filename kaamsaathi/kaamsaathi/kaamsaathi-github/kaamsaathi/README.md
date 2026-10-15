# KaamSaathi

Voice-first, multilingual job website for daily-wage workers: find work, see a clear pay promise, get an employment receipt, store documents and explore government schemes. Demo data only.

Status and roadmap: see [PROGRESS.md](PROGRESS.md). License: MIT.

## Features
Language-first onboarding (9 languages) · account + details + video intro · distance and trade filters · Promise Card · printable employment receipt · Saathi voice helper on every page · documents upload · schemes flashcards · voice complaints · settings

Single-file website (no build step, no dependencies).

## Run locally
1. Install Python 3 (python.org) if you don't have it.
2. In this folder run:  `python -m http.server 8000`   (Mac/Linux: `python3 -m http.server 8000`)
   Or double-click `run.bat` (Windows) / run `sh run.sh` (Mac/Linux).
3. Open http://localhost:8000 in Chrome or Edge (the voice mic needs localhost or https).
4. Needs internet for fonts and icons.

## Push to GitHub
1. Create an empty repo named `kaamsaathi` on github.com.
2. In this folder:
   git init
   git add .
   git commit -m "KaamSaathi prototype"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/kaamsaathi.git
   git push -u origin main
3. Optional hosting: repo Settings > Pages > Deploy from branch > main > / (root).

## Works differently outside Claude
- Saathi's AI fallback and automatic translation of text not yet translated into
  Gujarati, Tamil, Telugu, Bengali, Kannada and Punjabi only work on the Claude-hosted version.
  Elsewhere those words show in English. English, Hindi and Marathi are hand-translated
  (scheme eligibility/steps text is English until translated).
- Uploaded documents and videos are not saved after a reload.
- Employer phone number and helpline are placeholders.
