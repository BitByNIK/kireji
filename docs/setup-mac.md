# Set up on a Mac

**Tested** on Apple Silicon with DaVinci Resolve 21.0.4 (free) and Claude.

## What you need

- A Mac with Apple Silicon
- [Homebrew](https://brew.sh)
- An AI agent that can run commands and use MCP tools, such as [Claude Code](https://code.claude.com/docs)
- DaVinci Resolve 21.0.4, the free version. **Don't update to 21.1 or newer**, because it removes the Python scripting this setup needs. You can skip Resolve if you only make motion videos.
- About 5 GB of free space, plus room for your footage

Download this repository, open a terminal in its folder, and run the steps in order.

## 1. Tools

```bash
brew install uv ffmpeg whisper-cpp node
```

## 2. HyperFrames, which makes the animations

```bash
npm install
```

Turn off its usage data if you like:

```bash
npx hyperframes telemetry disable
```

Check that it works:

```bash
npx hyperframes doctor
```

## 3. Skills

These teach your agent how to use HyperFrames, find ready-made pieces and sounds, plan movement, and suggest thumbnails:

```bash
npx skills add heygen-com/hyperframes --skill hyperframes hyperframes-cli hyperframes-registry media-use
```

```bash
npx skills add iart-ai/motion-skills --skill motion-art-direction
```

```bash
npx skills add ravsau/youtuber-skills --skill youtube-packaging
```

If asked, choose your agent and install for **this project**. You can say no to `find-skills`. It isn't needed, and it installs for your whole Mac.

## 4. Speech model (about 1.6 GB)

This turns the speech in your clips into text, on your computer.

```bash
curl -L --fail --create-dirs -o models/ggml-large-v3-turbo.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo.bin
```

## 5. Python, only for this project

```bash
UV_PYTHON_INSTALL_DIR="$PWD/.tools/python" uv python install 3.12 --no-bin
```

### Optional: yt-dlp

yt-dlp downloads videos so your agent can study their style. Check that you're allowed to download a video first. YouTube's terms don't allow most downloads.

```bash
uv venv --python "$PWD/.tools/python/cpython-3.12-macos-aarch64-none/bin/python3" .tools/venv
```

```bash
uv pip install --python .tools/venv/bin/python "yt-dlp[default]"
```

If downloads stop working later, run the second command again with `--upgrade` at the end.

## 6. Resolve connection

This uses [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp). Download the latest version:

```bash
git clone https://github.com/samuelgursky/davinci-resolve-mcp.git .tools/resolve-mcp
```

Run its installer. Say yes when it asks to create a virtual environment, then choose your agent:

```bash
.tools/python/cpython-3.12-macos-aarch64-none/bin/python3 .tools/resolve-mcp/install.py
```

It adds the connection to your agent's settings. [Other agents](other-agents.md) shows where.

Install the bridge, a small script that runs inside Resolve and lets your agent reach it:

```bash
.tools/resolve-mcp/venv/bin/python .tools/resolve-mcp/scripts/install_resolve_bridge.py
```

Restart your agent afterwards.

## 7. Open Resolve

**Do this each time you edit.** Quit Resolve, then open it with the project's Python:

```bash
open --env PYTHON3HOME="$PWD/.tools/python/cpython-3.12-macos-aarch64-none" -a "DaVinci Resolve"
```

Open a project and choose **Workspace → Scripts → resolve_bridge** from the menu. To check that the bridge is running, use this command. It should show a line of output:

```bash
lsof -nP -iTCP:49632 -sTCP:LISTEN
```

Then start your agent in this folder and ask:

> Which Resolve version and project do I have open? Only read, don't change anything.

## What goes outside this folder

Most things stay inside this folder. These don't:

- The Homebrew tools from step 1
- The bridge script, in Resolve's own scripts folder
- The bridge's settings, in `~/.config/davinci-resolve-mcp/`
- Your agent's settings, for some agents
- Download caches, which are safe to leave

Next: [make your first video](../README.md#make-your-first-video).
