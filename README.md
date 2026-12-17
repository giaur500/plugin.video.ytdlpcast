# yt-dlp Cast (plugin.video.ytdlpcast)

Cast YouTube from the phone app to Kodi — or paste a link to any site yt-dlp supports into the
add-on's web page. Kodi shows up as a TV in the YouTube app; each video is resolved by
**yt-dlp** and played through **InputStream Adaptive** (or Kodi's own player for single files)
— streaming, seekable, with nothing written to disk.

Up to version 1.2 this add-on was only the playback back end for a fork of TubeCast. TubeCast
is no longer maintained, so since 2.0 the add-on receives casts itself and needs no other
add-on for it.

## Why

Kodi's YouTube add-ons each carry their own extraction code, and each stops working when
YouTube changes something on their side. yt-dlp exists to solve exactly that problem and
ships fixes continuously. This add-on is the thin layer that lets Kodi's player use it.

It is deliberately small: no browsing, no search, no library. The phone is the remote: it
picks the video, Kodi plays it.

## Casting from the YouTube app

Kodi becomes a "Watch on TV" device, the same way smart TVs without Chromecast built in do it:

1. **Finding Kodi.** The YouTube app searches the local network (SSDP), Kodi answers with a
   DIAL description, and the app lists it in its cast menu. Picking it hands Kodi a one-time
   pairing code, which Kodi registers with YouTube. From then on Kodi reports the YouTube app
   as running: the phone asks again right after it sends the first video, and on hearing
   *stopped* it leaves the session about ten seconds later.
2. **Or a TV code.** *Settings → Cast → Link with a TV code* shows a code to type into the app
   (*Settings → Watch on TV → Enter TV code*). This works when the phone is on another network
   or the local search does not reach Kodi — some Android TV boxes and mesh/guest Wi-Fi
   networks drop multicast.
3. **The session runs through YouTube** (the Lounge API): the phone sends commands — play this
   queue, pause, seek, volume, next — and Kodi reports back what it is doing, so the phone's
   progress bar and controls stay in step. The phone hears at once which video is loading
   (`nowPlaying`), not only once it plays: resolving a fresh video can take ten seconds and more.

Kodi keeps the same screen identity across restarts, so a phone linked once stays linked.
Since December 2026 YouTube also wants the screen's secret: it hands one out with a new
screen id (`generate_screen_id?enable_screen_id_secret_generation=true`) and refuses every
bind without it (`Invalid or missing screen id secret.`, HTTP 403). A screen saved before has
no secret and cannot get one, so 2.8.0 replaces it once and says so on screen: phones that find
Kodi on the network carry on, phones linked with a TV code need linking again.
While casting is on, Kodi therefore holds one long-lived HTTPS connection to youtube.com.

Each video the phone sends is played through `plugin://plugin.video.ytdlpcast/?video_id=…`,
the same path as any other caller, so everything below — yt-dlp, the manifest rewriting, the
subtitles — applies to casts too.

**Next to TubeCast.** Both can be installed, but the phone then lists two receivers for the
same box. They are told apart by name: this add-on calls itself `<Kodi's name> (yt-dlp)`, and
it uses its own device identity rather than TubeCast's. Disable one of them; the add-on says so
once if it finds TubeCast enabled.

**Log.** Phones connecting and leaving and the screen going online are always logged. Every
other step — discovery, pairing, each command from the phone (`<-`) and each report back
(`->`), the raw protocol — has its own switch under *Diagnostics*.

## Web interface

*Settings → Web interface → Enable the web interface* (off by default: it opens a port on the
network) serves a page on `http://<box>:50154` for any browser on the local network — the
exact address is shown right below the switch. The page:

* plays a pasted link at once, or adds it to the queue — a video or a whole playlist, from
  YouTube or any other site yt-dlp supports;
* shows what is playing: title, site, thumbnail, a seek bar, pause/resume, stop, ±10/30 s,
  previous/next, and the queue, where a click jumps to an entry;
* says how the request went: resolving, queued, playing — or yt-dlp's own reason when it fails
  ("…only works when logged-in");
* shows the log live: this add-on's lines and InputStream Adaptive's, filterable by area
  (`resolve`, `manifest`, `player`, `cast`, …) or problems only, and downloadable. Other
  add-ons' lines are never shown.

The page is plain HTML and JavaScript with no outside resources, in English or Polish after
the browser's language.

**Send any page from a desktop browser.** `http://<box>:50154/?play=<link>` plays the link at
once, so a bookmark with this location sends the page you are on to Kodi:

```
javascript:void(window.open('http://192.168.1.10:50154/?play='+encodeURIComponent(location.href)))
```

**Access.** Without a PIN (the default) anyone on the local network can use the page. *Require
a PIN* shows a six-digit PIN in the settings; a browser asks for it once and remembers it, five
wrong tries lock that address out for a minute, and *New PIN* signs every browser out. With or
without a PIN, a request that changes something must be JSON from the page itself, so a web
page open in some browser on the network cannot make Kodi play anything.

**Playlists.** A playlist link becomes a queue in Kodi's own video playlist, up to 200 entries,
each resolved only when Kodi gets to it — so the first video starts as fast as a single one.

## Other sites

yt-dlp extracts from well over a thousand sites. What the add-on does with the result:

1. an **HLS** manifest goes to InputStream Adaptive;
2. else a **DASH** manifest does;
3. else **separate picture and sound files** — Facebook's Full HD — go to it as an HLS master
   the add-on builds. Each file is fMP4 with its index (`sidx`) at the start, so one range
   request per file gives every segment, written as a byte-range playlist and served from
   `127.0.0.1`. AV1 files count only with *Allow AV1* on. With no file left, InputStream
   Adaptive disabled or a file that cannot be read, the single file below plays instead;
4. else the best **single file** with picture and sound plays in Kodi's own player — with
   the headers and cookies yt-dlp used, and seekable when the server allows ranges. Formats
   whose codecs yt-dlp does not know are allowed: Facebook and archive.org report none, and
   then the site's quality mark as yt-dlp passes it on decides (Facebook's "hd" over "sd");
5. else, for sites with no video at all, the best **audio** file.

**The manifest is rewritten for YouTube only.** Every rewriting step answers a YouTube quirk —
packed audio silent until the first seek, two duplicate audio groups, no default track,
machine-dubbed tracks. Other sites' manifests have none of these and play exactly as
published; the *Picture & sound* settings say so. Facebook's Full HD has no manifest to
rewrite: the one the add-on builds follows *Maximum resolution*, *Video codec* and *Quality
selection* as YouTube's does.

Checked on 2026-10-08, Facebook again on 2026-12-17:

| site | how it plays |
|---|---|
| YouTube | HLS, rewritten per *Picture & sound* |
| Dailymotion | HLS as published |
| Facebook (public videos) | separate picture and sound up to 1080p (VP9; some videos AV1 only), as an HLS master the add-on builds — no login needed. Otherwise the "hd" file: 720p H.264, picture and sound in one MP4 (its "sd" is 360p). Some links fail inside yt-dlp ("Cannot parse data") |
| archive.org | the largest file (e.g. AVI 720p), with the site's cookies |
| Vimeo | needs an account — yt-dlp says so, and the web page shows it |

Sites that need an account, private and group videos do not play: the add-on does not log in.

## How it works

1. yt-dlp resolves the page. **Nothing is downloaded** — extraction only turns a URL into
   stream URLs.
2. The add-on picks the **HLS master manifest** YouTube publishes for VOD. That single URL
   already lists every quality variant and carries the audio track, so there are no separate
   video and audio streams to stitch together.
3. The manifest goes to InputStream Adaptive, which handles bitrate switching and seeking.

Seeking works because the media playlist maps the whole timeline onto individually
addressable segments — a 33-minute video is roughly 333 segments of about 6 seconds. Jumping
to any position costs one segment fetch, not a download of everything before it.

This matters more than it sounds: modern YouTube videos usually offer **no muxed format at
all** (`yt-dlp -f b` fails outright on many of them), so the naive "resolve to one URL and
play it" approach does not work. The HLS manifest is what makes a single-URL handoff possible.

## Fresh videos

YouTube serves a video before everything around it is ready, in three ways the add-on has to
live with:

* **A live stream that has just ended.** Until YouTube has processed it (half an hour after an
  81-minute stream) yt-dlp offers no manifest and no file, only numbered fragments: `url&sq=0`,
  `url&sq=1`… each a complete fMP4 of five seconds. The add-on writes the playlists itself: the
  H.264 formats the *Picture & sound* settings keep, and the fMP4 audio. Minutes after the end
  single fragments may not answer yet; when the very first ones do not, the stream starts a few
  seconds in. YouTube's own HLS manifest for such a stream, which yt-dlp hides unless asked, covers
  only the last four hours.
* **A nearby server without the video.** Minutes after an upload the server YouTube names may
  hold every request for half a minute and then answer 503, while InputStream Adaptive waits
  without a word. For a video under two days old the add-on therefore tries the first and a
  middle segment of one variant, four seconds each. If they do not arrive it tries them through
  the next server in the same URL (`mn`), and if that one delivers, the video and the fMP4 audio
  come through it. If no server delivers, the screen says YouTube is still preparing the video
  and playback goes ahead anyway. With *Rewrite the manifest* off there is no such check.
* **yt-dlp's own format test is switched off** (`check_formats`). It tries one format of a fresh
  video, in a temporary file, for yt-dlp's own choice; InputStream Adaptive gets the whole
  manifest whatever the answer, and neither case above ever reaches it.

## "Sign in to confirm you're not a bot"

Now and then YouTube answers a video with *Sign in to confirm you're not a bot*. It restricts the
address, not the add-on: every client gets it, the YouTube app included, and on the same address
it passes again within minutes or hours (yt-dlp #18146, #10128). The add-on does two things:

* **It keeps YouTube's guest cookies between plays**, in `youtube-guest-cookies.txt` in its data
  directory, the way a browser keeps them. Before, every play was a new guest, which is what a
  bot looks like from one address. Only a guest's cookies: with an account's (`LOGIN_INFO`,
  `SAPISID`…) yt-dlp would switch to clients that need a JavaScript runtime, so a file that has
  any is replaced by a new guest. The log notes the guest session's age (`resolve:`).
  *Settings → yt-dlp → New YouTube guest identity* forgets the session, after asking: the next
  video starts as a new guest.
* **A refusal gets one more try** five seconds later, with the same guest session and a second
  client (`ios_producer` next to `visionos`). If that is refused too, the screen says so in
  Kodi's language and suggests waiting, or restarting the router for a new IP address. Every
  refusal is a warning line in the log, so how often it happens can be counted.

Considered and left out: signing in with an account (yt-dlp needs a JavaScript runtime for every
client that takes account cookies, and Google may block the account), PO tokens (they do not
help when every client is refused), a proxy (YouTube binds the media URLs to the address that
asked, so the whole stream would have to go through it).

## Requirements

Kodi 21 Omega or Kodi 20 Nexus: CoreELEC, LibreELEC, Android. Not Windows: Kodi ships Python
3.8 there, which yt-dlp no longer runs on.

| add-on | why |
|---|---|
| `inputstream.adaptive` | the demuxer; built into CoreELEC and LibreELEC, shipped with Kodi for Android |
| `script.module.certifi` | the CA bundle for HTTPS, in the official Kodi repository |

yt-dlp itself is **not** a dependency: the add-on ships a copy and keeps it current on its own.
Nor is TubeCast: casting is built in.

InputStream Adaptive has to be enabled. Kodi skips a disabled one without a word and plays the
manifest itself, in the lowest quality; the add-on says so on screen and in the log.

## Installation

Download `plugin.video.ytdlpcast-<version>.zip` from the
[latest release](https://github.com/giaur500/plugin.video.ytdlpcast/releases/latest) and install
it from zip. Kodi fetches `script.module.certifi` from its official repository by itself;
on a box without access to it, install that module's zip first.

Releases are built by GitHub Actions (`.github/workflows/release.yml`) when a tag `vX.Y.Z`
matching `addon.xml`'s version is pushed. It is the same build as on a desktop
(`.github/build.sh`: XML, compilation, a Python 3.11 grammar check), with the current yt-dlp
stable bundled and a `.sha256` file next to the zip; the release notes are the version's
`<news>`. *Actions → Release → Run workflow* builds a test zip instead, kept with the run for
30 days.

## Keeping yt-dlp current

A stale yt-dlp is the one thing that reliably breaks playback, because YouTube keeps changing
what extraction has to cope with. So the add-on updates yt-dlp itself, straight from the yt-dlp
project — no third-party Kodi module, no repository to keep enabled.

yt-dlp's release asset named plain `yt-dlp` is not a native binary: it is a shebang line
followed by a ZIP of the package's Python sources, which Python can import directly. The add-on
downloads that file, checks it, and puts it on `sys.path`.

* **When**: a minute after Kodi starts, then once a day, in the background service — never
  during playback. *Update automatically* switches this off; yt-dlp then changes only by hand.
* **By hand**: **Settings → yt-dlp → Check for updates now** shows the version in use and the
  newest one on the channel. When there is a newer one, *Update* downloads, checks and compiles
  it with a progress dialog, and a final message says whether it is ready — the next playback
  then uses it. *Cancel* leaves everything as it was.
* **Channel**: *Nightly* (default) is built every day from the project's main branch, and
  fixes for YouTube changes land there first. *Stable* is released less often; yt-dlp promises
  a release at least every 90 days.
* **Checks before a new file is used** — nothing from it is executed:
  the SHA-256 against the release's own `SHA2-256SUMS`; the minimum Python it declares; and a
  parse of every source file with the running interpreter's grammar. A release that fails is
  rejected, remembered so it is not downloaded again, and the current version stays.
* **Why the Python check matters**: Kodi 20 and 21 ship Python 3.11, and yt-dlp drops old Pythons
  over time (3.9 went in 2025-10). When it drops 3.11, the add-on keeps the last compatible
  version instead of downloading one that cannot run — playback keeps working, it just stops
  getting fresher, and the log says so.
* **What runs**: *Settings → yt-dlp* shows the version in use (downloaded or the bundled copy,
  and the channel) and when and how the last check went.
* **Compiled once**: every plugin call is a fresh Python interpreter, and importing from the
  archive would compile about a hundred yt-dlp modules from source each time — seconds per
  playback on an ARM box. So the service extracts each version it will use and byte-compiles it
  once, in the background (after an update, and for the bundled copy at start); playback then
  loads the compiled files. Until that is done, the archive is used as before.
* **No `\N{…}` escapes**: before anything compiles yt-dlp, the add-on rewrites the `\N{NAME}`
  escapes in its string literals as `\uXXXX`. Python 3.11, in Kodi 20 and 21, decodes `\N{}`
  through a pointer kept for the whole process, set by the first interpreter that needs it;
  Kodi ends that interpreter after the plugin call, and the next `\N{}` anywhere in Kodi then
  crashed it.
  Python 3.12 fixed this; until Kodi ships it, no `\N{}` is ever decoded here.
* **`datetime.strptime` across calls**: Python 3.11 also keeps, process-wide, the `_strptime`
  module of the first interpreter that calls `datetime.strptime`. Once Kodi ends that
  interpreter the module is emptied, and every later `strptime` anywhere in Kodi raises
  `'NoneType' object is not callable` — yt-dlp calls it for every video with an upload date, so
  only the first resolve after a restart worked. The service calls it first, from an
  interpreter that lives as long as Kodi; should another add-on have got there first, the
  plugin gives its own interpreter a `datetime` whose `strptime` uses its own `_strptime`.
  Some boxes never showed this: a long-lived service of theirs happened to call it first.
* **Temporary files**: Python's `tempfile` is pointed at `<Kodi temp>/plugin.video.ytdlpcast/tmp`
  on every platform. Left alone it looks for `/tmp`, `/var/tmp`, `/usr/tmp` and the working
  directory, none of which Android lets Kodi write to, and whatever in yt-dlp asks for a temporary
  file then fails with `No usable temporary directory found`.
* **Storage**: `addon_data/plugin.video.ytdlpcast/ytdlp/`, one archive per version, never
  overwritten in place (zipimport caches a ZIP's directory per path), current and previous
  kept, plus the compiled directories of the copy in use and of the bundled one. The copy
  shipped in the add-on (stable) is used until the first download succeeds, so the very first
  playback works offline too.

The checksum guards against a corrupted download, not against a compromised release: trust
ends at the yt-dlp project's GitHub releases, as it did with any repackaged module.

## Diagnostics

Without any switch the add-on writes little to `kodi.log`: warnings, errors, and one summary
line per playback (`play <id>: yt-dlp <version> (<source>), HLS, manifest rewritten, subtitles
pl, seek 0s, ready in 3.0 s`), per update check and per phone connection.

For more, *Settings → Diagnostics* has a switch per area. The tab is shown only at the
**Expert** settings level, and every switch is off by default. Each writes at INFO level —
which Kodi 20 and 21 log without their own debug mode — under its own prefix,
`[plugin.video.ytdlpcast] <area>:`, so one `grep` isolates an area:

| switch | prefix | what it adds |
|---|---|---|
| Enable all diagnostics | — | every switch below at once, for a complete log to report a problem with |
| Resolving the video | `resolve:` | yt-dlp's progress, the time it took, and what YouTube offered: HLS manifest or not, resolutions and codecs, audio tracks, subtitles |
| yt-dlp verbose mode | `ytdlp:` | yt-dlp's own verbose output: versions, Python, OpenSSL, certifi, JavaScript runtimes, YouTube clients |
| Manifest rewriting | `manifest:` | variants and audio groups before and after each filter, the fMP4 audio swap, the served URL; keeps the original manifest as `<id>.original.txt` next to the rewritten one |
| Manifest server requests | `manifest/server:` | every request InputStream Adaptive makes to the loopback server |
| Subtitle downloads | `subtitles:` | uploaded and automatic tracks, what is downloaded, sizes and times, how long drawing the automatic captions took |
| Kodi player | `player:` | decoder and whether it runs in hardware, pixel format, resolution, audio decoder; quality changes; every stall to buffer with its length (told apart from buffering after a seek); a summary at the end |
| HTTP requests of the add-on | `http:` | every request the add-on itself makes, with status, size and time, and once the CA bundle in use. Query strings and googlevideo signature segments are left out |
| yt-dlp updater | `updates:` | which file is used, and each step of a check: checksum, download, validation, clean-up |
| Cast events | `cast/…:` | discovery answers, pairing, the session, every command and report |
| Cast: raw protocol traffic | `cast/raw:` | the protocol as received and sent, position reports and keep-alives included |
| Local network discovery: every packet | `cast/discovery:` | every SSDP packet that arrives and the headers of each DIAL request — "the phone does not see Kodi" |
| Background service | `service:` | start-up and shutdown timing, settings changes as applied, the update schedule |
| Web interface requests | `web:` | every request to the web page: browser address, method, path, status |

The *Kodi player* switch runs a small watcher in the service only while it is on. It follows
only what this add-on resolved: the plugin marks each item right before handing it to Kodi.

## Usage

From the phone: open a video in the YouTube app, tap the cast button, pick
`<Kodi's name> (yt-dlp)`. From any browser: the web interface above.

From Kodi itself — a keymap, a favourite, another add-on:

```
RunPlugin(plugin://plugin.video.ytdlpcast/?video_id=7NU_Kr0CXTs&seek=0)
```

Parameters:

| parameter | meaning |
|---|---|
| `video_id` | YouTube video id |
| `url` | full URL, used instead of `video_id`; anything yt-dlp supports (a playlist link plays its first video) |
| `seek` | start position in seconds |
| `start_offset` | accepted as an alias of `seek`, for Tubed-shaped URLs |

## Settings

### Cast

* **Receive casts from the YouTube app** — on by default. Off stops the receiver entirely:
  nothing listens on the network and no connection to youtube.com is kept.
* **Name shown on the phone** — empty by default, meaning Kodi's own name followed by
  "(yt-dlp)", e.g. "CoreELEC (yt-dlp)".
* **Discoverable on the local network** — on by default: answers the app's search (SSDP on
  UDP 1900, DIAL over HTTP on a port the system picks). Off leaves only the TV code.
* **Link with a TV code** — shows a code for *Settings → Watch on TV → Enter TV code* in the
  app, until a phone links, the dialog is cancelled or five minutes pass.

### Web interface

* **Enable the web interface** — off by default.
* **Address** — read-only: where to open the page.
* **Require a PIN** — off by default; **PIN** (read-only) and **New PIN** appear when it is on.
* **Port** — `50154` by default (advanced level).

### How the picture and sound settings work

The add-on never asks yt-dlp to choose a format — InputStream Adaptive picks the variant. So
the picture and sound settings work by **rewriting the HLS master manifest** before it is
handed over. The rewritten copy is served to InputStream Adaptive from a tiny HTTP server on
`127.0.0.1` that the add-on's background service runs for as long as Kodi does. A local file
path is not an option: InputStream Adaptive does not accept one, Kodi falls back to its own
demuxer, and that plays the first variant only, without audio groups or seeking (that was
version 1.1.0's bug).

Whenever the rewrite cannot be delivered — switched off, server not running, manifest fetch
failed, nothing changed — the add-on hands over YouTube's original URL, exactly as 1.0 did.

### Picture & sound (YouTube, Facebook)

* **Rewrite the manifest** — on by default; the master switch for everything below. Off means
  YouTube's manifest untouched, no local server involved.
* **Maximum resolution** — *No limit* (default), 2160p, 1440p, 1080p, 720p, 480p. Variants
  above the limit are removed; within it InputStream Adaptive still adapts. A portrait video
  counts by its shorter side: a 1080x1920 Short or Reel is 1080p.
* **Video codec** — *Auto* (default), *H.264 only*, *VP9 only*. YouTube offers both codecs up
  to 1080p and VP9 alone above it, so *H.264 only* caps playback at 1080p, and *VP9 only* needs
  hardware VP9 decoding. A choice that would leave nothing to play is ignored rather than
  obeyed. Facebook's Full HD is VP9 or AV1, so with *H.264 only* Facebook plays its 720p
  H.264 file.
* **Allow AV1** — off by default. Facebook sends some videos in Full HD only as AV1, which many
  boxes cannot decode in hardware (the S905X3 among them; decoded in software, Full HD is likely
  to stutter). Off, those videos play as Facebook's 720p H.264 file; turn it on only on a device
  with a hardware AV1 decoder. It does not depend on the switch above. YouTube's streams have
  no AV1.
* **Quality selection** — *Adaptive* (default) keeps every allowed variant and lets
  InputStream Adaptive switch by measured bandwidth. *Best available* keeps only the tallest,
  highest-bitrate variant that passed the codec and resolution settings, so playback starts
  at that quality instead of ramping up from 240p — and buffers rather than adapts if the
  connection cannot carry it. Together with the codec and resolution settings this reads as:
  "these are the codecs my device decodes, these resolutions are allowed, now give me the
  best of that".
* **Audio track** — *fMP4 (fixed)* (default) or *As published*. InputStream Adaptive on
  Kodi 21 starts YouTube's packed-ADTS HLS audio **silent until the first seek** — the audio
  demuxer only gets its PTS offset on a segment change, so the first packets are never
  selected until any seek triggers one. The fix replaces the audio with YouTube's DASH AAC
  track (itag 140) rebuilt as an fMP4 byte-range playlist, which the same fragmented reader as
  the video plays from the first frame. Confirmed working on CoreELEC Omega. *As published* keeps YouTube's own audio for
  diagnosis. This also collapses the old duplicate-audio-group and dubbing issues: the fMP4
  track is a single AAC-LC rendition, chosen in the video's original language. When the swap
  cannot be made (no itag 140, as on live streams, or an unreadable `sidx`), YouTube's own
  audio is trimmed instead: one AAC-LC group, machine-dubbed tracks dropped.

### Subtitles

* **Download subtitles** — on by default. Downloads **one** subtitle track, as
  `<video id>.<lang>.srt` (or `.vtt`, or `.ass` for automatic captions) in Kodi's temp
  directory, handed to the player with `setSubtitles()`.
* **Subtitle language** — *Kodi's interface language* (default) or one of 38 languages.
* **Fallback language** — *English* (default), another language, or *None*.
* **Automatic captions when the author added none** — on by default.
* **Automatic captions look** — *As on YouTube* (default) or *Plain lines*; see below.

The track is the author's in the subtitle language; when the video has none, the author's in
the fallback language; then YouTube's **automatic captions in the video's own language** —
the ones its page shows as *auto-generated*, which is all most videos have; **then the first
track the author uploaded**, whatever its language — the settings' help says so too. A track that fails to download is replaced by the
next candidate; a `429 Too Many Requests` ends the attempt, since YouTube then refuses this
client rather than one track. YouTube's codes are matched by primary language (`en` takes
`en`, then `en-GB`), its withdrawn `iw` counting as Hebrew.

Kodi reads the language from the file name, so the track is labelled in the OSD. Nothing is
searched for on disk: the file is attached to the playing item.

**Automatic captions are drawn as YouTube draws them.** YouTube writes them for a window of
two rows that rolls up: each line lasts until the line after next begins, every word has its
own time, and a newline appended to the window pushes the older line up. Its SRT turns that
into cues overlapping the next by about two seconds; Kodi hands each to libass as an event of
its own, and libass stacks overlapping events by collision — the newer line above the older,
after a seek in no particular order (Kodi's `DVDSubtitlesLibass.cpp` says so). Its WebVTT has
the word times as `<00:00:02.600><c> to</c>`, which Kodi's WebVTT reader ignores. So the
add-on fetches them as **json3**, the format YouTube's own player reads (srv3 by another
name; YTSubConverter documents its attributes), and draws them itself (`youtube_captions`):

* The window is followed through time. Whenever a word appears or a line comes or goes, what
  the window shows until the next change becomes one ASS event: the words appear as they are
  spoken, the older line stays above the newer, and no two events of a window overlap —
  nothing is left for libass to stack. No karaoke tags, so Kodi's *Override ASS styles* still
  works.
* YouTube's placement: the window's anchor point at its position, mapped as the player maps it
  (`0.96 × value + 2` %); a window too wide for a large font moves in, once, so it never jumps.
  Pens become ASS tags: bold, italic, underline, colours and opacity, background, edge types
  when the background is off, size, font family.
* White text on a 75 % black box, as on YouTube, at **Kodi's own subtitle font size**
  (`subtitles.fontsize` on Kodi's 1080-line canvas, as Kodi draws its text subtitles).
* *Plain lines* draws the same windows as SRT instead: whole lines, two at a time, the older
  above the newer, never two cues at once — in Kodi's own subtitle style and position. It is
  also what comes out if drawing the window ever fails; the track is never fetched twice.

The author's own tracks keep YouTube's SRT exactly as before: they show well as they are, and
drawing them would take Kodi's subtitle style and position away from them.

Machine-*translated* captions are never used: YouTube refuses them (HTTP 429) to anything but
a browser — yt-dlp marks every subtitle track for browser TLS impersonation (`curl_cffi`),
which no Kodi add-on can ship. The author's tracks and the original automatic captions
download like any file, and the one track is fetched alongside the manifest.

**YouTube's own subtitle renditions are removed from the manifest.** Its HLS master lists two
dozen of them (`hls_timedtext_playlist`); left in, Kodi offered them all next to the
add-on's track, and the one picked was fetched by InputStream Adaptive, which answers a 429
with a retry every second for the rest of the film. That traffic got the box's address
blocked for every subtitle request — Google's *Sorry…* page, the add-on's own track included,
while the browser, with its cookies and token, still shows subtitles. Since 2.5.0 the add-on's
single request is all YouTube sees, and a 429 ends it — the renditions go even with
*Rewrite the manifest* switched off, and without the service's server the plugin serves the
manifest itself rather than hand InputStream Adaptive YouTube's. **After a 429 the add-on asks
YouTube for no subtitles for 30 minutes**: every request during a block only feeds it, so the
next videos play without subtitles and the log says until when. Up to 2.3.0 every uploaded track was downloaded and Kodi chose: a talk with fifty
languages meant fifty requests on every playback, enough on their own to draw a 429.

### Playback

* **Fall back to a progressive stream** — if no HLS manifest is offered, play the best single
  file carrying both video and audio. Rarely helps on YouTube, since such formats mostly no
  longer exist; useful for other sites.
* **Always send the manifest_type property** — off by default. InputStream Adaptive 20
  (Kodi 20 Nexus) opens no manifest without it, so there it is sent automatically; version 21
  detects the type itself and only warns about the property. Enable only if a build refuses
  the manifest with a manifest type error.
* **Local manifest server port** — `50153` by default (`plugin.video.youtube` uses 50152).
  The server listens on loopback only and serves nothing but `.m3u8` files from one
  directory; it restarts by itself when the port is changed. If the port cannot be bound, the
  service logs why, and each playback serves its own manifest from the plugin call instead, on
  a port the system picks, until InputStream Adaptive has fetched it (30 s at most).

## Launching it from the Kodi UI

The add-on is a playback back end, not a browsable source, so opening it from Add-ons has
nothing to list. Instead of failing, it opens its settings and leaves a single "Open settings"
entry behind. The directory is ended as *succeeded* deliberately: failing it makes Kodi log an
error, bounce back to the previous folder and let the caller raise an error dialog.

Settings and messages are translated to Polish; English is the source language.

## Limitations

* **Available formats come from yt-dlp, not from this add-on.** Which resolutions and codecs
  a given video offers is decided by yt-dlp and by what YouTube publishes for it. The settings
  above can only narrow that list, never extend it.
* **Only the manifest is served locally.** The rewritten playlist sits in Kodi's temp
  directory and is served from `127.0.0.1`; the segment URLs inside it are YouTube's absolute
  ones, so no media is proxied. The summary line of each playback says `manifest rewritten`
  when this path is in use; *Manifest rewriting* diagnostics add the served URL.
* **VOD only in practice.** Live streams work, but seeking backwards is limited to whatever
  DVR window the broadcaster provides — a server-side limit, not one imposed here.
* **JavaScript runtime.** yt-dlp warns that YouTube extraction without a JS runtime (deno,
  bun, node, quickjs) is deprecated. As measured, the HLS path currently resolves identically
  with and without one; if that changes, a runtime will have to be installed alongside.

## Development

Logging goes through one logger per area (`diag.py`, no Kodi needed); `kodilog.py` writes them
to `kodi.log` and sets each one's level from its Diagnostics switch.

Everything that can be is kept free of `xbmc` imports, so it runs on a desktop without Kodi:
`resolver.py` (resolution), and on the cast side `cast_protocol.py` (stream parser, queue),
`cast_lounge.py` (identity, session, long poll), `cast_discovery.py` (SSDP, DIAL) and
`cast_receiver.py` (what each command does). `cast_kodi.py` connects them to Kodi's player.
Kodi delivers Player and Monitor callbacks only to the thread that created them, so one
controller thread owns the player and every change of cast state; the network threads only
queue what they receive.

The project's `scripts/` directory has a test for each of these — the Kodi side runs against
small stand-ins for Kodi's modules — and a harness that runs the
receiver on a desktop against YouTube: a phone can cast to it while a fake player prints what
Kodi would do, or a fake phone links with a TV code and casts a video, so the whole path
through YouTube is checked without a phone in hand.

## Credits

The cast receiver started as a port of [TubeCast](https://github.com/enen92/script.tubecast)
by enen92, whose SSDP code comes from [Leapcast](https://github.com/dz0ny/leapcast), with the
startup and connection fixes from [Serph91P's continuation](https://github.com/Serph91P/script.tubecast).
The persistent screen and token refresh follow
[yt-cast-receiver](https://github.com/patrickkfkan/yt-cast-receiver). Along the way the port
dropped its two module dependencies (bottle, requests) and fixed a token refresh that never
ran, sessions that kept the previous one's command counter, and a device id shared by every
install.

## License

MIT; TubeCast's MIT notice is included in `LICENSE.txt`.
