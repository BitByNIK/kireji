# Kireji

Edit videos with an AI agent on your Mac: cut by words, animate and export with the free DaVinci Resolve, HyperFrames, FFmpeg and whisper.cpp. You approve every step.

In Japanese haiku, a *kireji* (kee-reh-jee) is a "cutting word", which marks a cut or pause in the poem.

**Status: early.** One motion-only video has been made with these tools. Cutting real footage is not tested yet, and color, sound and export do not have their own skills.

## How it works

You give your agent a clip or an idea. It writes a short plan and, once you agree, works through the steps and stops for your approval. Cuts are built as separate clips in Resolve, so you can still adjust everything by hand.

| Type | Steps between the plan and your review |
|---|---|
| Motion only | Graphics → Sound |
| Talking | Cut by words → Grade → Sound |
| Talking + motion | Cut by words → Grade → Graphics → Sound |
| Screen recording | Cut by words → Graphics → Sound |
| Voiceover + visuals | Cut by words → Graphics or footage → Sound |
| Footage + music | Choose music → Cut by picture → Grade → Sound |
| Short from a long video | Cut by words → Reframe → Captions → Sound |

## What you need

- A Mac with Apple Silicon
- [Homebrew](https://brew.sh)
- An AI coding agent that can run commands and use MCP tools. Only [Claude Code](https://code.claude.com/docs) has been tried so far.
- DaVinci Resolve, the free version. Use 21.0.4, which this was set up with. **Don't update to 21.1 or newer**, because it removes the Python scripting this setup needs. Motion-only videos don't need Resolve.
- About 5 GB of free space, plus room for your footage

## Setup

Download this repository, open a terminal in its folder, and run these in order. Python, the connector, the speech model and HyperFrames stay inside this folder. Step 5 also adds a few small files outside it, listed there.

### 1. Tools

```bash
brew install uv ffmpeg whisper-cpp node
```

### 2. HyperFrames, which makes the animations

```bash
npm install
```

```bash
npx skills add heygen-com/hyperframes --skill hyperframes hyperframes-cli
```

Check that it works, and turn off its usage data if you like:

```bash
npx hyperframes doctor
```

```bash
npx hyperframes telemetry disable
```

### 3. Speech model (about 1.6 GB)

```bash
curl -L --fail --create-dirs -o models/ggml-large-v3-turbo.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo.bin
```

### 4. Python, only for this project

The Resolve connector and the bridge in step 5 both use this Python.

```bash
UV_PYTHON_INSTALL_DIR="$PWD/.tools/python" uv python install 3.12 --no-bin
```

### 5. Resolve connection

This uses [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp). Download the latest version:

```bash
git clone https://github.com/samuelgursky/davinci-resolve-mcp.git .tools/resolve-mcp
```

Run the installer from this project's main folder. It makes its own Python environment in `.tools/resolve-mcp/venv`, so you don't need to create one. Say yes when it asks, then choose your agent:

```bash
.tools/python/cpython-3.12-macos-aarch64-none/bin/python3 .tools/resolve-mcp/install.py
```

The installer adds the connection to your agent's settings. Where depends on the agent you choose:

| Agent | Settings file | Works in |
|---|---|---|
| Claude Desktop, including its Code tab | `~/Library/Application Support/Claude/claude_desktop_config.json` | The whole app |
| Claude Code in a terminal | `.mcp.json` in this folder | This project only |

For other agents, see the connector's [install guide](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/install.md#supported-mcp-clients). The settings contain paths on your Mac, so `.mcp.json` isn't shared on GitHub. Restart your agent afterwards.

Install the bridge, a small script that runs inside Resolve and lets your agent reach it:

```bash
.tools/resolve-mcp/venv/bin/python .tools/resolve-mcp/scripts/install_resolve_bridge.py
```

This adds files outside this folder: the script in Resolve's own scripts folder, and its settings in `~/.config/davinci-resolve-mcp/`.

### 6. Open Resolve and check

Quit Resolve, then open it with the project's Python:

```bash
open --env PYTHON3HOME="$PWD/.tools/python/cpython-3.12-macos-aarch64-none" -a "DaVinci Resolve"
```

Open a project and choose **Workspace → Scripts → resolve_bridge** from the menu. To check that the bridge is running, use this command. It should show a line of output:

```bash
lsof -nP -iTCP:49632 -sTCP:LISTEN
```

Do step 6 each time you edit. Then start your agent in this folder and ask:

> Which Resolve version and project do I have open? Only read, don't change anything.

## Make your first video

Use a short clip of someone talking, ideally with a mistake in it.

1. Say: "Edit this video: /path/to/clip.mov"
2. Read the plan and approve it or change it.
3. Read the list of cuts. Ask for anything you want back.
4. Watch the result in Resolve and give changes with times, like "0:42 cut is too early".

To do only one part, say "Make a rough cut of ..." or "Run a final check on ...".

## Where files go

Each video has its own folder in `projects/`:

| Item | What it is |
|---|---|
| `plan.md` | What we are making, and progress |
| `raw/` | Copies of your clips |
| `cuts.txt` | What to keep and drop |
| `exports/` | Finished videos |
| `notes.md` | What was learned |

Other folders appear when a video needs them. Resolve links to these files, so don't move or rename them during an edit.

### Your footage

Keep your original clips outside this project, for example in `~/Movies/Footage/`, and back them up. Give your agent the path, and it copies the clip into the video's `raw/` folder. Edits use that copy.

Footage is not uploaded to GitHub, so this project is not a backup.

## Styles

A style is chosen for each video, and you don't need one. You can give your agent:

- a name from the [HyperFrames frames](https://hyperframes.studio/design) (overall looks) or [catalog](https://hyperframes.heygen.com/catalog) (captions, transitions, effects)
- a description, like "dark, minimal, big white text"
- screenshots, a website or a video file you like

## Names it gets wrong

Create `names.txt` in the main folder with one fix per line, like `cloud code => Claude Code`. It is not shared.

## Problems

| Problem | Try |
|---|---|
| The agent can't reach Resolve | Repeat setup step 6, then restart the agent |
| `resolve_bridge` is not in the Scripts menu | Quit Resolve and open it with the command in step 6 |
| `whisper-cpp` is not found | The command is called `whisper-cli` |
| HyperFrames wants to download Chrome | Allow it, or ask your agent to use the Chrome you have |

## Using another agent

| File | Purpose |
|---|---|
| `AGENTS.md` | The rules, for any agent |
| `.agents/skills/` | The skills, for any agent |
| `CLAUDE.md`, `.claude/skills/` | Point Claude Code to the two above |

Make changes in `AGENTS.md` and `.agents/skills/` only. If your agent doesn't find the skills, ask it to read `.agents/skills/edit-video/SKILL.md`.

## Privacy

Transcription, editing and rendering run on your Mac. The AI agent usually does not: transcript text and any video frames it looks at are sent to the company that runs its model. HyperFrames also collects usage data unless you turned it off in step 2. Your footage, transcripts and exports are ignored by git.

## Help

Found a problem or have a question? Open an issue on this project's GitHub page. Say what you asked your agent to do and what happened.

## Credits

Kireji relies on these projects. Each has its own license.

- [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) by Blackmagic Design
- [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) by Samuel Gursky
- [HyperFrames](https://github.com/heygen-com/hyperframes) by HeyGen
- [FFmpeg](https://ffmpeg.org)
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp)

Kireji is not affiliated with any of them.

## License

[MIT](LICENSE) © 2026 Nikhil Gupta
