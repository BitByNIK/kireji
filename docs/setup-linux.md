# Set up on Linux

**Not tested yet.** These steps come from each tool's own instructions. If you try them, please [tell us what happened](https://github.com/BitByNIK/kireji/issues).

## Check this first

The free version of Resolve on Linux can't open or export many common video files:

- H.264 and H.265 video needs the paid version and an Nvidia graphics card.
- AAC sound, which most phones and cameras record in MP4 and MOV files, isn't supported.

This comes from Blackmagic's [codec list](https://documents.blackmagicdesign.com/SupportNotes/DaVinci_Resolve_20_Supported_Codec_List.pdf) for Resolve 20. Clips would need converting first, and Kireji doesn't have steps for that yet. The preset we use to export, "H.264 Master", won't work either. Motion videos made only with HyperFrames don't need Resolve.

## What you need

- A Linux version that DaVinci Resolve supports. Blackmagic lists Rocky Linux.
- An AI agent that can run commands and use MCP tools
- DaVinci Resolve 21.0.4. **Don't update the free version to 21.1 or newer**, because it removes the Python scripting this setup needs.
- About 5 GB of free space, plus room for your footage

## 1. Tools

Install these with your package manager or from their own pages:

- Git and [FFmpeg](https://ffmpeg.org/download.html)
- [Node.js](https://nodejs.org/en/download) 22.19 or newer
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp#quick-start), with `whisper-cli` on your PATH

## 2. This project and its skills

```bash
git clone https://github.com/BitByNIK/kireji.git
cd kireji
npm install
npx skills add heygen-com/hyperframes --skill hyperframes hyperframes-cli hyperframes-registry media-use
npx skills add iart-ai/motion-skills --skill motion-art-direction
npx skills add ravsau/youtuber-skills --skill youtube-packaging
```

If asked, choose your agent and install for **this project**. You can say no to `find-skills`.

## 3. Speech model (about 1.6 GB)

This turns the speech in your clips into text, on your computer.

```bash
curl -L --fail --create-dirs -o models/ggml-large-v3-turbo.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo.bin
```

## 4. Shared Python environment

```bash
UV_PYTHON_INSTALL_DIR="$PWD/.tools/python" uv venv --python 3.12 --managed-python .tools/venv
```

Optional: yt-dlp downloads videos so your agent can study their style. Check that you're allowed to download a video first.

```bash
uv pip install --python .tools/venv/bin/python "yt-dlp[default]"
```

## 5. Resolve connection

```bash
git clone https://github.com/samuelgursky/davinci-resolve-mcp.git .tools/resolve-mcp
.tools/venv/bin/python .tools/resolve-mcp/install.py
.tools/resolve-mcp/venv/bin/python .tools/resolve-mcp/scripts/install_resolve_bridge.py
```

The installer asks which agent you use. [Other agents](other-agents.md) shows where it saves the settings. Restart your agent afterwards.

## 6. Open Resolve

**Do this each time you edit.** Open Resolve and a project, then choose **Workspace → Scripts → resolve_bridge**. The menu item needs Python 3 installed on your system. To check that the bridge is running:

```bash
ss -ltn | grep 49632
```

Then start your agent in this folder and ask:

> Which Resolve version and project do I have open? Only read, don't change anything.

Next: [make your first video](../README.md#make-your-first-video).
