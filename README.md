# Oviya · ஓவியா — *Speak it into existence*

A voice-first, dual-sensory storytelling canvas. Spoken thoughts become ink-to-watercolor art, bridge subtitles and ambient sound.
Built for the Scaler × Wispr Flow Hackathon, *India Runs on Voice* (theme: Inclusive Education).

## Run

```bash
docker compose up
```

Open <http://localhost:3000>. No `.env` file or API key is needed. After pulling new code, run `docker compose up --build`.

Local development (Node 20+): `npm ci && npm run dev`. Tests: `npm test`. Production build: `npm run build`.

**Demo login:** `demo@oviya.in` / `oviya2026`, or click **Instant Demo Access**. The login is a prototype gate: any non-empty email and password work, and the password is never stored.

## Speaking to Oviya

| Input | How | Network |
|---|---|---|
| Wispr Flow | Keep the speech capsule focused and dictate. It submits after 1.5 s of silence, or on Enter. | Needs internet |
| Mic button | Browser Web Speech API (Chrome or Edge) | Chrome sends audio to an online service |
| Typing | Type in the capsule | Works offline |
| Demo story chips | One click per turn | Works offline |

Opening the app and turning on the mic or audio takes a click. After that, turns and commands work by voice.

## Live test: "Captain Samosa & The Disco Octopus"

Say these, or click the demo chips in order.

1. **Speaker 1:** "Um, so Captain Samosa is zooming over a purple mango juice lake, wearing tiny roller skates... no wait, make them rocket boots!"
   → fillers and the correction are resolved; rocket boots are drawn, with a Tamil subtitle.
2. Say "speaker two". **Speaker 2:** "Appo oru disco octopus dholak adichuttu, umbrella pidichuttu vandhuchu"
   → Tanglish to English; the octopus holds a dholak and an umbrella.
3. **Speaker 1:** "Aur phir aasman mein cotton candy sheep, aur gulab jamun ki baarish hone lagi!"
   → Hinglish to English; sheep and a gulab jamun rain.
4. **Speaker 2:** "Captain Samosa sneezes green chilli confetti, and a guitar fly comes down in a parachute"
   → the same samosa stays; confetti and a parachuting guitar fly join.
5. "Oviya, undo the umbrella, make it a giant banana leaf instead" → only the umbrella changes.
6. "Oviya, undo" → removes the newest item (the banana leaf).

Turn on **Narrator** to hear lines read aloud. Voices (including Tamil and Hindi) depend on what the device has installed.

### Voice commands
`undo` · `nahi usko hatao` · `remove the X` · `replace X with Y` · `clear canvas` · `speaker one/two` · `narrator on/off` · `new storyboard` · `download card` · `yes` / `no` (after "Did you say…?")

## How it works

```
speech → safety filter → low-confidence check → filler & self-correction cleanup
       → intent (story / undo / replace / remove / clear) → scene update
       → SVG stroke animation + watercolor filters + Web Audio + TTS
```

| Path | Role |
|---|---|
| `lib/oviyaEngine.ts` | Offline parser, commands, layout, scene memory |
| `lib/library.ts` | Hand-built SVG entities and the procedural generator for unknown nouns |
| `lib/bridge.ts` | Offline phrasebook and keyword bridge |
| `lib/safetyFilter.ts` | Moderation |
| `lib/soundscape.ts` | Synthesised rain, wind, water, chimes, birds, dholak |
| `lib/llm.ts`, `app/api/imagine` | Optional LLM assist |
| `components/` | Landing page and studio |

Each entity carries `id, label, svg_path (LLM shapes only), fill_palette, motion_type, ambient_mood, subtitle_en, safety_flag`. Library art is looked up by `kind`. `subtitle_en` holds the source line for the entity.

## Optional LLM assist

Copy `.env.example` to `.env` and set `LLM_API_KEY`. Keys starting with `sk-` use OpenAI; others use Gemini. `LLM_MODEL` overrides the model. The server adds free-form translation, outlines for unknown nouns and a second safety flag. If a call fails or times out, the offline engine carries on. Responses are not streamed.

## Safety

The filter runs on raw input before anything is drawn or saved. Slurs, sexual content and graphic violence add a strike; the third locks the mic and capsule. Ambiguous words ask for rephrasing without a strike. Possible self-harm is never drawn and **never penalised**: Oviya asks the user to tell someone they trust and shows Tele-MANAS (14416).

For demo testing, reset the lock under **My Storyboards**.

## Known limitations

- Offline translation is a phrasebook. Other sentences get a bridge labelled **keywords** that lists recognised nouns. Free translation needs an LLM key.
- Offline understanding covers English, Hindi, Tamil, Hinglish and Tanglish keywords. The mic menu offers more Indian languages, but their nouns are not in the offline dictionary.
- The 85% confidence check applies to the mic button, using the browser's score for the whole phrase. Browsers that report no score skip it. There is no separate noise detector, and dictated text carries no score.
- The safety filter uses word patterns. It will miss some things and is not a substitute for adult supervision. The strike lock is stored in the browser and can be cleared there.
- Storyboards live in `localStorage` on one device.
- "Offline" means the running app needs no internet for typed or demo input. The first Docker build downloads the base image and packages.
