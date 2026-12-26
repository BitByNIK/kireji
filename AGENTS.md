# Kireji

Video editing with DaVinci Resolve (`davinci-resolve` MCP), HyperFrames, FFmpeg and whisper.cpp. To make or continue a video, start with the `edit-video` skill.

Skills are in `.agents/skills/<name>/SKILL.md`. If they don't load on their own, read the one you need.

Commands in the skills are written for a Mac. On Windows or Linux, use the matching command and tell the user that it hasn't been tested there.

## Rules

- Say in plain words what a command does before running it, including checks. The user wants to follow along.
- Ask before installing, downloading, deleting or updating anything, and before changing files outside the current video's folder.
- Never change, move or delete original footage or anything in `raw/`. It may be the only copy. Copying clips in is fine.
- Don't build until the user approves `plan.md`. For videos cut by words, they must approve `cuts.txt` too. Choosing what stays is their decision.
- Use one Resolve project per video, and confirm which one before the first change. Other projects may hold finished work.
- Don't upload media or use paid services unless the user asks.
- Don't send HyperFrames usage notes or feedback unless the user agrees, even if its skills say to send them by default.

## Known problems

- This setup uses the free version of Resolve. Don't plan around paid features. If one is needed, say so and offer another way.
- Don't update Resolve. Version 21.1 removed the Python scripting this setup needs.
- Calling a Resolve tool while Resolve is closed may launch it without the Python setting it needs. Ask the user to open it and start the bridge, as in the last step of the setup page for their system, `docs/setup-*.md`.
- To turn speech into text, use `whisper-cli` with the speech model in `models/`. It is larger than the one `npx hyperframes transcribe` uses by default. The Homebrew package is called `whisper-cpp`, but the command is `whisper-cli`.
- To avoid a Chrome download, set `HYPERFRAMES_BROWSER_PATH` to the installed Chrome.
- Export with the "H.264 Master" preset. Resolve rejects the quality label "Best".
- A script can't set the project's playback frame rate. Ask the user to set it in Project Settings before any clips are added, then read it back. The wrong rate plays in slow motion.
- The Resolve connector can't export into a video's `exports/` folder. Export to a temporary folder and copy the file in with `cp -n`. Check with `cmp` that the two files are identical, then delete the temporary one without asking. If they differ, keep both and tell the user.

Add a problem here only if it would affect other videos. Otherwise use that video's `notes.md`.
