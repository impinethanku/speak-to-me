# Speak to Me for Orca

I wanted to keep working away from my desk while still hearing what my Orca agents were saying through my headphones. [Whalesong](https://github.com/adamski93/whalesong-for-orca) was a great starting point, so I extended it to support background playback, notifications across multiple chats, and offline speech on Windows.

Based on Whalesong by Adam Sadler.

Speak to Me reads your agents' replies aloud in [Orca](https://orca.dev) as soon as they finish. It keeps working with the sidebar closed, covers every chat (not only the one on screen), and can use Windows' built-in voices without an internet connection. You can still open the **Speak to Me** panel in the right sidebar to replay any reply, jump between sentences or paste your own text.

Tested on Windows 11. Other systems are untested.

## Shortcuts: mute, stop and replay

| What you want | How |
| --- | --- |
| Stop the reply being read right now | **Ctrl+Alt+R** while it's speaking |
| Read the latest reply again | **Ctrl+Alt+R** while nothing is speaking |
| Turn automatic reading off (mute) or back on | **Ctrl+Alt+M**, or click **Speak to Me** in Orca's status bar. Turning it off also stops what's playing. It says "Speak to Me off" or "Speak to Me on" so you know which. |
| Turn the plugin off completely | `orca plugin disable impinethanku.speak-to-me` (turn it back on with `orca plugin enable impinethanku.speak-to-me`). If you installed from a folder, the id is `local.speak-to-me`. |

The status bar shows **Speak to Me** while auto-read is on and **Speak to Me off** while it's muted. The switch in the panel, the status bar item and Ctrl+Alt+M are the same setting, and it's remembered after a restart.

On macOS the shortcuts are ⌘⌥R and ⌘⌥M.

## What's different from Whalesong

**Works on Windows**
- Orca's chats are read from `%APPDATA%\orca`. The original only looked in `~/.config/orca`, so on Windows it found no chats.

**Reads aloud in the background**
- Replies are spoken by the plugin's worker through `ffplay` (part of FFmpeg), with no window. The sidebar can stay closed or show another panel.
- The worker starts with Orca and keeps running, so nothing needs to be opened after a restart.
- Replies from every Orca chat are read. When a reply comes from a chat that isn't on screen, it starts with "From" and the bot's name (or the chat title).
- Orca's "Look around" runs and bots answering each other's mail are not read out.
- Ctrl+Alt+R works with the sidebar closed. In the original, the panel had to be open.

**Reads the right reply**
- A message you send while the agent is still working no longer makes it read a progress note or an older reply.
- A finished reply waits 2.5 seconds and is checked again before it's read, in case the agent picks up again right away.
- Reading stops as soon as you send a new message in that chat.

**Starts sooner, fewer pauses**
- New replies are checked every second, and the first piece sent to the voice is one short sentence, so speech starts within a couple of seconds.
- Speech is made a few sentences at a time, three pieces at once, and streamed into one player, so there are no long gaps between paragraphs.
- In the panel, sentences are prepared further ahead, the silence at the start of each clip is skipped, and the gap between sentences is shorter.

**Controls**
- Ctrl+Alt+M and a status bar item turn auto-read off and on (see Shortcuts above).
- "Read new replies aloud" is on when you first install it (off in the original).
- Speed starts at 1.25x. You can change it as before.
- Voice, favourites, speed, pitch and volume are at the top of the main tab instead of behind the settings button.

**Offline voices**
- A **Source** picker chooses between Microsoft Edge's online voices and the voices built into Windows. Windows voices work offline but don't support pitch or word highlighting.

## Install

You need:

- Orca 1.4.248 or later, with its CLI connected to the app
- FFmpeg, for background playback. The easiest way on Windows:

  ```sh
  winget install Gyan.FFmpeg
  ```

  Restart Orca afterwards so it sees the new `ffplay` command. Speak to Me also looks in `C:\ffmpeg\bin\ffplay.exe`.
- An internet connection if you use Edge voices. Windows voices don't need one.

Then:

1. If you have the original Whalesong installed, disable it first so the two don't both read your replies.
2. Install Speak to Me, either way:
   - **From Orca's plugin list**: Settings → Plugins, search for "Speak to Me". It's in the community list; if you don't see community plugins, add the marketplace `https://github.com/stablyai/orca-community-plugins.git` (ref `main`) first. Or run `orca plugin install impinethanku.speak-to-me`.
   - **From this repository**: download it (Code → Download ZIP, or `git clone https://github.com/impinethanku/speak-to-me`) and run `orca plugin install ./plugin` in its folder.
3. Orca shows the Full access request. Review it, then approve it (on the command line, run the approval command it prints, such as `orca plugin install impinethanku.speak-to-me --approve <fingerprint>`).
4. Open **Speak to Me** in the right sidebar once. This saves your voice and settings for the background reader. After that you can close the sidebar.

## Reading replies the way people like to hear them

Agent replies are full of things nobody wants read aloud. By default Speak to Me says where to find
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

## The panel

The panel is optional. Background reading works without it once you've opened it the first time.

- **▶ on a card** plays that reply. Click any sentence to jump to it.
- **The player at the bottom**: play/pause, previous and next sentence, stop. With nothing loaded,
  play reads the newest reply.
- **Current chat** (left tab) shows the chat you have on screen in Orca and follows you as you
  switch tabs or workspaces. On a terminal tab it shows the last conversation in that workspace's
  folder.
- **Other chats** (right tab) has a dropdown of every other conversation, most recently talked to
  first.
- **Read new replies aloud**, the switch under the tabs, is the same on/off setting as Ctrl+Alt+M.
  It applies to every chat, whichever tab you're on.
- **Voice** (top of the main tab): pick the source (Edge or Windows), the voice, speed, pitch and volume.
- **Favourites**: press ☆ Favourite under the voice list to pin up to 10 voices
  as tiles. Tap a tile to switch to it; **Hear it** plays a sample without switching. Drag a tile by its
  ⠿ handle (or focus the handle and use the arrow keys) to put them in your order.
- **Quick voice switch**: the dropdown beside the player's status lists your favourites, in your
  order, for switching voice mid-reply.
- **Speed, pitch and volume are remembered per voice.** Switch voices and the sliders change to
  that voice's own settings; **Reset this voice** puts it back to normal.
- The **clipboard** icon opens Paste; the **gear** opens the rest of the settings (what gets read).
  Click either again, or a tab, to go back.

| Key (panel focused) | Action |
| --- | --- |
| Space | Play / pause |
| ← / → | Previous / next sentence |
| Esc | Stop |

## How it works

Orca's plugin API doesn't give plugins the conversation text or a way to add buttons to chat
messages, so Speak to Me reads what's already saved on your computer, **read-only**. Orca's data
folder is `%APPDATA%\orca` on Windows and `~/.config/orca` elsewhere (or `ORCA_USER_DATA` if set).

- **Which chat is on screen**: Orca's saved window layout (`profiles/<profile>/profile-state.db`
  in that folder: active workspace, tab group and tab).
- **Chats**: Orca's chat journal (`agent-session-domain.db` in that folder), the same file Orca
  draws the chat view from. It covers every agent in the chat view. The background reader checks
  it once a second.
- **Bot names**: for a reply from a chat that isn't on screen, the bot's name comes from `bot.json`
  in that chat's home folder.
- **Terminals**: the transcripts the agents write themselves: Claude Code
  (`~/.claude/projects/…/*.jsonl`) and Codex (`~/.codex/sessions/…/*.jsonl`). A terminal screen
  only holds wrapped, decorated text; the transcripts hold the exact words. Chats also leave a
  transcript, and those are skipped so nothing is listed twice. The background reader covers
  Orca chats only; terminal replies are played from the panel.

The chat journal is Orca's private format and could change in a future Orca release. If it does,
the panel shows an error and the Paste tab still works.

## Privacy

- With **Edge voices**, the text you play is sent to Microsoft's Edge Read Aloud speech service
  (`speech.platform.bing.com`). This includes replies read automatically, from every chat, while
  auto-read is on. The service also receives voice and playback parameters.
- With **Windows voices**, nothing leaves your computer. The text is spoken by Windows' own speech
  engine (System.Speech, through PowerShell). It's written to a temporary file for that and deleted
  right after.
- Conversations are only read, never changed.
- Stored on your computer: your settings and the last pasted text (in the panel's own storage), and
  in your temp folder, `speak-to-me-prefs.json` (voice, speed and what gets read, for the background
  reader) and `speak-to-me-muted.json` (present while auto-read is off). No reply text is kept.
- The Edge speech service is the one Edge's built-in Read Aloud uses. It is free and needs no account,
  but it is not an official public API, so Microsoft can change or limit it at any time.

## Access

The plugin runs as **Full access** (`trusted-worker`): its worker is a Node.js process that reads
the files above, talks to the speech service, and starts `ffplay` and PowerShell to play and make
speech, because Orca's panels have neither file nor network access. It adds two commands, their
shortcuts and a status bar item, and asks for no other Orca capabilities.

## Limitations and FAQ

**Does speech work offline?** Yes, with Windows voices: choose **Windows built-in voices (offline)**
under Voice → Source. Edge voices need the internet; they send the text to Microsoft and use an
unofficial endpoint that may change or stop working.

**Nothing is read aloud.** Check that the status bar says **Speak to Me** (not "Speak to Me off"), that
`ffplay -version` works in a terminal (restart Orca after installing FFmpeg), and that you opened the
panel once after installing. `orca plugin logs impinethanku.speak-to-me` (or `local.speak-to-me`) shows what the reader is doing.

**Why is a terminal conversation missing?** Terminal discovery supports saved Claude Code and Codex
transcripts. Use Paste for other agents or when local conversation discovery fails.

**Can I listen without hearing every code block?** Open the settings (gear) and choose whether to
mention, read or skip code. Click a sentence to resume there.

## Contributing and license

For development and test instructions, see [Contributing](CONTRIBUTING.md). Whalesong is by
[Adam Sadler](https://github.com/adamski93/whalesong-for-orca). The speech client and player derive from
[Read Aloud for Orca](https://github.com/shu-vro/orca-read-aloud). Copyright notices and terms are in the
[MIT license](LICENSE).
