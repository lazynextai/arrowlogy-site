# Product screenshots

Every image here is a screenshot of the real Arrowlogy app running locally, captured
with a headless browser at **1600x1000**. Nothing is a mock-up, and nothing has been
retouched.

The captions in these shots are genuine output from the project's own speech-to-text
(`whisper-cli`, GGML `ggml-base.en.bin`). The job metadata recorded
`provider: whisper-cli`, `isPlaceholder: false`, and the cue text matches the
voice-over word for word.

| File | What it shows |
| --- | --- |
| `01-upload.png` | Upload screen as a **free** account: a file chosen, the content-policy box ticked, ready to start. |
| `02-captions.png` | A finished job: captioned MP4, SRT, WebVTT and cue-timing downloads, plus the 24-hour deletion notice. |
| `03-editor.png` | The caption editor: video preview with the caption burned in, the cue list, and the style controls. |
| `04-timeline.png` | The timeline with **two clips** (8.32 s and 7.665 s, 15.985 s total) and a **crossfade** join, with per-clip gain and audio fades. |
| `05-style.png` | The same caption after switching to the **Boxed** preset, so the preview visibly changes. The small Arrowlogy mark is the free-tier watermark. |
| `07-renders.png` | The Renders page after a batch: two finished renders (burned-in and soft subtitles) ready to download. |
| `08-usage.png` | The account page for a free user: **0 / 30** monthly render minutes, with the watermark explained. |

## Notes for the owner

- These were taken against a local dev database. The accounts (`Demo Creator`, `Ana Ruiz`)
  are test accounts that exist only on this machine.
- The free-tier shots are from a genuinely free account, not a Pro one switched to look free.
- Fonts, colours and layout are the real app's; the only difference from a deployed
  instance is the `localhost` URL, which is not visible in the crops.
- `07-renders.png` and `08-usage.png` are staged but not yet placed on the marketing
  page; they are ready if the page wants a batch-rendering or pricing illustration.
