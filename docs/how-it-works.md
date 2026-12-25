# How clipper works

[Back to the README](../README.md)

clipper runs in six steps. Each step saves its result in `work/<video_id>/`, so a rerun skips
anything already done. Changing only `--num-clips`, for example, reuses the download, the
transcript and Claude's proposals.

**1. Ingest** (`ingest.py`). clipper starts with just the sound: that's all the next two steps
need. For a link, yt-dlp downloads only the audio, in a smaller version that's plenty for speech
recognition. For a file on your computer, ffmpeg copies its sound out in seconds (the clips are
later cut from the original, so leave it where it is until you're done). The picture is taken
later and only for the clips (plus 3 seconds around each): ffmpeg reads just that stretch of the
stream or file, converts it to H.264 at a constant frame rate (at most 1080p), and the section's
sound is matched against the full audio track so captions and cuts line up exactly. While one clip
is being made, the next ones are fetched in the background. For a two-hour podcast that means a
few minutes of video instead of gigabytes, and no conversion of the whole thing. `--download full`
downloads and converts the whole video up front instead. The sound is saved as a 16 kHz mono file
for the speech recognizer. Playlists are expanded into their videos.

**2. Transcribe** (`transcribe.py`). Whisper writes down what's said, with a start and end time
for every word: mlx-whisper on an Apple Silicon GPU, or faster-whisper on the CPU (the `small`
model runs at about 7–10x real time there, so a 20-minute video takes 2–3 minutes).

**3. Select the clips** (`select.py`, `audio.py`). This is where Claude comes in.
- The transcript is split into sentences and sent to Claude with timestamps, one per line (only
  the part between `--from` and `--to`, if given, and with your `--prompt` saying what to look for). Lines
  carry cues from the audio: `[loud]`, `[+1.8s non-speech sound]` (often laughter or applause)
  and `[pause 2.1s]`, so Claude also notices reactions, not just words.
- Acting as a short-form video editor, Claude proposes clips, each with a title, the opening hook
  line, 1–3 keywords to highlight and the kind of moment (joke, story, hot take, insight,
  confession, roast, relatable). A clip has to make sense on its own, not depend on anything only
  visible on screen, and have a real ending; anything else isn't proposed at all. Each clip then
  gets four 0–10 scores for what viewers actually do: **hook** (would a stranger stop scrolling in
  the first 3 seconds?), **payoff** (does the last line land?), **reaction** (laugh, "wait, what?",
  share, argue in the comments) and **pace** (no rambling). The 0–100 score is
  `hook × payoff × (0.6 × reaction + 0.4 × pace) / 10`: hook and payoff multiply, so a weak opener
  or a clip that trails off can't be made up for elsewhere. Laughter or applause heard after a line
  counts as evidence for payoff and reaction.
- Long videos are sent in overlapping 15-minute chunks (the overlap is longer than the longest
  clip, so no moment gets cut in half), up to four at the same time. Claude then sees all
  candidates together, ranks them against each other (with some variety in the kinds of moment at
  the top), scores them again on one common scale and marks any that repeat the point of a better
  one. That ranking decides the final order.
- Some moments only land because of something said earlier: the set-up of a joke or a callback, the
  question being answered, the name the punchline depends on. Claude can then add up to three short
  **earlier parts** to a clip. They are played first, in Claude's order, and the clip follows straight
  after, without the minutes in between. The same works for a montage of short moments on one theme.
  Earlier parts count towards the clip's length and are aligned to whole sentences like the rest; one
  that runs straight into the clip just makes it start earlier. Each part's video is fetched on its own,
  framed on its own, and the parts are rendered into one clip with one set of captions. Claude only uses
  earlier parts from the same 15-minute chunk it is looking at. `--no-earlier-parts` (or the checkbox in
  the web interface) turns this off.
- clipper moves each start and end to the nearest sentence boundary so no word is cut off. If a
  clip then runs too long, Claude chooses which sentences to keep (so the punchline survives);
  if it's too short, code adds the next sentence. Where clips overlap or repeat each other, the
  higher-scoring one wins. If too few survive, Claude is asked for more.
- Asking for new clips later (`--new-clips`, or **Find new clips** in the web interface) starts a
  new search that tells Claude which moments were already suggested or made, so it looks elsewhere.
  Every suggestion is kept in `select.json`.
- Requests go through the `claude` command-line tool, so they use your subscription. Each answer
  must match a fixed JSON format; if it doesn't, the validation error goes back to Claude in the
  same conversation and it tries again.

**4. Reframe to vertical** (`reframe.py`). A 16:9 frame becomes 9:16 by cutting a tall window out
of it. clipper finds camera cuts and looks for faces 5 times a second. In each shot it follows the
main person (the biggest face, on screen most often) like a calm camera operator: it ignores small
head movements and eases over in one smooth move when the person really shifts. When two people
share a shot, it watches whose mouth moves while someone is speaking: it cuts to that person, or,
while they go back and forth, stacks both in a split screen. Shots without a clear face (a title
card, a wide shot) show the full frame over a blurred copy of itself.

**5. Captions** (`transcribe.py`, `edit.py`, `captions.py`). Each chosen clip is transcribed again
with a bigger model, because misheard words in captions are what viewers notice. Jump cuts remove
long pauses and filler words, but only where the audio is really quiet, so laughter or words
Whisper missed are never cut. Words are grouped into lines of 2–4 that never run across a sentence
and fit the frame; the word being spoken lights up with a small pop and Claude's keywords stay in
a second colour. The clip's title is shown at the top for the first seconds. Captions sit in the
lower third, above where TikTok and Instagram put their own text and buttons. With
`--caption-language`, Claude translates each sentence and its time is spread over the translated
words. Corrections made in the web interface replace the transcribed words. A `.srt` caption file
is written for each clip as well.

**6. Render** (`render.py`, `posts.py`). ffmpeg decodes the clip frame by frame; Python builds each
frame (window, split screen or blurred background), zooms in a little on the hook and on Claude's
keywords, draws the logo and progress bar, skips the frames removed by jump cuts, and hands the
rest to a second ffmpeg, which burns in the captions, adds the matching audio and writes the MP4
(with the Mac's hardware encoder when there is one):
1080×1920 for 9:16, 1080×1350 for 4:5, 1080×1080 for 1:1, 1920×1080 for 16:9. Each format gets its
own framing (split screen only in the tall ones). A cover image and post text for each platform
are written alongside.

## The work folder

```
work/creators.json     the creators you clip for (Creators in the web interface)
work/<video_id>/
  meta.json            size, frame rate, duration, title
  video.mp4            the whole video, converted (only with --download full)
  audio_source.*       the downloaded sound (links)
  thumb.jpg            the video's thumbnail (links)
  audio.wav            16 kHz mono audio
  transcript.json      every word with its start and end time
  select.json          Claude's proposals, trims, scores and ranking (earlier searches too)
  clips.json           Claude's picks
  review.json          your picks from the web interface
  posts.json           post text per clip
  edits/<clip id>.json your changes to a clip from the editor (and <clip id>.hooks.json, Claude's hook ideas)
  clips/<start>-<end>/ per clip: section.mp4 (just this part of the video), words.json,
                       words_edited.json (your caption fixes), and per format (9x16/, 1x1/, …):
                       reframe.json, captions.ass, clip.mp4, cover.jpg
  clips/<start>-<end>+<id>/  a clip with earlier parts: its captions, caption fixes and render
                       (each part's section, words and framing are in the part's own folder)
  output/              the finished clips, covers, caption files, post text and clips.json
work/_uploads/         files uploaded through the web interface (videos to clip, logos, B-roll, music)
```

Per-clip results are stored by time range, so a clip that's still selected after you change
options isn't analysed or rendered again. Delete a video's folder to start over completely.
