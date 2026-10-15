# KaamSaathi

Single-file website prototype (no build step, no dependencies). Demo data only.

## Run locally
1. Install Python 3 (python.org) if you don't have it.
2. In this folder run:  `python -m http.server 8000`   (Mac/Linux: `python3 -m http.server 8000`)
   Or double-click `run.bat` (Windows) / run `sh run.sh` (Mac/Linux).
3. Open http://localhost:8000 in Chrome or Edge (the voice mic needs localhost or https).
4. Needs internet for fonts and icons.


Voice-first, built for low-literacy workers. A mic button on every page lets a worker speak instead of type. Jobs, terms and answers can be read aloud, and an AI helper replies in simple words.

9 Indian languages, picked first. The app opens on language choice and everything follows it. The six newer languages are only partly translated so far.
Clear terms before accepting. The Promise Card shows pay, hours, place, who pays, when paid and overtime in plain rows, with safety, map and audio behind tabs. It does not overload the screen.

Escrow-backed pay promise. The app shows the payment as locked before work starts, with “zero broker, 100% escrow, same-day pay” as the pitch. In this prototype that is a demo, not a real payment system.

Instant employment receipt. Accepting a job produces a receipt in the app with start and end dates, total pay, and both parties’ names and phone numbers. It can be printed or saved as PDF.

Scam check. Workers can paste a job message and get a warning if it asks for money up front. It is a simple keyword check, not a full fraud system.
Easy sign-up and video resume. Sign-up is a mobile number and OTP. A 30-second video introduction replaces a written resume for workers who don’t have one.

Documents, schemes and help in one place. Workers can store their documents and see 7 government scheme flashcards, tagged by age eligibility, with the documents each needs. They can also file a complaint by voice. The scheme details are from memory, so verify them before presenting.

Work by distance. Workers filter jobs at 2 km, 5 km, 10 km or 10 km+, and by trade.

Website that works like an app. It is one lightweight file with no installation, and it can be hosted free on GitHub Pages.
