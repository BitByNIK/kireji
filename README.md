# Kireji

Edit videos by talking to an AI agent. It cuts, animates and exports with free tools on your computer, and you approve every step.

![A calm terminal chat freezes, bursts into blocks, and becomes a dancing pixel Santa](docs/images/terminal-christmas.gif)

*Part of a 30-second video made with Kireji.*

In Japanese haiku, a *kireji* (kee-reh-jee) is a "cutting word", which marks a cut or pause in the poem.

## How it works

1. **You give a clip or an idea.** Your agent writes a short plan.
2. **You approve the plan.** The agent works through it and stops for your approval along the way.
3. **You review the video.** Cuts are separate clips in DaVinci Resolve, so you can still change everything by hand.

It uses [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) for editing, [HyperFrames](https://github.com/heygen-com/hyperframes) for animation, [whisper.cpp](https://github.com/ggml-org/whisper.cpp) for turning speech into text, and [FFmpeg](https://ffmpeg.org).

## What works today

Kireji is new, so some parts haven't been tried yet.

| | Status |
|---|---|
| Motion videos, from idea to export | Tested, two videos made |
| Cutting talking footage by its words | Not tested |
| Learning a style from a video | Not tested |
| Color and captions | Not tested |
| Thumbnail ideas and designs | Not tested |
| Finding free sound effects and music | Not tested |
| Mac with Apple Silicon | Tested |
| Windows and Linux | Not tested |
| Claude desktop app | Tested |
| Other AI agents | Not tested |

## Setup

- [Mac](docs/setup-mac.md)
- [Windows](docs/setup-windows.md) (not tested yet)
- [Linux](docs/setup-linux.md) (not tested yet, and the free Resolve has limits there)

Use the free DaVinci Resolve 21.0.4. **Don't update to 21.1 or newer**, because it removes the Python scripting Kireji needs.

## Make your first video

Start your agent in this folder. Use a short clip of someone talking, ideally with a mistake in it.

1. Say: "Edit this video: /path/to/clip.mov"
2. Read the plan and approve it or change it.
3. Read the list of cuts. Ask for anything you want back.
4. Watch the result in Resolve and give changes with times, like "0:42 cut is too early".

No clip? Say: "Make a 15-second motion video about ..."

## More

- [Using Kireji](docs/using-kireji.md): types of video, your footage, files, styles, sound and thumbnails
- [Problems and fixes](docs/problems.md)
- [Using another agent](docs/other-agents.md)

## Privacy

Transcription, editing and rendering run on your computer. The AI agent usually runs online, so transcript text and any video frames it looks at are sent to the company that runs its model. HyperFrames also collects usage data unless you turn it off with `npx hyperframes telemetry disable`. Your footage, transcripts and exports are ignored by git.

## Credits

Kireji relies on the tools above, and on [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) by Samuel Gursky, [motion-skills](https://github.com/iart-ai/motion-skills) by iart.ai, [youtuber-skills](https://github.com/ravsau/youtuber-skills) by ravsau and [yt-dlp](https://github.com/yt-dlp/yt-dlp). Each has its own license. Kireji is not affiliated with any of them.

## License

[MIT](LICENSE) © 2026 Nikhil Gupta
