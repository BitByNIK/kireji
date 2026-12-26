# Problems and fixes

Something else wrong? [Open an issue](https://github.com/BitByNIK/kireji/issues). Say what you asked your agent to do and what happened.

## Connecting to Resolve

| Problem | Try |
|---|---|
| The agent can't reach Resolve | Quit Resolve, open it as shown in the last step of your setup page, and start `resolve_bridge`. If it still fails, restart the agent. |
| `resolve_bridge` is not in the Scripts menu | On a Mac, quit Resolve and open it with the command in [step 7](setup-mac.md#7-open-resolve). Check that Resolve is not 21.1 or newer. |

## Editing and exporting

| Problem | Try |
|---|---|
| The video plays in slow motion in Resolve | The playback frame rate is wrong, and your agent can't change it. Set it yourself in Project Settings, before adding clips. |
| Sounds are a little quieter after export | We measured about 3 dB with mono sounds. Resolve probably lowers them when it plays them from both speakers. Listen to the export and raise the volume if needed. |

## Tools

| Problem | Try |
|---|---|
| HyperFrames wants to download Chrome | Allow it, or ask your agent to use the Chrome you have |
| yt-dlp stops working | Websites change often, so update it. Run the `uv pip install` command from your setup page again, with `--upgrade` at the end. |
