# Saathi — voice helper specification

## Product intent

**Saathi** lets a worker speak or type a simple request, sees/hears a response, and helps them use the app. The experience should feel inviting: “बोलून सांगा / बोलकर बताएं / Tell Saathi”.

## Important truth for the three-hour prototype

Build a **voice-enabled assistant prototype**, not an unrestricted AI agent unless a real, already-configured and permitted AI endpoint is present. In this timebox, the dependable baseline is browser speech recognition (where supported) + a small intent handler + browser speech synthesis. This can understand common work-related requests and take app actions, but it is not open-ended generative reasoning. Do not claim otherwise in the UI or pitch. The architecture may leave a clean place to connect an AI endpoint later, but do not spend this hackathon configuring credentials or a backend.

## User experience

1. User explicitly taps “Talk to Saathi”.
2. Show a clear listening state and selected language.
3. Ask for microphone permission only when starting; never listen automatically.
4. Show recognised speech as text so errors are visible.
5. Interpret a supported request and take a real local action (filter jobs, navigate, explain a term, show help).
6. Show the response in text and speak it aloud if speech synthesis is available.
7. If speech recognition fails or is unsupported, explain kindly and offer a text box with a Send button.
8. Provide stop/cancel and retry controls. Do not store or transmit raw audio.

## Supported languages

Try English (`en-IN`), Hindi (`hi-IN`) and Marathi (`mr-IN`) only if the browser exposes support. The language dropdown must reflect the language used for recognition and response. Some browsers/devices may not support all languages. Never pretend recognition succeeded if it did not.

## Supported starter intents

Implement the smallest reliable set; use keyword/phrase variants as appropriate:

1. **Find a trade:** “show electrician jobs”, “मला electrician चे काम दाखवा”, “इलेक्ट्रीशियन का काम दिखाओ”. Filter/show job cards for that trade.
2. **Show My Work:** “my work”, “माझं काम”, “मेरा काम”. Navigate to My Work.
3. **Explain pay/payment date:** “what is payment date?”, “payment date म्हणजे काय?”, “payment date क्या है?”. Explain with simple example text; do not make legal claims.
4. **Help/schemes/documents:** “help”, “support”, “मदत”, “मदद”. Open Support.
5. **Safety:** “is this job safe?”, “is this genuine?”, “हे काम सुरक्षित आहे का?”. Open or explain the suspicious-listing guidance.
6. **Unknown request:** Say/show: “I’m still learning these requests. You can ask me to find a trade, show My Work, explain payment, or open Help.” Offer text input.

If time permits, add locality/minimum-pay intent. Do not promise it unless tested.

## Voice interface visual states

- Idle: clear mic button, example questions and language selector.
- Listening: live indicator, “I’m listening…”, stop button.
- Recognized: transcript shown for review.
- Responding/result: short written answer and optional spoken playback; visibly show any action taken.
- Error/unavailable: plain explanation plus type-to-chat fallback.
- Permission denied: explain how to enable mic in browser settings without blocking the rest of the app.

## Privacy and trust

- Microphone is never enabled automatically.
- Do not record or save audio.
- The hackathon prototype does not send voice to a remote service.
- Do not show a fake “AI is thinking” animation for a long period; respond immediately from supported local intents.
- Assistant advice is informational. It must not promise jobs, verify employers, guarantee pay or claim a listing is criminal.
- If local browser recognition is unsupported, voice does not work: the text assistant remains usable and the limitation must be stated.

## Technical fallback guidance

- Detect availability of `SpeechRecognition` or `webkitSpeechRecognition` before offering the mic as available.
- Use speech synthesis when available, with a text response always visible.
- Stop recognition cleanly when the user presses Stop or leaves the assistant view.
- Handle permission-denied, no-speech, network/service error and unsupported-browser states.
- Keep voice logic in a small module/hook rather than mixing it into every screen.
- Avoid adding a speech package or API configuration during the timebox unless the existing project already includes it.
