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

- Type: <from the table below, or your own words>
- For: <where it will be posted>
- Shape and size: <such as 16:9, 1920×1080 or 9:16, 1080×1920>
- Frame rate: <match the footage, or choose one if there is none>
- Length: <target, or "as long as it needs">
- Style: <none, or a name or description>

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
| Time | File | Why | Source |
|---|---|---|---|
```

Copy clips with `cp -cn`. On the same Mac drive this takes almost no extra space, and it never overwrites a file. For clips on another drive, use `cp -n` and check that there is enough space first.

Choose the shape and size from where it will be posted. If that isn't clear, ask. Never assume YouTube or a wide video. If the user wants more than one shape, list each version and lay it out for its own shape, rather than only cropping it.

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
| Short, reel or clip filmed as one | cut by words or by picture, captions, sound |
| Vlog or montage | cut by words, by picture or both, grade, sound |

These are starting points, not a full list. Any type or genre is fine. Drop, add or combine steps to suit the video. Add a thumbnail step only if the user wants one.

## 2. Files

Create a folder only when it is needed.

| Path | Contents |
|---|---|
| `raw/` | Copies of the clips |
| `audio/` | Voiceover, music and effects from the user |
| `reference/` | Style examples, only for study. Never put them in the video |
| `transcript/` | Extracted audio and word timings |
| `cuts.txt` | Approved keep and drop list |
| `graphics/` | HyperFrames project |
| `graphics/renders/` | `<name>-hyperframes.mp4`, or `.mov` when it needs a transparent background |
| `thumbnail/` | Thumbnail drafts and the final one |
| `exports/` | Final videos only, `<name>.mp4` |

## 3. Style

A style applies to this video only. Never make one the default unless the user asks.

- **None:** simple, clean text.
- **Named frame:** copy its `FRAME.md` from `.agents/skills/hyperframes/assets/frame-presets/<name>/` to `graphics/frame.md`.
- **Catalog piece:** `npx hyperframes add <name>`, after the user approves the download.
- **Description or reference:** write the colors, fonts, spacing and movement into `graphics/frame.md`. Borrow the look, not logos, characters or artwork. Ask what they like about it, since screenshots don't show movement.
- **Not sure:** suggest two or three that fit the video.

**Movement:** use `motion-art-direction` to choose how things move. A video can have more than one movement style. Keep each part consistent, change only for a reason such as a new scene or mood, and keep something shared, like the colors, font or sound. This replaces that skill's rule of one style per project. List the style of each part in `plan.md`.

Show one sample frame before making the rest.

### Learn a style from a video

1. Use a file from the user, or a link they ask you to download. YouTube's terms don't allow most downloads, so say that once and let them decide. For a link, run this from the video's folder:

   ```bash
   ../../.tools/venv/bin/yt-dlp --js-runtimes node --no-playlist --no-overwrites -P reference "LINK"
   ```

2. Study it with `ffprobe`, `ffmpeg` and still frames: shot lengths, transitions, colors, text size and placement, captions, movement, speaking pace and loudness. Look at several frames in a row to see movement.
3. Write it in `graphics/frame.md`. Keep what you measured apart from what you guessed.
4. Use the style with new content. Never reuse the footage, music, artwork, logos, characters or words.

## 4. Do the steps

- **Cut by words:** use `rough-cut`.
- **Graphics and captions:** use `hyperframes`. Render overlays with `--format mov` and place them on a track above the footage.
- **Ready-made pieces:** before building a title, transition, chart or effect by hand, search with `hyperframes-registry`. List what you want to add and get the user's approval before downloading.
- **Music, sound effects, icons and logos:** use `media-use`, with free options only. Ask before signing in to anything. Write each file's source and license in `notes.md`. For sound, also follow the rules below.
- **Thumbnail:** follow the steps below.
- **Color, cutting by picture and reframing:** we have no skill for these yet. Say what you will do, try it on a small part, show it, then continue. Record what worked in `notes.md`, so it can become a skill.

Before changing an approved timeline, duplicate it as a backup. If the cut changes after graphics or sound were added, recheck their timing. Tick each step in `plan.md` when the user accepts it.

### Sound

- Give each effect a visible cause, such as a click, a cut or something landing. Use few, and vary repeated ones.
- Describe music by feeling, speed and where it changes, such as "calm and sparse, opens up at the reveal".
- Keep music well below speech. Use silence on purpose.
- Use the user's music first, then a free track they approve. YouTube's Audio Library is one place they can download from. Write music in code only if they want that style.
- Give the user any credits to paste into the video's description.
- Measure the levels, then ask the user to listen before export. You can't hear the result.

### Thumbnail

1. Use `youtube-packaging` for five title and thumbnail ideas, based on the plan, the words and the best frames. Skip its image prompts.
2. Show the ideas in words and **stop until the user picks**.
3. Make the ones they pick with `hyperframes`, as stills in the shape the app uses: usually wide for YouTube videos, and a vertical cover for Shorts, Reels and TikTok. Check the app's current size. Save them in `thumbnail/`.
4. View each as small as people will see it in that app, beside others like it. Fix what isn't clear, then let the user choose.

What makes a good one:

- Start from something specific to this video: an object, a moment, a line or a result. If the design would suit another video just as well, try another idea.
- Build it around one idea that is clear at a glance. Add text only if it helps, usually four words or fewer, and don't repeat the title.
- Use real frames, screenshots or photos when the video has a strong one. Otherwise, draw the idea in the video's own style.
- Choose the colors, font and layout for a reason you can explain in one sentence.
- Promise only what the video delivers.
- Keep important parts away from anything the app puts on top or crops, such as the video length on YouTube.

## 5. Review and export

Ask the user to watch the whole video and give changes with times. Make only those changes. Export when they say it is done, without overwriting an earlier file, then use `final-check`.
