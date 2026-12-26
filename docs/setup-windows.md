# Set up on Windows

**Not tested yet.** These steps come from each tool's own instructions. If you try them, please [tell us what happened](https://github.com/BitByNIK/kireji/issues).

Use PowerShell for every command.

## What you need

- Windows 10 or 11
- An AI agent that can run commands and use MCP tools
- DaVinci Resolve 21.0.4, the free version. **Don't update to 21.1 or newer**, because it removes the Python scripting this setup needs.
- About 5 GB of free space, plus room for your footage

## 1. Tools

```powershell
winget install --id Git.Git -e
winget install --id astral-sh.uv -e
winget install --id Gyan.FFmpeg -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Python.Python.3.12 -e
```

Open a new PowerShell window afterwards. `node --version` should show 22.19 or newer.

For whisper.cpp, open its [releases page](https://github.com/ggml-org/whisper.cpp/releases) and download `whisper-bin-x64.zip` from the newest release that has it. Unzip it, then add the folder with `whisper-cli.exe` to your PATH.

## 2. This project

The skills in `.claude/skills` are links, which Windows blocks by default. Turn on **Developer Mode** in Windows Settings first, then:

```powershell
git clone -c core.symlinks=true https://github.com/BitByNIK/kireji.git
cd kireji
npm install
```

If your agent still can't find the skills, ask it to read `.agents/skills/edit-video/SKILL.md`.

## 3. Skills

```powershell
npx skills add heygen-com/hyperframes --skill hyperframes hyperframes-cli hyperframes-registry media-use
npx skills add iart-ai/motion-skills --skill motion-art-direction
npx skills add ravsau/youtuber-skills --skill youtube-packaging
```

If asked, choose your agent and install for **this project**. You can say no to `find-skills`.

## 4. Speech model (about 1.6 GB)

This turns the speech in your clips into text, on your computer.

```powershell
curl.exe -L --fail --create-dirs -o models/ggml-large-v3-turbo.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo.bin
```

### Optional: yt-dlp

yt-dlp downloads videos so your agent can study their style. Check that you're allowed to download a video first.

```powershell
uv venv --python 3.12 .tools/venv
uv pip install --python .tools/venv/Scripts/python.exe "yt-dlp[default]"
```

## 5. Resolve connection

```powershell
git clone https://github.com/samuelgursky/davinci-resolve-mcp.git .tools/resolve-mcp
py -3.12 .tools/resolve-mcp/install.py
.tools/resolve-mcp/venv/Scripts/python.exe .tools/resolve-mcp/scripts/install_resolve_bridge.py
```

The installer asks which agent you use. [Other agents](other-agents.md) shows where it saves the settings. Restart your agent afterwards.

## 6. Open Resolve

**Do this each time you edit.** Open Resolve and a project, then choose **Workspace → Scripts → resolve_bridge**. To check that the bridge is running:

```powershell
Get-NetTCPConnection -LocalPort 49632 -State Listen
```

Then start your agent in this folder and ask:

> Which Resolve version and project do I have open? Only read, don't change anything.

Next: [make your first video](../README.md#make-your-first-video).
