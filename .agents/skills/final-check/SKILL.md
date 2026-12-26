---
name: final-check
description: Check a finished video before it is shared - size, frame rate, length, sound, loudness, frozen or black stretches. Use when the user asks to check, verify or QA an exported or rendered video.
---

# Final check

Report only. Never change, re-encode or delete the video.

Ask which file if it was not given. Final videos are in the video's `exports/` folder.

## Checks

```bash
ffprobe -v error -show_entries format=duration:stream=codec_type,codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 VIDEO
```

- Size, shape and frame rate match `plan.md`. If there is no plan, ask where it will be posted.
- There is a video stream and, unless it should be silent, an audio stream.
- Length matches the timeline or the approved `cuts.txt`, and suits where it will be posted.

```bash
ffmpeg -hide_banner -nostats -i VIDEO -vn -af ebur128=peak=true -f null -
```

- Loudness: about -14 LUFS is a common guide for online video, not a rule. If where it will be posted has its own target, use that.
- True peak: flag anything above -1 dBTP.

```bash
ffmpeg -hide_banner -nostats -i VIDEO -an -vf "freezedetect=n=-60dB:d=2,blackdetect=d=0.5" -f null -
```

- List frozen or black stretches with their times. Titles that hold still on purpose are fine.

## Report

One line per check: OK, or what is wrong and where. Explain it in plain words, such as "a bit quiet for where it will be posted", with the number after it. Suggest a fix, and wait for the user before doing anything.
