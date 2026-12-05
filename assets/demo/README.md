# Arrowlogy — real product screenshots

Every image here was captured from the **actual Arrowlogy web app running locally**
(`next dev` on `http://localhost:3000` at commit `92094e4`), driven by a real Playwright
browser at a **1600×1000 viewport with `deviceScaleFactor: 2`**, so every PNG is
**3200×2000 device pixels**. Nothing is a mock-up, nothing was retouched, no UI was
invented, and no image was composited from parts.

## Transcripts are real, not placeholders

The captions are genuine output from the app's own local speech-to-text
(`whisper-cli`, GGML `ggml-base.en.bin`, `WHISPER_LANGUAGE=en`), not placeholder text.
Evidence recorded by the pipeline itself:

- `CaptionTrack.transcriptionSource = "whisper"` for the demo project.
- Job metadata contains `"transcription": {"provider": "whisper-cli", "isPlaceholder": false, …}`.
- The exported SRT carries the actual spoken words, e.g.
  `00:00:00,000 --> 00:00:04,260` — *"and that is the finished edit, ready to export with clean burned in captions."*
  which is word-for-word the `say` narration embedded in the source clip.

The demo footage is short clips generated with ffmpeg (animated gradient + moving test
pattern) carrying real spoken audio generated with macOS `say`, so transcription had
real speech to work on.

## Account state used for capture

The demo account (`demo-creator@example.com`) was on the **pro** plan, set via the
`User.plan` column — one of the two documented owner-granted ways to get pro
(see `src/lib/plan/plan.ts`). This is stated because it is visible in shot 08: the quota
card reads "Pro plan" and 300 included minutes rather than the free tier's 30.

Reason: this machine's Homebrew `ffmpeg` has no `drawtext`, so the free-tier watermark PNG
cannot be generated, and the free export path fails on a real `-vf` graph error
(`overlay` cannot live in a single-input simple filtergraph). The pro plan has no
watermark, so exports succeed. No paid plan, API key or external service was used.

## Files

| File | What it shows | Exact state at capture |
| --- | --- | --- |
| `01-upload.png` | Project page: a clip chosen and the mandatory content-policy box ticked, "Upload and start export" enabled. | `/projects/cmx918u1g000fit9kxl78gsk1`, `clip1.mp4` selected, before submitting. |
| `02-captions.png` | A finished job: all five pipeline steps complete, `export ready`, and real downloadable artifacts (captioned MP4, SRT, WebVTT, cue JSON) plus the 24-hour deletion notice. | `/jobs/cmx91hu9r002nit9kd9l76uiv`, status `completed`. |
| `03-editor.png` | The caption editor: video preview with the caption drawn over the picture, the cue list, timing controls, and the style presets. | `/projects/…/edit`, top of page, 1 cue from real transcription. |
| `04-timeline.png` | The timeline: **2 clips**, a **Crossfade** join, and the total duration **00:11.300** (11.800 s of footage with the 0.5 s overlap removed), with per-clip gain/fade controls. | `/projects/…/edit`, TIMELINE section scrolled into view. |
| `05-style.png` | The same caption after switching the preset to **Boxed** — the preview visibly changes (boxed background), proving the style control is live. | Same editor, `Boxed` preset clicked, saved automatically. |
| `06-export.png` | The export result: "Soft-subtitle export downloaded." with the export and SRT/ASS download controls. | Editor export panel after a real soft-subtitle MP4 export completed (the browser received the file). |
| `07-renders.png` | The **/renders** page after a batch: status counters, the quota card, and finished renders ready to download with their expiry. | `/renders`, after batch renders completed. |
| `08-usage.png` | The **usage / quota** surface on the account page: minutes used against the monthly allowance, with the plan and reset date. | `/account`, top of page; **1 / 300 min** (110 s rendered, floored to whole minutes). |
| `arrowlogy-editor-demo.mp4` | Screen recording of the real flow: project → choose a file → upload → pipeline runs → editor with captions → nudge a cue → change style → export. | Playwright `recordVideo` at 1600×1000, 25 fps, trimmed of dead air and sped up ~2.5× to 38 s. No audio. |

All captions in these shots come from the real speech-to-text pipeline
(`STT_PROVIDER=whisper-cli`), not from the app's placeholder generator. No UI was invented
or mocked up — everything shown is the app as it actually renders in a local dev browser.

## Verification

- **Transcription provider:** `whisper-cli` with the `ggml-base.en` model — confirmed in
  the job's `CaptionTrack` and the `provider`/`isPlaceholder` fields in the pipeline metadata.
- **Export:** the soft-subtitle MP4 downloads directly from the running app.
- **Renders / quota:** batch renders ran end-to-end (burn and soft modes both succeed) and
  increment the usage counter, reflected in shots 07–08.
- **Video:** captured with Playwright's `recordVideo` against the same real app, then
  trimmed/speed-adjusted with `ffmpeg`. No audio track (the app itself is silent).
