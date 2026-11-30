# METIS & ATHENA — Mythology Quiz Arena

A **runnable, dependency-free** web multiplayer prototype for up to 20 players per room. No API keys needed. Uses Node.js built-in HTTP + Server-Sent Events for live synchronized questions, authoritative scoring and text chat. Responsive and installable as a PWA. Can be packaged for Android/iOS with Capacitor after deployment/build work.

## Start

Requires Node.js 20+.

```bash
cd metis-athena
npm start
```

Open **http://localhost:3000**. Click **Oyun kur** to create a room. Use a separate browser or private window to visit the displayed invite link and join as a player. The host controls questions, pause, scoring mode, and game start. The room persists in memory while the server is running.

For access from phones on the same Wi-Fi, use `http://YOUR_COMPUTER_LAN_IP:3000` and allow the port through the firewall. Microphone access generally requires HTTPS, except localhost. For remote users, deploy the Node server on a service supporting long-lived HTTP connections / SSE and HTTPS. Avoid static-only hosting for the server.

## Implemented

- 20-player room limit; six-digit invite codes; host controls; server synchronized question deadlines.
- Server-side scoring: `(1000 + up to 500 speed bonus) × difficulty + streak bonus` for correct answers; Wisdom mode removes speed bonus. Team leaderboard based on mean scores.
- 25 mythological avatars, filtered catalog, front/back card, motto spoken via browser TTS, personalized gradient environment.
- Procedural original sound effects / jingles, mute button, results, chat retained after game, leaderboard.
- Host-configurable 0–30-second inter-question interval, automatic or manual advance.
- CSV/TXT/JSON question import, template export, manual editing, ready-to-play 15-question mythological set.
- PWA manifest and service worker for installable web experience.
- Experimental WebRTC microphone mesh voice using the app's SSE signaling. Not production hardened, no TURN server, and 20-way audio **is not performance validated**.

## Not implemented / not production ready

- AI screenshot OCR and full AI prompt generation; no model/API connection is included. Prompt search filters the bundled bank.
- Direct DOCX/PDF import in the UI; use `tools/extract_questions.py` below to convert basic text, then import CSV.
- Finished cinematic portrait art for every character (original assets or licensed art required). The prototype uses stylized glyph cards and gradients.
- Production-grade voice room at 20 participants; LiveKit or another SFU with server-issued access tokens is recommended.
- Persistent database, user accounts, moderation/report/block tools, anti-abuse, rate limiting, reconnection reservations, accessibility QA, load testing, data deletion/privacy policy.
- Signed Android AAB, iOS IPA, app-store submission, store accounts, live production deployment. The current repository is a playable web prototype, not a published store app.

## CSV format

`question,A,B,C,D,answer,category,seconds,difficulty`

Answer can be A/B/C/D or 0/1/2/3. Save as UTF-8. Review answers before starting.

## Deploy / native roadmap

1. Put repository in GitHub, host the Node process on an HTTPS server that supports SSE, set PORT as required, and add a domain.
2. Split frontend into a separately built web bundle and install Capacitor (https://capacitorjs.com/docs) with Android/iOS projects. Test native microphone permission and audio behavior.
3. Replace WebRTC mesh with an SFU such as LiveKit, add a persistent store and user identities, enforce host/room permissions, rate limiting and abuse controls.
4. Create privacy policy, terms, content rating, store assets, test plans, and signed builds. Submit through developer accounts and complete store review/testing.

## Security limitations

Rooms are ephemeral in memory. Host token is stored in browser session storage; keep it private. Public room codes are not secure authorization. This is a prototype: do not use for sensitive personal data or unrestricted public launch without hardening.
