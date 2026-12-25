# clipper

[![Tests](https://github.com/BeastNoah/Clipper/actions/workflows/ci.yml/badge.svg)](https://github.com/BeastNoah/Clipper/actions/workflows/ci.yml)

clipper turns long videos (podcasts, interviews, talks, streams) into short vertical clips for
TikTok, Reels and Shorts, with word-by-word captions burned in. Claude picks the moments;
everything else runs on your computer.

Only clip videos you own or have permission to reuse.

## What's in it

- **A six-step pipeline that can resume:** download, transcribe, select, reframe, caption, render.
  Each step saves its result, so changing one option redoes only what depends on it.
- **Language model output that is checked:** Claude's answers must match a fixed JSON format, and
  validation errors go back to it for another try. Clips are scored, ranked against each other and
  moved to sentence boundaries by code.
- **Speech and vision on your machine:** Whisper for timed transcripts, and face tracking that
  follows whoever is speaking when a wide shot becomes a vertical one.
- **A web interface** to review suggestions, edit clips on a timeline, fix captions and post
  through the official YouTube, TikTok and Instagram APIs.
- **Tests that need no network or Claude account:** they generate short videos with ffmpeg and use
  a stand-in for the `claude` command.

```bash
clipper ui                                          # the web interface
clipper "https://www.youtube.com/watch?v=..." -n 5  # or straight from the command line
clipper ~/Movies/interview.mp4 --min-len 30 --max-len 75
clipper talk.mp4 --prompt "funny moments" --from 10:00 --to 45:00 --format 9:16,1:1
clipper trending                                    # what the creators you clip for posted lately, best first
```

Finished clips land in `work/<video_id>/output/`, best first, each with a cover image, a caption
file and post text with hashtags.

## Documentation

- [Using clipper](docs/usage.md): the web interface, the editor, phone access and every command-line option
- [How clipper works](docs/how-it-works.md): each step in detail, and what the work folder holds
- [Publishing](docs/publishing.md): connecting YouTube, TikTok and Instagram

## Install (macOS)

You need Python 3.10+, ffmpeg built with libass (for the captions), and the Claude Code CLI
logged in to your Claude account.

```bash
brew install ffmpeg deno       # deno: yt-dlp needs a JavaScript runtime for YouTube
npm install -g @anthropic-ai/claude-code && claude   # log in once
git clone https://github.com/BeastNoah/Clipper && cd Clipper
python3 -m venv .venv && source .venv/bin/activate
pip install -e '.[mac]'        # [mac] adds mlx-whisper: much faster speech recognition on Apple Silicon
clipper doctor                 # checks all of the above and says what's missing
clipper app                    # makes Clipper.app, so from now on you can skip the terminal
```

After `clipper app` you open clipper like any other Mac app: from Launchpad, Spotlight (Cmd+Space,
"Clipper") or the Dock. It starts the web interface in the background and opens it in your
browser; opening it again while it runs just brings the page back. The app remembers this
folder, your `work` folder and your terminal's PATH (so it finds ffmpeg and claude), so run
`clipper app` again if you move the folder. `clipper app --phone` makes it open the interface for
your phone too. If it can't start, it shows why; the full log is in `work/.ui.log`.

The app also keeps clipper up to date: each time you open it, it pulls the newest version from
GitHub into this folder first (and reinstalls when the dependencies changed). If that brought new
code and the interface is already running but idle, it is restarted so the new code takes effect;
while clips are being made it is left alone and the new version starts next time. Without a
network connection, or with local changes in this folder, the version already here is used. What
happened is in `work/.update.log`. `clipper app --no-update` makes an app that never pulls.

If captions fail with "built without libass", install a full ffmpeg build (`brew install
ffmpeg-full`). On first use clipper downloads the Whisper models (about 500 MB for `small`, the
transcript model, and 1.6 GB for `turbo`, the caption model) and OpenCV's YuNet face model
(230 KB, kept in `~/.cache/clipper`).

## Development

```bash
pip install -e '.[dev]'
pytest
```

The tests use `tests/fake_claude.py` in place of the real `claude` command and generate short
videos with ffmpeg, so they need ffmpeg but no network or Claude account.

Run clipper through the `clipper` command or `python -m clipper`, not by running files inside the
`clipper/` folder directly: `select.py` would then shadow Python's built-in `select` module.
