# Whalesong Alert

An enhanced fork of [Whalesong](https://github.com/adamski93/whalesong-for-orca) by Adam Sadler, focused on automatic voice notifications and background playback for Orca.

What this fork changes:

- Works on Windows out of the box: Orca's chats are read from `%APPDATA%\orca` instead of `~/.config/orca`, where the original found nothing.
- New replies are read aloud as soon as the agent finishes, even with the sidebar closed or another tab in front. Playback runs in the plugin's worker through `ffplay`, so FFmpeg needs to be installed.
- The worker starts with Orca and isn't shut down when idle, so nothing needs to be opened after a restart.
- Replies from every Orca chat are read, with the bot's name first when it isn't the chat on screen. Look around runs and bots answering each other's mail are skipped.
- A message sent while the agent is still working no longer makes Whalesong read a progress note or an older reply.
- Speech starts within a couple of seconds instead of about ten: it checks for new replies every second and sends the first sentence on its own.
- Short pauses between paragraphs: speech is made a few sentences at a time, three pieces at once, and streamed into one player.
- **Ctrl+Alt+M** or the Whalesong item in the status bar turns auto-read off and on. **Ctrl+Alt+R** reads the latest reply, or stops it.
- Stops reading a reply as soon as you send a new message in that chat.
- Starts at 1.25x speed.
- Voice, speed, pitch and volume are on the main tab, not behind the settings button.
- Windows' built-in voices (offline, no internet needed) can be picked instead of Edge's online voices. They don't support pitch or word highlighting.

The original README follows.

---

# ![Whalesong for Orca](docs/hero.svg)

A play button for every agent reply in [Orca](https://orca.dev). Open **Whalesong** in the right
sidebar and each reply in your conversation appears as a card with its own ▶ button. Replies are
read with Microsoft Edge's natural neural voices, and each word is highlighted as it's spoken.

It works for:

- **Orca's chat view**, with any agent that runs there (Claude, Codex, Antigravity, …)
- **Terminal sessions** of Claude Code and Codex
- **Anything else**: paste text into the Paste tab

## Install

Use Orca 1.4.248 or later with its CLI connected to the app. From the repository root, run:

```sh
orca plugin install ./plugin
```

Review the Full access request, then run the approval command printed by Orca, such as `orca plugin install ./plugin --approve <fingerprint>`. To re-enable a disabled copy, run `orca plugin enable local.whalesong` and follow its separate approval prompt with `orca plugin enable local.whalesong --approve <fingerprint>`. Open **Whalesong** in the right sidebar. Playback needs an internet connection and audio output. Reading chat databases requires the worker’s built-in SQLite support or the `sqlite3` executable.

## Reading replies the way people like to hear them

Agent replies are full of things nobody wants read aloud. By default Whalesong says where to find
them instead of reading them:

| In the reply | What you hear (default) | Other options |
| --- | --- | --- |
| A code block | "See the code snippet in the chat." | Read it out, or skip it |
| A one-line command (`npm test`) | Read out | Mention it like other code |
| A link | "github.com (the full link is in the chat)" | Full address, or skip |
| A file path | Just the file name: "worker.ts" | The full path |
| A commit hash or UUID | "an ID (see the chat)" | Read it out |
| A table | Read row by row | "There's a table here" |

After the first mention it stays short ("Another code snippet."), so a reply with ten links doesn't
repeat the same sentence ten times.

Agents also write progress notes while they work ("Let me check the config…"). By default only the
**answer**, meaning the text after the agent's last tool call, is read. Settings → *Each reply* can include
everything.

## Playback and settings

![Whalesong voice settings illustration](docs/settings.svg)

- **▶ on a card** plays that reply. Click any sentence to jump to it.
- **The player at the bottom**: play/pause, previous and next sentence, stop. With nothing loaded,
  play reads the newest reply.
- **Ctrl+Alt+R** (⌘⌥R on macOS) reads the latest reply, or stops. The panel must be open.
- **Current chat** (left tab) shows the chat you have on screen in Orca and follows you as you
  switch tabs or workspaces. On a terminal tab it shows the last conversation in that workspace's
  folder.
- **Other chats** (right tab) has a dropdown of every other conversation, most recently talked to
  first.
- **Read new replies aloud**, the switch under the tabs, reads each new reply as soon as the
  agent finishes.
- **Favourite voices**: in Settings, press ☆ Favourite under the voice list to pin up to 10 voices
  as tiles at the top. Tap a tile to switch to it; **Hear it** plays a sample without switching. Drag a tile by its
  ⠿ handle (or focus the handle and use the arrow keys) to put them in your order.
- **Quick voice switch**: the dropdown beside the player's status lists your favourites, in your
  order, for switching voice mid-reply.
- **Speed, pitch and volume are remembered per voice.** Switch voices and the sliders change to
  that voice's own settings; **Reset this voice** puts it back to normal.
- The **clipboard** icon opens Paste; the **gear** opens Settings. Click either again, or a tab,
  to go back.

| Key (panel focused) | Action |
| --- | --- |
| Space | Play / pause |
| ← / → | Previous / next sentence |
| Esc | Stop |

## How it works

![Local agent reply flows through Whalesong to Microsoft speech](docs/architecture.svg)

Orca's plugin API doesn't give plugins the conversation text or a way to add buttons to chat
messages, so Whalesong reads what's already saved on your computer, **read-only**:

- **Which chat is on screen**: Orca's saved window layout (`profiles/<profile>/profile-state.db`:
  active workspace, tab group and tab).
- **Chats**: Orca's chat journal (`~/.config/orca/agent-session-domain.db`), the same file Orca
  draws the chat view from. It covers every agent in the chat view.
- **Terminals**: the transcripts the agents write themselves: Claude Code
  (`~/.claude/projects/…/*.jsonl`) and Codex (`~/.codex/sessions/…/*.jsonl`). A terminal screen
  only holds wrapped, decorated text; the transcripts hold the exact words. Chats also leave a
  transcript, and those are skipped so nothing is listed twice.

The chat journal is Orca's private format and could change in a future Orca release. If it does,
the panel shows an error and the Paste tab still works.

## Privacy

- The text you play is sent to Microsoft's Edge Read Aloud speech service
  (`speech.platform.bing.com`). This includes automatically played replies when you enable **Read new replies aloud**. The service also receives voice and playback parameters.
- Conversations are only read, never changed, and nothing is stored except your settings and the
  last pasted text (in the panel's own storage).
- The speech service is the one Edge's built-in Read Aloud uses. It is free and needs no account,
  but it is not an official public API, so Microsoft can change or limit it at any time.

## Access

The plugin runs as **Full access** (`trusted-worker`): its worker is a Node.js process that reads
the files above and talks to the speech service, because Orca's panels have neither file nor
network access. It asks for no Orca capabilities.

## Limitations and FAQ

**Does speech work offline?** Speech uses Microsoft Edge’s online Read Aloud service. The reply text is sent to Microsoft to be spoken. The endpoint is unofficial and may change or stop working.

**Why is a terminal conversation missing?** Terminal discovery supports saved Claude Code and Codex transcripts. Use Paste for other agents or when local conversation discovery fails.

**Can I listen without hearing every code block?** Open Whalesong settings and choose whether to mention, read or skip code. Click a sentence to resume there.

## Contributing and license

For development and test instructions, see [Contributing](CONTRIBUTING.md). The speech client and player derive from [Read Aloud for Orca](https://github.com/shu-vro/orca-read-aloud). Copyright notices and terms are in the [MIT license](LICENSE).
