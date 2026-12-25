# Using clipper

[Back to the README](../README.md)

## The web interface

`clipper ui` (or Clipper.app, see [Install](../README.md#install-macos)) opens a page in your browser. By default only this computer can use it.

- **Make clips:** paste a link or a file path, or drop a video file, and optionally say what Claude
  should look for ("funny moments", "everything about pricing"). Pick how many clips and how long;
  "More settings" has the rest: a time range, formats, translation, a watermark (your own text,
  and/or a picture you upload or a logo file), zoom, progress bar,
  caption style and more.
- **Review:** with "Let me review the clips before rendering" ticked, clipper stops after Claude
  has made its suggestions. Each suggestion shows Claude's score and sub-scores, the kind of moment
  (joke, story, hot take, …), the hook, the highlight keywords and whether Claude thinks it repeats
  a better clip. You can preview it in
  the player (for YouTube links that's YouTube's own player, since only the sound has been
  downloaded at that point), tick the ones you want, rename them, and move the start or end by a sentence.
  Click two sentences in the transcript to add a clip of your own. A clip that plays earlier parts of the
  video first (see below) lists them under "Played first"; preview or remove each one, or preview a clip,
  mark a stretch before it in the transcript and press **Play before** to add one yourself.
- **Find new clips:** on a video's page, ask Claude for more clips at any time, without downloading
  or transcribing again. Optionally say what to look for, how many and how long, and which part of
  the video. Claude only looks at moments it hasn't suggested yet; earlier suggestions and finished
  clips stay. New suggestions are marked "new" and ticked, or tick "Render them right away" to have
  them made and added to the clips you already have.
- **Worth clipping now:** the home page lists the latest videos of the creators you clip for, best
  first, so you don't have to hunt for something to clip. Under **Creators** you keep the list
  (YouTube channels and Twitch channels) and mark who allows clipping: from their clipping program,
  their channel rules or by asking them; clipper can't check that for you, and the list starts with
  two creators that ran public, paid clipping programs when this was written. Each video gets a 0–100
  score with its reasons: how fast it's gathering views (counts most), how fresh it is, whether it's
  long enough to hold several good moments, and the likes it gets. Shorts, live streams and videos
  older than two weeks are left out. "Only creators that allow clipping" hides the rest. **Make clips**
  starts a job for that video. Listings are looked up through yt-dlp (nothing is downloaded) and
  kept for an hour; **Refresh** looks them up again. `clipper trending` prints the same list.
- **Render:** renders the ticked clips. Jobs run one at a time and show progress, a time
  estimate and the log; they can be cancelled.
- **Clips:** watch and download the finished clips (switch between formats), covers and caption
  files, and copy the post text for TikTok, Instagram or YouTube. **Fix captions** lets you correct
  misheard words: the lines sit next to the clip's player, the line being spoken is highlighted as
  it plays, and clicking a line's time (or Ctrl+Enter while typing in it) plays just that line, so
  you can read along and catch mistakes. Changed lines are marked; on saving, the clip is rendered
  again with your text.
- **Edit:** opens a clip in the editor, where Claude's and clipper's proposed edit is the starting
  point and you change what you like (see below). **Apply changes** renders the clip again.

### The editor

Press **Edit** on a finished clip. The screen has the clip's script on the left, a preview in the
middle, tools on the right and a timeline at the bottom. Everything you change is kept per clip in
`work/<video_id>/edits/`, so a later re-render (new caption style, a fixed word) keeps your changes,
and **Reset to Claude's proposal** brings the original back.

- **Script:** the words of the clip in playing order. Claude's keywords are green; click any word to
  highlight it in the captions (and punch in on it), or click a green one to drop it. A `•` marks a
  pause or filler word clipper cuts out; click it to select that cut. **Add a section** picks
  sentences from the transcript: a stretch from before the clip is played first (a set-up), one after
  it extends the clip.
- **Preview:** the clip as it will be rendered: the framing (the window that follows the speaker,
  the split screen, or the whole frame), the captions with the spoken word lit up, the title card,
  your text cards and B-roll. Above it, **Layout** sets the framing of the selected segment
  (Auto, Fill, Split, Fit) and **Track** switches between following the people in the picture and
  showing the whole frame.
- **Timeline:** the top track holds your text cards, B-roll and extra punch-ins (drag to move or
  stretch them). The video track shows frames, the framing per segment ("Fill", "Split", "Fit") and
  the jump cuts as hatched stretches: click one and press **Keep this pause** to leave it in. Click a
  segment to select it; **split** (or `S`) cuts the segment at the playhead so each piece can get its
  own framing, and **delete** (or `Delete`) cuts the selected segment out of the clip. The loudness
  of the sound runs underneath. Space plays and pauses; the time shown is where you are in the
  finished clip, after the cuts.
- **Tools:** *AI enhance* shows what Claude proposed (score, hook, keywords, how many pauses are cut)
  with switches for the jump cuts, the framing of the whole clip, the punch-ins and the title card.
  *Caption* sets the caption style and position and lets you fix misheard words in the script.
  *Text* adds words on the picture. *Upload* holds the pictures, videos and music you upload.
  *Transitions* chooses a hard cut or a dip to black between the parts of a clip, and fades at the
  ends. *AI hook* lets you change the title the clip opens with, or asks Claude for five other
  angles. *B-Roll* shows an uploaded picture or video over the clip for a few seconds (the captions
  stay on top). *Music* mixes an uploaded track under the sound at the volume you set, faded out at
  the end.

### On your phone

```bash
clipper ui --phone
```

clipper then also answers other devices on your network and shows a QR code in the terminal
(and under **Phone** in the interface). Scan it with the phone's camera while on the same Wi-Fi;
after that, a home-screen bookmark is enough. On the phone you can paste links, upload videos
from the camera roll, review, render and download the clips. The work still runs on the computer,
so it has to stay on.

The link contains an access key, kept in `work/.ui-key`; without it, other devices only get a
"needs the access link" page. `clipper ui --phone --new-key` makes a new key and locks out old
links. If the phone can't connect, allow incoming connections for Python when macOS asks (or in
System Settings > Network > Firewall). Away from home, a VPN such as Tailscale gives the phone a
way back to the computer; then use the computer's Tailscale address in the link.

## Command-line options

| option | default | |
|---|---|---|
| `-n`, `--num-clips` | 3 | clips per video |
| `--min-len` / `--max-len` | 20 / 60 | clip length limits in seconds |
| `--model` | `opus` | Claude model that picks the clips (`opus`, `sonnet`, `haiku` or a full name) |
| `--prompt TEXT` | | what Claude should look for, e.g. `"funny moments"` or `"everything about pricing"` |
| `--from` / `--to` | | only use part of the video, e.g. `--from 10:00 --to 45:00` |
| `--no-earlier-parts` | | don't let Claude put earlier parts of the video (a joke's set-up, the question being answered) in front of a clip |
| `--new-clips` | | for a video clipper has seen before: ask for clips at moments Claude hasn't suggested yet, and make them alongside the clips already made |
| `--whisper-model` | `small` | model for the full transcript |
| `--caption-model` | `turbo` | bigger model that re-transcribes only the chosen clips, for accurate captions; `none` reuses the transcript |
| `--whisper-backend` | `auto` | `mlx` (Apple Silicon GPU) when installed, else `faster-whisper` (CPU) |
| `--language` | detect | spoken language, e.g. `en`, `de` |
| `--caption-language` | | translate the captions (and title), e.g. `English`; also writes a translated `.srt` |
| `--caption-style` | `bold` | `bold` (heavy white text, yellow pop), `clean` (lighter, no pop), `boxed` (text on a dark box) |
| `--font`, `--caption-size`, `--highlight-color`, `--uppercase` | | fine-tune the captions |
| `--caption-position` | `lower` | `lower` third or `middle` |
| `--no-title` | | don't show the clip title for the first seconds |
| `--format` | `9:16` | output shapes, comma separated: `9:16`, `4:5`, `1:1`, `16:9` |
| `--no-zoom` | | no automatic zoom-ins on the hook and Claude's keywords |
| `--progress-bar` | | a progress bar along the top |
| `--logo FILE`, `--logo-position` | top-right | your logo on every clip (a PNG with transparency works best) |
| `--watermark TEXT`, `--watermark-position` | bottom-left | your own text on every clip, e.g. `--watermark @yourname`; in the logo's corner it sits next to the logo |
| `--watermark-opacity` | 90 | how solid the watermark text and the logo are, in percent (10-100) |
| `--jump-cuts` | `on` | `on` cuts long pauses and filler words ("um", "äh"), `pauses` only pauses, `off` nothing |
| `--layout` | `auto` | two people in a shot: `follow` whoever talks, `split` screen, `auto` (split during back-and-forth, follow otherwise), `main` person only; `fit` never crops (the whole frame on a blurred background) |
| `--encoder` | `auto` | `auto` uses the Mac's hardware encoder (`videotoolbox`: much faster, slightly bigger files) when there is one, else `x264` (best quality per MB) |
| `--crf` / `--preset` | 20 / medium | x264 quality and speed |
| `--no-posts` | | don't write post text |
| `--download` | `sections` | `sections` takes only the sound at first, then just the video of the chosen clips (from the link or from your file); `full` downloads and converts the whole video first |
| `--work-dir` | `./work` | where results are kept |
| `--force STEP` | | redo STEP and every step after it |
| `--stop-after STEP` | | stop early, e.g. `--stop-after select` to see Claude's picks before rendering |

Steps are `ingest`, `transcribe`, `select`, `reframe`, `captions`, `render`.
