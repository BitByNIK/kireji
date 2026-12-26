---
name: rough-cut
description: Cuts talking footage or a voiceover by its words - transcribes locally, proposes what to keep, waits for approval, then builds a timeline in DaVinci Resolve. Use when the user asks for a rough cut, or to trim or remove mistakes, filler words or pauses.
---

# Rough cut

If the video has no `plan.md`, make one with the `edit-video` skill first. For a rough cut only, list just that step.

## 1. Inspect

Use `ffprobe` on each clip for frame rate, size, orientation, length and audio tracks. Phones often record a variable frame rate, which can push cuts out of sync. If so, ask before making a constant frame rate copy, and use that copy from then on.

## 2. Transcribe

Run from the video's folder, once per clip. `CLIP` is the file name without its ending:

```bash
ffmpeg -n -i raw/CLIP.mov -vn -ar 16000 -ac 1 -c:a pcm_s16le transcript/CLIP.wav
whisper-cli -m ../../models/ggml-large-v3-turbo.bin -f transcript/CLIP.wav -l auto -ml 1 -sow -ojf -of transcript/CLIP
```

`-ml 1 -sow` gives one word per entry. Set `-l` if the language is known. Reuse existing transcripts.

## 3. Propose cuts

Write `cuts.txt` in the order the pieces will play, with times in seconds from the start of that clip:

```
KEEP   C0412.mov   0.42   6.10  "text of the piece"
DROP   C0412.mov   6.10   9.85  "text"   # false start
KEEP?  C0413.mov   1.20   5.00  "text"   # unsure: say why
```

- Drop false starts, repeated takes, filler words and long pauses.
- Prefer the last clean, complete take.
- Keep pauses and reactions that help a point or joke land.
- Leave about 0.1 s around speech, without reaching into a dropped word. Pieces from the same clip must not overlap.
- Word timings can be wrong. Mark doubtful cuts `KEEP?`.
- Apply `names.txt` from the project root to the text shown here only. Leave the transcripts unchanged.

Read the kept lines together to check that they still make sense. Show the list with the length before and after, then **stop until the user approves it**. Every `KEEP?` must be settled first.

## 4. Build in Resolve

- Set the timeline frame rate to match the footage before adding clips.
- Create a new timeline and add each `KEEP` piece as its own clip, so every cut can still be adjusted. Never overwrite a timeline.

## 5. Check

- Compare the clip count, order and lengths on the timeline with `cuts.txt`.
- Check the sound level at each cut. If speech runs right up to a cut, the start or end of a word may be cut off.
- List doubtful cuts with their times, and ask the user to watch the timeline. Fix what they agree to.

Add what needed fixing to `notes.md`.
