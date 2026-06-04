# Set up the broadcast PC

Do this **once** per machine — about 30 minutes. When you're done, go to
[Run an event](Run-an-event).

> Tip: `python3 src/scripts/preflight.py` checks your machine and tells you what's still
> missing. Run it whenever you're unsure.

## What you need

- A reasonably modern PC — **macOS, Windows, or Linux**. 16 GB RAM works but is tight, so
  reboot before events; 32 GB is comfortable. A wired internet connection.
- **OBS Studio** (v30+) installed.
- The **IRO package** (this repo, or the distributed package).
- A **YouTube login** (for cookies), the **shared Google Sheet** link, and the
  **stagetimer** link from the team.

## 1 — Install the tools

These power the feed pulls and the director's button board.

- **macOS:** `brew install streamlink yt-dlp ffmpeg deno`
- **Windows:** `pip install -U streamlink yt-dlp` then `winget install Gyan.FFmpeg DenoLand.Deno`
- **Linux:** `brew install streamlink yt-dlp ffmpeg deno`, or your distro's packages
  (`apt`/`dnf`) plus `pip install -U streamlink yt-dlp`

Also install **Bitfocus Companion** (the director's buttons), **Tailscale** (private
network for remote directors), and **Discord** (interview audio) as normal apps.

> `deno` is required — without it feeds fail with *"Sign in to confirm you're not a bot."*
> Details: [Relay — how the feeds work](Relay-Mode).

## 2 — Add your secrets (`.env`)

Copy `.env.example` to `.env` in the project root and fill in two values from the team:

- `IRO_SHEET_ID` — the ID in the shared Google Sheet link.
- `IRO_TIMER_URL` — the stagetimer output link.

Keep `.env` private; never share it. Full detail: [Configuration & secrets](Configuration).

## 3 — Import the OBS scenes

```bash
python3 src/setup-assets.py --out runtime/IRO_Endurance.import.json
```

Then in OBS: **Scene Collection → Import →** pick that file, and switch to it. Don't move
the folder afterwards. Step-by-step: [OBS & scenes](OBS-Setup).

## 4 — Import the Companion buttons

Open Companion (launcher → **GUI Interface = All Interfaces**, port `8000` → **Launch
GUI**), then import the provided button config. Details: [Companion](Companion).

## 5 — Let Companion control OBS

In OBS: **Tools → WebSocket Server Settings →** enable it (port `4455`), turn on
authentication, set a password — and enter the **same** password in Companion's OBS
connection.

## 6 — Connect remote directors (Tailscale)

Install and sign in to Tailscale on the producer PC, then note this machine's IP
(`100.x.y.z`) from the Tailscale menu. Invite each director (free, up to 6 people) at
`login.tailscale.com`; they install Tailscale and sign in too. A director can then open
`http://100.x.y.z:8000/tablet` to drive the show. More: [Director guide](Director).

## 7 — Get YouTube cookies

```bash
python3 src/relay/get-cookies.py chrome   # or firefox / safari / edge — any logged-in browser
```

This lets the feeds bypass YouTube's bot check. OS notes: on **macOS**, Chrome/Edge show a
Keychain prompt and Safari needs Full Disk Access; on **Windows** and **Linux** the browser
export usually runs without a prompt (Firefox needs none anywhere). Refresh before each
event — cookies expire.

## 8 — Discord audio (only the producer who runs interviews)

Interviews happen at the end over Discord voice. Add the Discord audio source in OBS:

- **macOS:** *App Audio Capture* bound to Discord — keep Discord **windowed** (not
  fullscreen) and grant OBS *Screen & System Audio Recording* permission.
- **Windows:** *Application Audio Capture (BETA)* → pick Discord.
- **Linux:** *Application Audio Capture* (PipeWire) or an *Audio Output Capture* monitor
  source — *should work, not yet tested on Linux.*

Don't also capture Discord via desktop audio, or you'll hear it twice.

## 9 — Pre-flight check

```bash
python3 src/scripts/preflight.py
```

Fix anything it flags. Then you're ready → [Run an event](Run-an-event).
