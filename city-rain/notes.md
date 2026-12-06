# CITY RAIN — build notes

Built by **MiniMax-M4** from the single prompt in [`prompt.md`](prompt.md), via the Anthropic-compatible endpoint `https://api.minimax.io/anthropic/v1/messages`.

- **Effort:** `output_config.effort: "max"` on every round
- **Streaming:** `stream: true`
- **max_tokens:** 64000 — accepted as requested, no lowering needed
- **Rounds:** 5, all in one conversation (each request carried the full prior conversation, including M4's thinking)
- **Code edits by hand:** none. `index.html` is M4's output only: round 2 + round 3 text joined byte for byte, then M4's own FIND/REPLACE edits from rounds 4 and 5 applied verbatim by a script that required each FIND to match exactly once.

## Totals

| | |
|---|---|
| Total model time | 1,800 s (30.0 min) across 5 rounds |
| Input tokens (uncached) | 62,740 |
| Input tokens (cache read) | 493,816 |
| Output tokens | 203,623 (161,482 thinking + 42,141 visible) |
| Final file | `index.html`, 95,284 bytes, single file, no external requests |

## Round log

| Round | What was sent | Time | Input (uncached / cache read) | Output (thinking) | Stop | Result |
|---|---|---|---|---|---|---|
| 1 | The prompt, as one user message | 738.1 s | 652 / 192 | 64,000 (64,000) | `max_tokens` | All 64k tokens spent on thinking (a detailed design plan); no HTML produced. |
| 2 | "Hit max_tokens while still thinking, no HTML produced; stop planning and reply with only the complete HTML document." | 539.0 s | 3 / 64,900 | 64,000 (55,970) | `max_tokens` | 21,230 chars of HTML, cut off mid-function. *(A first send of this round was lost to a network connection reset mid-stream and re-sent unchanged; its partial output was not captured.)* |
| 3 | "Cut off at max_tokens; here are the last 300 characters; continue from exactly the next character, no repetition." | 225.6 s | 61,328 / 67,784 | 39,181 (8,967) | `end_turn` | The remaining 71,454 chars, ending `</html>`. Joined file: 92,684 bytes. |
| 4 | Test report: SyntaxError (`genPop` declared twice), and in a throwaway test copy a runtime TypeError in `dripEvent` (`B.drip` undefined). Asked for FIND/REPLACE edits. | 199.4 s | 369 / 168,292 | 23,989 (21,104) | `end_turn` | 23 edits: renamed the generator one-shot to `genCough`, guarded drip scheduling until audio is ready, plus extra fixes it found (generator/power-cut state handling, fade-in, sleep timer, promise handling on resume/suspend). All applied cleanly; page loads with no errors. |
| 5 | Test report: TypeError in `genStart` (`e.gain.setValueAtTime` where `e` is already an AudioParam) when the generator restarts, and the canvas pixel-font label being garbled ("RAIN 100%" drawn as "P4ID 1007"). | 98.2 s | 388 / 192,648 | 12,453 (11,441) | `end_turn` | 3 edits: fixed the AudioParam call and added a new 3×5 pixel font with a fixed glyph decoder. All applied cleanly. |

The full raw output of every round (thinking, text, usage and the raw SSE events) is in [`response.json`](response.json).

## Browser check (headless Chromium, Pixel 7 emulation)

- Start screen → tap **Begin** → scene runs. Tapped and dragged on scene objects, opened the Controls panel (Mix / Scene / Sleep tabs).
- All four presets (Drizzle at Dawn, Rainy Season Downpour, 3am Storm, Light Just Came Back) apply and update the share link, e.g. `#v=72,90,30,8,60,85,0&o=1111110&m=80&d=1.5&l=1`.
- Sleep timer (15 min) starts and shows a countdown; the mix is saved to `localStorage` (`cityrain.mix.v1`).
- **Console:** 0 errors, 0 warnings after round 5. A 60-second idle run stayed clean.
- **Network:** no requests other than the page itself.
- **Layout:** no page scroll at 412×839 (document height = viewport height).
- **Perf:** about 60 fps with a 10 MB JS heap in headless software rendering. This is an indication only, not a measurement on a real mid-range Android phone.
- **Not verified here:** what the audio actually sounds like (a headless browser can't listen), multi-hour stability, the reduced-motion behaviour, and a full Lagos power-cut cycle (only part of one ran during the test).

Screenshots: [`screenshot.png`](screenshot.png) (in-app, dragging on the rain layer) and [`screenshot-start.png`](screenshot-start.png) (start screen).

## Demo video

[`demo.mp4`](demo.mp4): 58 s, 1920×1080 (16:9 landscape), 30 fps, H.264 + AAC stereo, 16.9 MB.

The video was recorded from the final `index.html` in headless Chromium, emulating a 720×405 landscape touch screen at 2.67× pixel density. The picture is the browser's own screencast. The sound is the app's live Web Audio output, captured by a recording hook added in the test harness only (the app file is unchanged), with no music or edits added. There were no page errors during the recording.

| Time | What happens |
|---|---|
| 0:00 | Start screen |
| 0:04 | Tap to begin; sound fades in |
| 0:11 | Drag up on the sky to bring the rain to 100% |
| 0:18 | Controls → Scene → **3am Storm** |
| 0:35 | **Light Just Came Back**: streetlights on, generator off |
| 0:49 | **Rainy Season Downpour** |

The lightning is random, so the takes vary: this one has a flash at about 0:30, during 3am Storm.
