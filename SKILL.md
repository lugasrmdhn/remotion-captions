---
name: remotion-captions
description: Transcribing, displaying and animating captions
version: 4.0.548
---

> **RULING LUGAS — 6 Dec 2026 08:29 WIB:** flexible use approved by lugas. (Channel videos still render subtitles burned-in via the ffmpeg house pipeline; this skill serves Remotion/toon projects.)

## House adaptation — how lugas works

- Transcription on this VM: `transcribe-captions.md` assumes a GPU (whisper-webgpu) — this VM has NO GPU, so that path fails. Transcribe locally with faster-whisper in `~/workspace/whisper-venv` (feed audio as numpy arrays via the `wave` module; `soundfile` is not installed there), then convert the segments to the Remotion `Caption` JSON shape this skill requires.
- Channel videos (DoyanBelajar, BlockTruth, Paloetive) do NOT use this skill for subtitles — they burn subtitles in via the channel PATEN pipeline (see the ruling above). This skill serves Remotion/toon projects.
- After captions are placed, verify timing against the final render's actual audio, not the source script: spot-check the first, middle and last caption pages on the rendered file.

All captions must be processed in JSON. The captions must use the [`Caption`](https://www.remotion.dev/docs/captions/caption.md) type which is the following:

```ts
import type { Caption } from "@remotion/captions";
```

This is the definition:

```ts
type Caption = {
  text: string;
  startMs: number;
  endMs: number;
  timestampMs: number | null;
  confidence: number | null;
  pageBreakAfter?: boolean;
};
```

## Generating captions

To transcribe video and audio files to generate captions, load the [transcribe-captions.md](transcribe-captions.md) file for more instructions.

## Displaying captions

To display captions in your video, load the [display-captions.md](display-captions.md) file for more instructions.

## Importing captions

To import captions from a .srt file, load the [import-srt-captions.md](import-srt-captions.md) file for more instructions.

## Post-creation

After you're done, load this skill: Remotion Best Practices (`remotion-best-practices` skill)

If not already done, open the Remotion Studio, unless instructed otherwise.
