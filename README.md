[README.md](https://github.com/user-attachments/files/35640281/README.md)
# MusicBot

A Telegram bot and HTTP service that controls Spotify playback and curates music using Gemini.
It is driven two ways: by chatting with the Telegram bot at home, and by voice through an iOS
Siri Shortcut that posts to the bot's HTTP API while driving.

Built for a single user and deployed on Railway.

## What it does

**Music research.** Send a free-text request ("something like early Radiohead but calmer") and
Gemini, grounded with Google Search, returns up to five songs. Each is looked up on Spotify and
sent back as a Telegram card with inline buttons: add to Liked Songs, play on the target device,
play/pause, or skip. A preview clip is attached when Spotify provides one. Tracks that have no
Spotify match are reported rather than silently dropped.

**Voice control.** An iOS Shortcut posts the dictated command to `POST /api/siri`. Gemini parses
it into a structured intent plus a search query, the server executes it against the Spotify Web
API and returns Hebrew speech text for Siri to read back. Supported intents: play or resume,
pause, next, save to library, lyrics lookup, driving playlist, and play Liked Songs.

**Voice queues.** A play request can name a song, an artist, or a style (era, genre, language,
mood). The server builds a queue of up to eight tracks from twelve candidates:

- A song request starts with that song, followed by similar ones
- An artist request stays with that artist and drops clear mismatches in Spotify's results
- A style request mixes different artists
- Outside artist mode, the queue is reordered to avoid the same artist twice in a row
- Repeat and shuffle are turned off first, so the queue plays in order

**Liked Songs playback.** Plays up to 100 shuffled tracks sampled from across the whole library,
not only the newest saves.

**Lyrics lookup.** Given a remembered lyric, Gemini proposes a song using Google Search and the
server checks that it exists on Spotify. Because a wrong guess is worse than no guess, the
result is confirmed with the user in a second conversational turn before anything plays.

**Driving session.** A "make me a playlist" command researches a set of tracks, plays the first
and queues the rest. While the session is active, "add" saves the current session track and
"next" advances to the following one.

**History and recommendations.** `/history` lists the 15 most recent saves, each with play and
remove buttons. From there, the bot can suggest new tracks based on the latest saved songs.

**Quick saves.** Two endpoints save the currently playing track, or a track identified by
Shazam, directly to Liked Songs.

**Weekly summary.** A cron job runs every Sunday at 09:00 Asia/Jerusalem and pushes a Telegram
message summarising the tracks saved that week.

## Responsiveness and reliability

- **Fast voice research.** Voice play requests first run without search grounding or model
  thinking, which cut research time from about 10 seconds to about 2 in testing. If too few
  tracks resolve, or the requested song is missing, the request is rerun with grounding.
- **Siri time budget.** If a command takes longer than 13 seconds, Siri gets a short
  acknowledgement while the work continues and the result is sent to Telegram. Lyrics lookup is
  the exception and waits for the full answer.
- **Serialized commands.** Background voice commands run one at a time, so overlapping requests
  cannot corrupt the driving session.
- **Single target device.** Playback only goes to the device named in
  `SPOTIFY_TARGET_DEVICE_NAME`, never to whatever else happens to be active.
- **Rate limits.** Voice play and Liked Songs playback report a Spotify 429 as a rate limit
  instead of as a missing song.
- **Timeouts.** Spotify and Gemini calls have explicit timeouts, so a hung connection cannot
  stall the command queue.
- **Timing logs.** Each voice command logs the duration of its main steps.

## Stack

- Node.js, Express
- `node-telegram-bot-api` (long polling)
- `@google/generative-ai` (Gemini 2.5 Flash)
- Spotify Web API over `axios`
- MongoDB via `mongoose`
- `node-cron`
- Deployed on Railway

## HTTP endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Health check |
| `GET` | `/login` | Starts the Spotify OAuth consent flow |
| `GET` | `/callback` | OAuth callback; prints the refresh token for one-time setup |
| `POST` | `/api/siri` | Main voice command endpoint used by the Siri Shortcut |
| `POST` | `/api/save-current` | Saves the currently playing track to Liked Songs |
| `POST` | `/api/save-shazam` | Saves a track identified by title and artist |

The server listens on port 8888. When `SIRI_SHARED_SECRET` is set, the three `/api/*` endpoints
require a matching `X-Siri-Secret` header (401 otherwise). The secret must be at least 24
characters, is compared in constant time, and unauthorized requests are rejected before their
body is parsed. `SIRI_AUTH_REQUIRED=true` makes startup fail if the secret is missing.

## Setup

```bash
npm install
cp .env.example .env
```

Fill in `.env`:

| Variable | Required | Purpose |
| --- | --- | --- |
| `TELEGRAM_TOKEN` | yes | Telegram bot token |
| `GEMINI_API_KEY` | yes | Gemini API key |
| `SPOTIFY_CLIENT_ID` | yes | Spotify app client ID |
| `SPOTIFY_CLIENT_SECRET` | yes | Spotify app client secret |
| `SPOTIFY_REDIRECT_URI` | yes | OAuth redirect URI registered in the Spotify app |
| `SPOTIFY_REFRESH_TOKEN` | yes | Obtained once, see below |
| `SPOTIFY_TARGET_DEVICE_NAME` | yes | The only device playback may target; startup exits without it |
| `MONGO_URI` | yes | MongoDB connection string |
| `TELEGRAM_OWNER_CHAT_ID` | no | Pins dashboard notifications to one chat |
| `SIRI_SHARED_SECRET` | no | Enables authentication on the `/api/*` endpoints |
| `SIRI_AUTH_REQUIRED` | no | `true` makes the secret mandatory |

`SPOTIFY_REFRESH_TOKEN` is obtained once:

1. Register a Spotify app and add your redirect URI to it
2. Start the server: `node index.js`
3. Open `http://127.0.0.1:8888/login` and approve the requested scopes
4. Copy the refresh token printed in your terminal into `SPOTIFY_REFRESH_TOKEN`
5. Restart

Run it with:

```bash
node index.js
```

The bot will not start polling or accept HTTP traffic until MongoDB connects. On failure it
logs and exits, rather than running in a degraded state.

## Persistence and access control

Two Mongo collections back the parts that must survive a redeploy, since Railway's filesystem
is ephemeral:

- `BotConfig` - a singleton document holding the Telegram chat ID that dashboard notifications
  are pushed to
- `HistoryEntry` - a log of added, played and toggled tracks, used to build the weekly summary
  and to seed recommendations

Set `TELEGRAM_OWNER_CHAT_ID` to pin dashboard notifications to your own chat. Without it the
bot falls back to a claim-once scheme where the first chat to message it becomes the
notification target, which is safe after the first message but has a bootstrap race on a fresh
deploy.

## Error handling

Gemini song research retries transient failures with a doubling delay (up to three attempts,
two for lyrics lookup), except on quota exhaustion, which fails immediately rather than burning
retries. A process-level `unhandledRejection` handler logs and recovers instead of letting Node
terminate the process over one uncaught async error in a background path.

## Language

Code, comments and log output are English. Text the user hears or reads is Hebrew: Siri speech
responses, Telegram replies and button labels. Emoji appear only in user-facing messages.

## Known limitations

- The whole application is one 1,877-line `index.js`. Splitting the Spotify client, the Gemini
  layer, the Telegram handlers and the HTTP routes into modules is the obvious next step.
- Driving-session state is held in memory and is lost on restart.
- The port is hardcoded to 8888.
- `GET /callback` prints a Spotify refresh token to stdout. It is a one-time local setup step,
  but it means that route should never be exercised on a host whose stdout is collected into a
  shared log system.
- `/debug` logs the connected Spotify account's email address.
- Single-user by design: there is no per-user session or token storage.
