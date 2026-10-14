<p align="center">
  <img src="images/icon.png" width="128" alt="BlackFlare">
</p>

<h1 align="center">BlackFlare</h1>

<h3 align="center">
  Keep your Mac awake while Claude Code or Codex runs —<br>
  and get notified the moment a task finishes.
</h3>

<p align="center">
  <a href="https://blackflare.dev">
    <img src="https://img.shields.io/badge/-Download-ff9600?style=for-the-badge" alt="Download">
  </a>
  <a href="https://blackflare.dev/docs">
    <img src="https://img.shields.io/badge/-Docs-7057ff?style=for-the-badge" alt="Docs">
  </a>
  <a href="https://github.com/theblackflagger/BlackFlare/issues">
    <img src="https://img.shields.io/badge/-Bugs%20%2F%20Features-2b7fff?style=for-the-badge" alt="Bugs / Features">
  </a>
  <img src="https://img.shields.io/badge/macOS-13%2B%20·%20Universal-1c1c1e?style=for-the-badge" alt="macOS 13+, Universal">
</p>

<br>

<h4 align="center">
  <u>This repository hosts the public issue &amp; feature tracker for BlackFlare.</u>
</h4>

<p align="center">
  Get BlackFlare — and read the docs — at
  <a href="https://blackflare.dev"><strong>blackflare.dev</strong></a>.
</p>

<br>

![Mission control for Claude Code and Codex: the BlackFlare menu, open under the menu bar](images/01-overview.jpg)

You kicked off a long Claude Code or Codex run and stepped away — but a sleeping
Mac is a stalled agent, and your overnight refactor pauses halfway. BlackFlare
fixes that first: while a session is running it keeps your Mac awake, then lets
it sleep normally the moment the work is done. Marathon test runs and overnight
refactors finish on their own.

BlackFlare is a native macOS menu bar app for developers using **Claude Code**
and **Codex**. The instant a session finishes — or needs your input — it taps you
on the shoulder. Keep those alerts on your Mac, or forward them to Telegram or
Slack so you can step away and actually touch some grass. Every session counts:
the CLI in your terminal and agents running inside VS Code or JetBrains.

<br>

## Know the second it needs you

![Know the second Claude needs you: the macOS, Telegram, and Slack banners for one event](images/03-notification.jpg)

Native macOS banners the instant a Claude Code session **waits for your input**
or **finishes a task** — for terminal _and_ IDE sessions alike, each its own
toggle. Click a banner and BlackFlare focuses the app that owns the session: the
VS Code / Cursor / Windsurf / JetBrains window, your terminal (Terminal, iTerm2,
Warp, Ghostty, WezTerm — detected generically, no hardcoded list), or the ChatGPT
desktop app. Codex reports every turn end as _finished_ — its session files carry
no waiting signal, so BlackFlare never guesses one.

Every alert — waiting, finished, usage threshold, both providers — can also be
forwarded to **Telegram** (a bot you create with @BotFather) and **Slack** (an
incoming webhook). Turn on **smart away** and the remote channels only fire while
you actually are away — screen locked, or two minutes without input. Desktop
banners are never gated by it.

<br>

## Keep your Mac awake

![Awake while agents run, asleep when they're done, even with the lid closed: the Keep Mac awake submenu](images/02-keep-awake.jpg)

While any Claude or Codex session is actively running, BlackFlare holds a macOS
power assertion so your Mac never idle-sleeps mid-turn — the failure mode that
kills a long silent tool call: a build, a test suite, a `sleep 120` that streams
nothing to the transcript.

It is fully automatic. A session counts as running from the moment you submit a
prompt, and stops counting the second it finishes a turn, asks you a question, or
you interrupt it — so a session parked on an unanswered question does **not** keep
your Mac up. The menu shows a live count of how many sessions are holding it
awake. Keep just the system up (like `caffeinate -i`), or the display too.

Closing the lid normally wins over any power assertion and sleeps the Mac. Turn
on **Keep working while the lid is closed** and a running session keeps your Mac
working after you shut it, no external display required — the screen goes dark,
the machine does not. It is opt-in, applies while plugged in, on battery, or
both, and pauses at a battery floor you set (10% by default) so a long run never
drains you dry. Normal sleep comes back the moment your sessions finish, and on
every exit path too — quit, crash, even a forced shutdown.

No `caffeinate` process, no IOKit — one `ProcessInfo` activity that shows up
honestly in `pmset -g assertions`. The lid-closed option is the one exception:
it uses a small helper you approve once in **System Settings → Login Items**,
which flips the same flag as `pmset disablesleep` only while a session is
running. A _Remove Helper…_ button uninstalls it whenever you like.

<br>

## Mission control for your defaults

![Switch defaults in a click: the Model submenu open in the menu](images/05-switch-defaults.jpg)

Pick your model, permission mode, effort level, and thinking mode straight from
the menu bar. No flags to remember, no hand-edited JSON.

|                     | Claude Code — `~/.claude/settings.json`                           | Codex — `~/.codex/config.toml`                              |
| ------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------- |
| **Model**           | aliases, pinned `claude-*` ids (live from models.dev), custom ids | slugs from Codex's own model cache, custom slugs            |
| **Effort**          | `low` · `medium` · `high` · `xhigh`                               | exactly what the selected model advertises                  |
| **Permission mode** | `default` · `auto` · `acceptEdits` · `plan` · `bypassPermissions` | Read Only · Ask for approval · Approve for me · Full Access |
| **Always Thinking** | on / off                                                          | —                                                           |

BlackFlare applies your pick by **surgically editing each tool's own config
file** — the same file you already hand-craft. Only the edited value's bytes
change: key order, comments, and formatting survive untouched (proven by
golden-diff tests). Writes are atomic, the original is backed up on first write,
a malformed file is refused rather than rewritten, and the result is re-parsed
and verified before the rename commits. Changes apply to your **next** session.

<br>

## Usage, in plain sight

![See usage limits before you hit them: Claude's and Codex's limits with their reset times](images/04-usage-limits.jpg)

Your Claude plan utilization — the same numbers `/usage` reports — as bars in the
menu, plus the session percentage next to the menu bar icon, with reset times.
Codex usage comes from the local snapshot Codex itself writes: no token, no
network, and the menu is honest about how stale it is.

Set your own thresholds and BlackFlare warns you once per crossing, before you
run into the wall.

<br>

## Tune it to your workflow

Decide **what** fires and **where** it goes. Every channel has a _Send test
message_ button and shows its last delivery error inline, so a broken webhook
tells you immediately instead of silently swallowing your alerts.

There is a global keyboard shortcut for the menu, too — set it in Settings and it
pops open from any app. It is registered through Carbon, so it needs **no**
Accessibility or Input-Monitoring permission. macOS never even asks.

<br>

## Private by design

BlackFlare runs entirely on-device. **No accounts, no analytics, no telemetry, no
backend.** Nothing about you is collected, because there is nowhere to collect it
to.

- **Reading Claude's token is opt-in and off by default.** To show your exact
  plan usage, BlackFlare reads Claude Code's own OAuth token from the Keychain —
  read-only, and never without your explicit consent. Leave it off and the usage
  section simply shows a hint. BlackFlare never writes to that Keychain item.
- **It does keep Keychain items of its own** — your Telegram bot token, Slack
  webhook URL, and licence key. They live in the Keychain rather than in
  preferences or logs, and never appear in either.
- **Five network destinations, all listed** — nothing else is ever contacted:
  `api.anthropic.com` (your plan usage, only with consent), `models.dev` (the
  public model catalogue, carrying nothing about you), `api.telegram.org` and
  `hooks.slack.com` (only if you configure those channels), and
  `api.gumroad.com` (only to verify your licence key). Codex usage involves no
  network call at all — it is read from a snapshot Codex writes locally.
- **Logs are redacted at the source.** No tokens, no credentials, no config
  contents. Nothing is written to disk; only the current run is kept in memory.

Full details in the [privacy policy](https://blackflare.dev/privacy-policy).

<br>

## Requirements

- **macOS 13** or later — Universal (Apple silicon & Intel)
- **Claude Code** or **Codex** already installed. BlackFlare works on the config
  and session files those tools already keep in `~/.claude` and `~/.codex`.

<br>

## Documentation

| Guide                                                              | What's in it                                        |
| ------------------------------------------------------------------ | --------------------------------------------------- |
| [Getting started](https://blackflare.dev/docs/getting-started)     | From the disk image to your first notification      |
| [Keep Mac awake](https://blackflare.dev/docs/keep-mac-awake)       | What holds the assertion, and what releases it      |
| [Notifications](https://blackflare.dev/docs/notifications)         | What fires when, and how clicking focuses a session |
| [Telegram & Slack](https://blackflare.dev/docs/telegram-and-slack) | Bot setup, webhooks, and the away mode              |
| [Switching models](https://blackflare.dev/docs/switching-models)   | Every key BlackFlare writes, and how                |
| [Usage limits](https://blackflare.dev/docs/usage-limits)           | Where the numbers come from, and thresholds         |
| [Providers](https://blackflare.dev/docs/providers)                 | Enabling Claude Code and Codex, custom model ids    |
| [Troubleshooting](https://blackflare.dev/docs/troubleshooting)     | Start here when something is quiet                  |

<br>

## Found a bug? Missing a feature?

That is exactly what this repository is for.

- 🐞 [**Report a bug**](https://github.com/theblackflagger/BlackFlare/issues/new?template=1-bug-report.yml) — the form asks for the few details that make a report actionable
- ✨ [**Request a feature**](https://github.com/theblackflagger/BlackFlare/issues/new?template=2-feature-request.yml)
- ❓ [**Ask a question**](https://github.com/theblackflagger/BlackFlare/issues/new?template=3-question.yml)

Please [search the existing issues](https://github.com/theblackflagger/BlackFlare/issues?q=is%3Aissue)
first — and for anything about a purchase, a licence, or a security report, use
the [contact page](https://blackflare.dev/contact) rather than a public issue.

<br>
<br>

<p align="center">
  <img src="images/theblackflagger-mark.png" width="18" alt="">
  Built by <a href="https://theblackflagger.com">The Black Flagger</a> ·
  <a href="https://blackflare.dev">blackflare.dev</a> ·
  <a href="https://tintrungnguyen.com">tintrungnguyen.com</a>
</p>

<p align="center">
  <a href="https://x.com/blackflaggerdev">
    <img src="https://img.shields.io/badge/-@blackflaggerdev-000000?style=for-the-badge&logo=x&logoColor=white" alt="X">
  </a>
  <a href="https://x.com/tin_trungnguyen">
    <img src="https://img.shields.io/badge/-@tin__trungnguyen-000000?style=for-the-badge&logo=x&logoColor=white" alt="X">
  </a>
  <a href="https://blackflare.dev/contact">
    <img src="https://img.shields.io/badge/-Contact-6e6e73?style=for-the-badge" alt="Contact">
  </a>
</p>
