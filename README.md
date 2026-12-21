# Skyline Reflex Arena

A 60-second reaction-and-aim booth game over an original neon skyline.
Built for **Cloud9 x JetBrains "Sky's The Limit" — Category 3: event mini-game**
(expo-booth play: big screen, walk-up players, touch or mouse).

## Play

Open `index.html` in any modern browser — that's it. Single file, no build step,
no network, no assets to load. To host it, drop the file on any static host
(GitHub Pages, itch.io HTML upload, a booth laptop) and share the link.

- **Orb +10** · **Gold orb +50** (small, brief) · **Drone +30** (moving) ·
  **Storm cloud −40** (trap: costs points and breaks your combo)
- Every 8 chained hits raises the score multiplier, up to **×5**; a miss or a
  storm resets it
- Four 15-second phases (Warm-up → Rush → Frenzy → Final 15) spawn targets
  faster, smaller and shorter-lived
- End screen shows score, accuracy, best combo and average reaction time;
  players can save their name to the on-device leaderboard (`localStorage`)
- Controls: mouse, touch/pointer, `Space` start/pause, `P` pause, `R` restart;
  generated WebAudio sound effects with a mute toggle

## Design notes for a booth

- Readable from metres away: oversized HUD, high-contrast targets, one-button start
- A full run is exactly 60 seconds, so queues move and scores compare fairly
- Local leaderboard turns passers-by into competitors ("beat the name on screen")
- Works offline on a booth laptop; no accounts, no tracking, no data leaves the device

## Originality

All artwork (skyline, moon, targets, storm clouds) is drawn in code on a canvas.
No Riot Games or third-party assets, characters, logos or sounds are used.

## AI use disclosure

Built with AI assistance (game code, balancing and copy drafting) under human
direction. Final design decisions and testing are the author's.

## JetBrains tools

<!-- TODO (author, before submission): replace this placeholder with the truth.
     Example shape: "Developed and debugged in WebStorm (JetBrains trial via the
     hackathon) — used its live preview, JS inspections and Git integration.
     Screenshot/recording of the project open in WebStorm: <link>." -->
Developed with JetBrains tooling: **<TODO: name the JetBrains IDE actually used,
what you used it for, and add a screenshot link>**. The hackathon trial code is
requested through Devpost registration (allow ~5 business days for the email),
so register early and open this project in the IDE before submitting — the
submission should only claim tool use that actually happened.

## Submission checklist (Category 3)

- [ ] Public code repository containing this file and README
- [ ] Public demo link (static host) that loads without login
- [ ] Demo video (see `VIDEO_SCRIPT.md`)
- [ ] JetBrains tool use completed and documented above (replace the TODO)
- [ ] Devpost project page filled from `SUBMISSION.md`
- Deadline per plan: 2027-01-13 03:00 Beijing time (re-check Devpost)
