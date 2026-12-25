---
name: edit-video
description: Plans and runs a video edit from clip or idea to finished file, with approvals. Use when the user asks to edit or make a video, continue an edit, or choose a video type or style.
---

# Edit a video

## 1. Plan

If the video's folder exists, read `plan.md` and `notes.md` and continue from the first unfinished step.

Otherwise ask only for what is missing: the clip or idea, where it will be posted, and a style if they have one. Create `projects/YYYY-MM-DD-short-name/`, copy clips into `raw/`, and write `plan.md`:

```markdown
# <Video name>

- Type: talking + motion
- For: YouTube, 16:9
- Length: about 3 minutes
- Style: none

## Steps
- [ ] Cut by words
- [ ] Graphics
- [ ] Sound
- [ ] Review
- [ ] Export

## Graphics
| Time | What | Why |
|---|---|---|

## Sounds
| Time | File | Why |
|---|---|---|
```

Copy clips with `cp -cn`. On the same Mac drive this takes almost no extra space, and it never overwrites a file. For clips on another drive, use `cp -n` and check that there is enough space first.

**Stop until the user approves the plan.** Fill in graphics and sounds after the cut is final, and get those approved too.

| Type | Steps before review and export |
|---|---|
| Motion only | graphics, sound |
| Talking | cut by words, grade, sound |
| Talking + motion | cut by words, grade, graphics, sound |
| Screen recording | cut by words, graphics, sound |
| Voiceover + visuals | cut by words (the voiceover), graphics or footage, sound |
| Footage + music | choose music, cut by picture, grade, sound |
| Short from a long video | cut by words, reframe, captions, sound |

These are starting points. Drop or add steps to suit the video.

## 2. Files

Create a folder only when it is needed.

| Path | Contents |
|---|---|
| `raw/` | Copies of the clips |
| `audio/` | Voiceover, music and effects from the user |
| `reference/` | Style examples from the user |
| `transcript/` | Extracted audio and word timings |
| `cuts.txt` | Approved keep and drop list |
| `graphics/` | HyperFrames project |
| `graphics/renders/` | `<name>-hyperframes.mp4`, or `.mov` when it needs a transparent background |
| `exports/` | Final videos only, `<name>.mp4` |

## 3. Style

A style applies to this video only. Never make one the default unless the user asks.

- **None:** simple, clean text.
- **Named frame:** copy its `FRAME.md` from `.agents/skills/hyperframes/assets/frame-presets/<name>/` to `graphics/frame.md`.
- **Catalog piece:** `npx hyperframes add <name>`, after the user approves the download.
- **Description or reference:** write the colors, fonts, spacing and movement into `graphics/frame.md`. Borrow the look, not logos, characters or artwork. Ask what they like about it, since screenshots don't show movement.
- **Not sure:** suggest two or three that fit the video.

Show one sample frame before making the rest.

## 4. Do the steps

- **Cut by words:** use `rough-cut`.
- **Graphics and captions:** use `hyperframes`. Render overlays with `--format mov` and place them on a track above the footage.
- **Everything else:** no skill exists yet. Say what you will do, try it on a small part, show it, then continue. Record what worked in `notes.md`, so it can become a skill.

Before changing an approved timeline, duplicate it as a backup. If the cut changes after graphics or sound were added, recheck their timing. Tick each step in `plan.md` when the user accepts it.

## 5. Review and export

Ask the user to watch the whole video and give changes with times. Make only those changes. Export when they say it is done, without overwriting an earlier file, then use `final-check`.
