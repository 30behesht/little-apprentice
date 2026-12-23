# Little Apprentice

**Teach it. Watch it try.**

Little Apprentice is an original teaching workshop built for Pollinations quest [#24039 — Teach the AI](https://github.com/pollinations/pollinations/issues/24039). Meet Pico, a curious AI pupil. Teach it a small skill, clarify its question, and give it a practical transfer challenge. Review three specific actions and coach it. Its next mission uses your feedback, and a teacher-rated progress chart shows change between attempts.

[Open Little Apprentice](https://30behesht.github.io/little-apprentice/)

## Try it

Open `index.html` in a browser and select **Try demo** for a complete two-mission scripted example, with no network or credit usage.

For real AI, serve this directory over HTTPS (GitHub Pages works) or localhost. Click **Connect Pollinations**, approve the scoped authorization, enter a lesson, and play. Live calls use the user's own Pollinations balance. The app does not require an app API key or a server.

## What makes it different

- Three observable mission actions rather than only asking the model to explain a lesson back.
- Step-by-step teacher judgement, actionable coaching, and transfer to a different scenario.
- A visual progress history with accuracy explicitly based on the teacher's own ratings.
- An animated original Pico character, keyboard-accessible controls, responsive layout, and reduced-motion support.
- A clearly labelled offline demo for trying the whole teaching loop without using credit.

## Pollinations integration

The static app implements the official OAuth authorization-code flow with PKCE (S256), validates the callback state, and exchanges the one-time authorization code directly with Pollinations. The default model is `openai/gpt-5.4-nano`, using the official chat-completions endpoint. The app requests a model-limited delegated key, suggests a $1 budget and a one-day expiry; the user controls authorization and can revoke it in their account. No other backend or paid-only model is required.

Documentation: [Pollinations Pay](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md), [API reference](https://gen.pollinations.ai/docs).

## Privacy and safety

No names, accounts, recordings, analytics or personal data are collected by the app. Do not enter private details in lessons. Live lesson content is transmitted to Pollinations as necessary to generate the pupil's response, subject to that service's policies. Lesson state stays in page memory; only the scoped token and temporary PKCE state are held in browser session storage. Disconnect removes the local token. The authorized key can also be revoked through the Pollinations account. The model is prompted to use age-appropriate content and never ask for personal details. Model responses are rendered as text, not executable markup.

## Run locally

```bash
python -m http.server 8000
```

Open http://localhost:8000. No build step, backend or package installation is needed for the app. Automated browser tests were run locally. The test mocks OAuth and generation APIs; production sign-in and real generation still need verification on the hosted app.

The bundled Vazirmatn font is provided under SIL Open Font License 1.1; see FONT-LICENSE.txt.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)
