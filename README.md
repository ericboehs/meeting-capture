# meeting-capture

Live transcripts of your macOS video meetings, written to disk as they happen.

Conferencing apps show live captions but throw them away — Teams keeps roughly
three lines on screen and drops the rest. Microsoft Graph will sell you a
transcript, but only after the meeting ends, only if the organiser enabled
recording, and never in real time. `meeting-capture` reads the captions off the
screen through the macOS Accessibility API and appends them to a file, so the
transcript exists the moment the words are spoken.

It runs as a launchd agent: join a meeting and it starts recording, leave and it
closes the file. Nothing to remember, no button to press.

```
$ meeting-capture
[2026-08-24T14:40:24-05:00] meeting-capture: joined "Weekly Sync" in Microsoft Teams (pid 32731)
[14:40:28] Ada Lovelace: Morning everyone, let's get started.
[14:40:35] Grace Hopper: I pushed the caching fix last night.
[14:40:43] Ada Lovelace: Nice, did the p99 move? ▍
```

The last line updates in place as the sentence is spoken, then scrolls up when
it's final.

**Supported:** Microsoft Teams, Zoom, Slack huddles, and Google Meet installed
as a Safari web app (alpha — tried only in a one-person call).

## Install

Requires macOS and the Swift toolchain (`xcode-select --install`).

```sh
git clone https://github.com/ericboehs/meeting-capture
cd meeting-capture
./bin/meeting-capture-install
```

This compiles `bin/meeting-capture` to `~/.local/bin/meeting-capture-daemon`,
installs a launchd agent, and starts it. It will then tell you to grant
Accessibility permission, which you have to do by hand:

**System Settings → Privacy & Security → Accessibility → `+` →
`~/.local/bin/meeting-capture-daemon`** (⇧⌘G in the picker to type the path)

```sh
launchctl kickstart -k gui/$UID/com.ericboehs.meeting-capture
tail -f ~/.local/state/meeting-capture/launchd.log
```

The agent runs with `--auto-captions --popout-captions --popout-chat
--people-snapshot --slides`. To add flags, list them in
`~/.config/meeting-capture/daemon-flags`; the installer reads that file on
every install, so they survive rebuilds. Several flags may share a line, and
`#` starts a comment:

```sh
# ~/.config/meeting-capture/daemon-flags
--slack-caption-language fr
--skip-empty-meetings
```

Uninstall with `./bin/meeting-capture-install uninstall`.

Installing, uninstalling and reauthorizing all restart the daemon, which
would split a meeting being recorded into two transcripts. So while one is
being recorded they refuse, naming the transcript; pass `--force` to go ahead
anyway.

### Granting once instead of after every build

macOS ties an Accessibility grant to the binary's code signature. Ad-hoc signing
produces a new signature on every build, so each rebuild silently revokes the
permission and the daemon exits with `no Accessibility permission`.

Making a signing identity once fixes that for good:

```sh
./bin/meeting-capture-install signing-cert   # asks for your login password
./bin/meeting-capture-install                # rebuild, signed with it
```

It creates a self-signed certificate trusted for code signing only, which turns
the requirement macOS remembers into something stable:

```
designated => identifier "meeting-capture-daemon" and certificate leaf = H"bbab…"
```

The same binary keeps satisfying that no matter how often you rebuild. A
Developer ID does the job too, via `MEETING_CAPTURE_SIGN_ID`.

You still have to grant permission once after switching (the stored requirement
changed): run `./bin/meeting-capture-install reauthorize`, **remove** the
existing `meeting-capture-daemon` row, then drag the revealed binary in.
Re-adding on top of the old row just re-registers the dead requirement.

## Usage

Run it with no arguments and it does the useful thing: if the agent is already
recording, it follows along; otherwise it records.

```sh
meeting-capture              # record every meeting, or follow the agent
meeting-capture --once       # just the meeting happening now
meeting-capture --follow     # only watch, never record
meeting-capture people-snapshot  # list and confirm everyone present (Teams, Meet)
meeting-capture --help
```

An `flock` guarantees one recorder at a time, so a terminal copy can never
write a second transcript of the same meeting.

| Flag | Effect |
| --- | --- |
| `--app <name>` | Only watch one app (`teams`, `zoom`, `slack`, `meet`) |
| `--auto-captions` | Turn live captions on when a meeting starts |
| `--popout-captions` | Teams: move captions into their own window, which a covered window can't pause |
| `--popout-chat` | Open the meeting chat so it is recorded unattended; in Teams it also gets its own window |
| `--people-snapshot` | Record who was in the meeting, once (Teams, Meet) |
| `--slides` | Save each slide or page of a screen share as an image, with OCR text (Teams, Meet); see [Slides](#slides) |
| `--slack-caption-language <code>` | Slack: switch a huddle's captions to this language (`fr`) when they start in another one. This changes the language for everyone in the huddle. Needs Slack in English or French |
| `--skip-empty-meetings` | Leave no file for a meeting where nothing was said, even if its participant list was read |
| `--dir <path>` | Output directory |
| `--follow`, `--watch` | Watch whatever the running daemon is recording, never record |
| `--interval <ms>` | Poll interval during a meeting (default 250) |
| `--no-captions`, `--no-chat` | Skip one of the two sources |
| `--chat-backlog` | Also record chat that was already on screen |
| `--json` | Emit JSONL on stdout instead of pretty lines |
| `--quiet` | Say nothing |

### People snapshot

With `--people-snapshot` (on in the agent) the daemon records who was in the
meeting, once, about 90 seconds after joining — long enough for the joining
rush to settle. It lands as one `(people)` line in the transcript and one
`people` event in the jsonl carrying the names as a list:

```text
[07:01:32] (people) 8 in the meeting (confirmed): Alex Teal, Ashley Boehs, …
```

Reading the panel means taking the pointer and the front app for a moment, so
it waits for a lull: three seconds without typing and 1.5 without a click,
drag or scroll. Bare pointer MOVEMENT is ignored on purpose — measured in a
live meeting, a hand resting on a trackpad kept it under two seconds for
minutes while the keyboard sat idle for twenty, and the first version of this
gate waited for a still mouse and so never fired at all. Nothing happens while
the meeting window is on another Space either — clicking would drag your
screen to it — it just looks again every couple of seconds, and after twenty
minutes of never finding a gap it says so rather than leaving a silent hole.

That is all Teams' price, not Meet's. Meet's side panel answers AXPress, so
nothing is taken from you: no window comes forward, no window is resized, and
the snapshot does not wait for a lull. It opens the panel, reads the list, and
puts back whatever the side panel was showing — including the chat panel,
which shares that space. The one exception is a fallback for a list that shows
fewer names than its own head count (never yet needed; at 59 people the list
was complete at rest): it parks the pointer over the list to scroll it, and
only while Meet's own window is what is under the pointer.

A large roster is expanded on a background thread, so captions keep being
recorded the whole time it works. Teams' long list is a slow trickle rather
than a set of pages: it opens the full attendee list with the "See more"
control, and from there the server sends a few names at a time, seconds apart,
for as long as something keeps scrolling. Reaching the bottom therefore means
nothing on its own, so the read waits and nudges, and only gives up after about
fifteen seconds in which nobody new appeared. Measured live at 293 people, the
impatient version recorded 102.

The "+187 more" line at the end of that list looks like the way to get the
rest, and is not: it is a placeholder for rows the server has not sent, and
neither AXPress, AXDisclosing, Return, Space nor a real click moves it. Its
number drifts on its own as people come and go, which is worse than useless —
it let a press that did nothing look like progress.

Because a patient read can run for a minute, it gives the pointer back the
moment you want it. Idle clocks cannot tell it apart from us once we are the
ones moving the pointer, so it watches position instead: it parks the pointer
precisely to scroll, and anything else moving it is a person. It then stops,
keeps what it has, and retries later. It stops the same way when the meeting
window is no longer what is under the parked pointer — switching apps from the
keyboard is enough — since a scroll goes to whatever window is there, and the
next one would scroll yours.

If people are still arriving and the names do not match the panel's head count,
that partial list is the answer — the transcript says how short it is rather
than retrying on a timer. Only an outright failure retries (up to three
attempts, two minutes apart). This is the one thing that will create a
transcript for an otherwise silent meeting: who was there is worth keeping even
when nobody captioned anything.

`meeting-capture roster-now` records the list again on demand: the daemon picks
the request up on its next poll and appends a `people` event to the live
transcript at the next quiet moment — it never interrupts. Run it with no
meeting in progress and the request simply merges into the next meeting's
join-time capture.

`meeting-capture people-snapshot` is the same reading on demand, independent
of the recorder lock: it prints names alphabetically, and `--json` adds each
app's participant keys for machine use. When the daemon is recording, it also
appends the list to the live transcript immediately — stamped exactly as the
daemon stamps, with the daemon's own join-time capture standing down so the
room isn't recorded twice. Immediate means immediate: unlike the daemon flow
it does not wait for a lull, so `meeting-capture roster-now` remains the
polite version for when you're mid-sentence. With no `--app` it asks whichever
roster-capable app is running. A clean result says it was confirmed against
the panel's own count; a changing meeting or an expansion failure says exactly
how many were loaded instead of presenting a partial list as complete. The
People button's visible badge is not exposed to AX, so the title row —
`In this meeting (311)` — is the authoritative count available to the command.
The panel, meeting-window size, pointer and frontmost app are restored when it
finishes.

### Automatic captions

`--auto-captions` (on by default in the agent) turns captions on when it finds
a meeting without them. Zoom exposes a pressable captions button, so it just
presses it. Teams doesn't, so its meeting window is made genuinely frontmost
and its shortcut (⇧⌘A) goes straight to the process with `CGEvent.postToPid`,
which bypasses global event taps — a Hammerspoon or Karabiner remap of that
shortcut won't intercept it. Fronting is load-bearing: macOS can refuse
`NSRunningApplication.activate()` while another app is active, leaving Teams'
shortcut and every HID click aimed at the wrong window. Slack has a captions tab
in the huddle's side panel, pressed only if no captions are anywhere on screen,
so a huddle already captioning is left alone — but the press does switch the
side panel to captions, which is worth knowing if you were reading another tab
in it. Meet's button says which way it goes
("Turn on captions" against "Turn off captions"), so it is never a guess.

Because Meet's and Zoom's controls say which way they go, every press is also
checked: three seconds later captions should be on. Meet once accepted two
presses at the start of a call and ignored both, and captions stayed off until
they were turned on by hand. So a press that didn't take is logged, along with
what the button says, and pressed again after 10, 30, 60 and then 120 seconds,
five presses in all. Captions that come on and later go off again are logged
and turned back on. Teams' shortcut is a blind toggle and Slack's overlay only
shows while someone talks, so neither can be checked, and both keep two tries.

Zoom takes two extra steps. Unless you've pinned it, its captions control lives
in the **More** overflow, so the button gets opened first and put back if the
item isn't there. And Zoom drops its whole toolbar out of the accessibility tree
whenever the pointer leaves the window — there's no menu item or preference to
reach it another way, and a synthetic mouse-move doesn't fool it. So for Zoom
this is opportunistic: it waits and acts the moment the toolbar next appears.
Moving your mouse over the window once is enough. Turning captions on yourself
works just as well; capture doesn't depend on any of this. While you share your
screen it presses nothing: the only route to captions then is the share
toolbar's More, whose menu would open on the screen everyone is watching, so it
waits for the share to end.

It checks the captions panel chrome rather than whether captions are visible,
because apps clear the text after a few seconds of silence, and it stops trying
after two attempts. An earlier version got this wrong and toggled the panel on
and off every eight seconds. Slack has no such chrome — its captions exist only
while someone is speaking — so once its overlay has been seen it is never asked
again, since every pause would otherwise look like captions being switched off.

### Teams stops transcribing when its window is covered

Cover the Teams meeting window *completely* — one full-screen window over it is
enough — and the transcript stops. macOS reports the window as occluded, Teams
parks it and puts up the small "compact view" instead, and everything in the
parked window freezes: the call timer stops ticking, no new caption rows
arrive. The accessibility tree still holds the whole captions panel, so nothing
looks wrong; it is just a photograph of the last live moment. Leave one pixel
showing and it never happens, and the window resumes the instant any of it is
visible again — even moving it is enough.

`--popout-captions` (on by default in the agent) sidesteps it. Teams' captions
panel can be popped out into its own window, and that window is not subject to
any of this: it goes on receiving captions while completely covered, even with
the meeting window parked at the same time — measured on a live call, 36
seconds under an opaque window, captions arriving throughout. The text does not
come from the meeting window's renderer. So at the start of a Teams meeting the
panel is popped out, and captions are read from there in preference to the
panel in the meeting window, which may be a frozen copy of itself.

The window is tucked off the outside edge of your second display with a small
nub of it left on screen, which is as close to out of sight as it can get: it
does not need to be visible (a 620x360 window showing a 40x40 corner produced
captions without a gap for the length of a test), but it does need to be OPEN.
Minimizing it is the one thing that really stops it — measured on a live call,
the rows sat frozen for 30 seconds and jumped from 4 to 12 the instant the
window came back — so a minimized captions window is reopened, with a line in
the log saying why. Drag it somewhere you like and it stays there; it is only
placed once per meeting.

Teams pops it out pinned above every other window, which is in the way for no
gain, so the pin comes off. Pinning is read from the window server's layer
rather than the button's label, which is localized; a window it can't report on
— one on another Space — is left alone, since the control is a toggle and a
wrong guess would pin what you unpinned.

`--popout-chat` does the same for the meeting chat, which has a second problem
besides: the panel has to be OPEN to exist at all, so an unattended meeting
records no chat whatever the window is doing. The panel is opened and given its
own window, which is read from in preference to the panel inside the meeting
window. Its pop-out control carries no id and its label is localized, so it is
found structurally: the chat panel header has exactly two buttons, and the one
that is not `rail-header-close-button` is it.

That window is left in plain sight rather than tucked away — chat is something
you read and reply to — so put it where you like. It is only reopened if
minimized, since a minimized window receives nothing. Whether Teams parks a
completely covered chat window the way it parks the meeting window has not been
measured (it needs someone to post while it is buried); if chat ever goes quiet
in a transcript while the window was covered, that is the first thing to
suspect.

The same flag opens Google Meet's chat panel, which has the same all-or-nothing
problem: closed, it is not in the accessibility tree at all, so an unattended
meeting records no chat. Meet answers `AXPress`, so there is no clicking, no
activating its window and no stealing of focus — and no pop-out either, since
Meet has nothing to pop out to. Either panel is only opened twice, a minute
apart: closing it again is an answer, and reopening it forever would be an
argument.

Popping out costs a couple of seconds of focus: Teams' WebView ignores both
`AXPress` and mouse events posted to the process — they report success and do
nothing — so it takes a real click through the window server, which means
bringing Teams to the front. The pointer and the previously frontmost app are
put back afterwards. If the window is too narrow, Teams folds the pop-out
control into an overflow menu that can't be opened through accessibility, so
the window is widened for the click and set back to its old width.

No real click is sent on hope. Fronting an app is only a request macOS can
turn down, and a click goes to whatever window is on top at that point, so
immediately before each one it confirms the screen is unlocked, Teams really
did come to the front, and the window server would deliver the click to the
meeting window itself — not a window covering the button, not another Space,
not another Teams window. The control's position is read after fronting, and
all of it is asked again once the pointer arrives. If anything fails, nothing
is clicked, the log says why ("did not click Teams' captions pop-out control:
macOS kept Slack in front"), and the next attempt comes later. A locked screen
spends no attempts at all.

Without the flag, a stalled call timer is reported in the log rather than left
to look like a quiet meeting.

### Slides

With `--slides` (on in the agent) the daemon starts `meeting-capture-slides`
beside each meeting. It saves the shared screen to `<transcript>.slides/`
whenever something new settles on it, and adds a `▣ slide N` line to the
transcript at that moment:

- **Teams** opens a share in its own "Shared content" window once someone
  presses the share's Pop out. The daemon presses it for you, once per share.
  The helper captures that window.
- **Google Meet** shows a presentation as a tile on its stage, among the
  video tiles. The helper crops the meeting window to that tile, found by
  accessibility every couple of seconds, so it follows the layout as it
  changes. Nothing is saved while nobody presents.
- Zoom and Slack show shares inline with no way to single them out yet.

A frame is saved when at least 10% of what's on screen is new, allowing for
scrolling, so paging through a document or a web app counts as well as a
slide deck. Going back to an earlier slide adds `▣ back to slide N`, not a
second copy. Each saved frame gets a 480 px thumbnail and on-device OCR text
(`.txt`, columns in reading order) a moment later. The folder's layout is in
[docs/canvas-contract.md](docs/canvas-contract.md#slides-slides_dir).

Captures need **Screen Recording** permission for
`~/.local/bin/meeting-capture-daemon`, granted once by hand (System Settings →
Privacy & Security → Screen & System Audio Recording). Only the share is
captured, never the whole screen, and it fails while the Mac is locked.

```sh
meeting-capture-slides --list                    # windows it could capture
meeting-capture-slides --snapshot --window ID    # one frame, to check
```

## Output

Transcripts land in `~/.local/share/meeting-capture`, one pair per meeting.
Filenames carry when capture began (not when the meeting did), where it
happened, and what it was called:

```
20260824_140510-teams-weekly-sync.txt
20260824_140510-teams-weekly-sync.jsonl
20260824_185316-zoom-personal-meeting-room.jsonl
20260824_185849-slack-eng-standup.txt
```

The text file opens with what the bracketed times mean, so a transcript is
still readable years later on its own:

```
# Weekly Sync (Microsoft Teams)
# recording started 2026-08-24T14:05:10-05:00
# meeting started   2026-08-24T13:28:15-05:00
# [hh:mm:ss] is the time of day

[14:05:48] Grace Hopper: Mic check 1-2.
```

Transcript stamps are always the time of day, so a quote can be lined up
against a calendar entry, a chat message, or someone else's recording without
arithmetic. The header supplies the date, and — where the app publishes a call
clock — when the meeting was already running. A caption line is stamped with
when its first words appeared: recognition corrects words after showing them,
and a correction keeps the line's stamp, while a different sentence put up in
the same place gets a stamp of its own.
(One naming caveat: the header line "meeting started" and the jsonl field
`meeting_started_at` are historical names — they record when this *participant*
connected per the app's own clock, not when the meeting was convened.)

```json
{"type":"metadata","app":"Microsoft Teams","meeting":"Weekly Sync","source":"teams-ax","recorded_at":"2026-08-24T14:05:10-05:00","meeting_started_at":"2026-08-24T13:28:15-05:00","timestamps":"elapsed"}
{"type":"caption","speaker":"Grace Hopper","text":"Mic check 1-2.","ts":"2026-08-24T14:05:48-05:00","ended_at":"2026-08-24T14:05:53-05:00","elapsed":"00:37:33","node_id":"8046"}
{"type":"chat","speaker":"Ada Lovelace","text":"here's the dashboard","ts":"2026-08-24T14:06:02-05:00","elapsed":"00:37:47","message_id":"1756061162000"}
{"type":"metadata","event":"stopped","stopped_at":"2026-08-24T14:06:20-05:00","duration":"00:01:10"}
```

Files are created on the first line written, so a meeting nobody speaks in
leaves nothing behind. Ctrl-C or leaving the meeting flushes whatever was
mid-sentence.

The jsonl keeps a meeting-relative `elapsed` field for reasoning about position
within a call. It counts from the app's own clock (when this participant
connected), not from when recording began,
where the app will say how long the call has been running. Zoom keeps such a
clock in its title bar — though note it reads "My connected time", so it is
when *you* joined the call rather than when the meeting was convened; Teams'
call timer behaves likewise. That is still far better than counting from zero:
attach an hour in and `elapsed` reads `00:36:41` instead of `00:00:00`, with
`meeting_started_at` recording what it was measured against. The reference is
picked once, before the first line is written, so a file never changes its
story halfway through; if the clock only becomes visible after capture has
begun writing, `elapsed` counts from when recording began instead.

Slack publishes no such clock, so a huddle's `elapsed` counts from when the
capture attached and `timestamps` reads `time-of-day`. Either way the .txt is
unaffected — it is wall-clock in every app.

Wall-clock `ts` and `ended_at` on every caption make this useful beyond reading:
align the timestamps against a Whisper transcript of the same meeting and you
can attribute diarised audio to real names.

### Merging a split meeting

The daemon opens a new transcript every time it starts, so restarting it
mid-meeting (a rebuild, a crash, launchd relaunching it) leaves one
conversation spread over two files. The seam repeats itself, too: the app's
caption panel still shows the last few utterances, and the fresh session reads
them as new.

```sh
meeting-capture-merge ~/.local/share/meeting-capture/20260826_11{4653,5435}-zoom-*.jsonl
# merged 2 transcript(s) -> …/20260826_114653-zoom-meeting-40-minutes-merged.txt
#   204 line(s) kept, 94 snapshot(s) collapsed, 0 continuation(s) rejoined
```

The installer puts it in `~/.local/bin` (it is `bin/meeting-capture-merge` in
the checkout). It writes a new `.jsonl`/`.txt` pair (`-o BASE` to choose where)
and never touches the originals. The merged header takes its times from the
earliest capture and its title from the latest one with a real title, so a
capture that caught Teams mid-join ("Meeting join meeting") does not name it. Along the way it collapses lines that are snapshots of
one utterance being spoken — where one is a prefix of another from the same
speaker, close by — which also cleans up transcripts recorded before the
growth-flood fixes, and rejoins `"continues": true` tails to the row they
extend. The rule stays local (`--lookback`, `--window`) so that genuine
repetition later in the meeting survives.

## How it works

The daemon polls the accessibility tree of each supported app:

1. **Is there a meeting?** Each app shows a leave control only during a call
   (`hangup-button` in Teams, `AXIdentifier=leave` in Zoom, a `Leave Huddle`
   button in Slack, a `Leave call` button in Meet). Its absence for ten
   consecutive seconds ends the session —
   the control also disappears briefly during UI transitions, hence the
   debounce. Zoom drops its Leave button while you share your screen, so
   there its floating share toolbar counts too; captions are not readable
   during a share, though (Zoom moves them into a floating window with no
   accessibility content), so the transcript resumes when the share ends.
2. **Read the captions**, and decide when an utterance is finished. The apps
   differ here, which is why `MeetingApp` gets a say:

   - **Teams** clears old captions, keeping about three on screen. An utterance
     is done when its node id disappears.
   - **Zoom** appends rows and keeps them, so nothing would ever "disappear".
     A newer row does not end an older one either: when two people talk at
     once Zoom keeps a live, still-growing row for each, so a row is done only
     once it goes quiet (six seconds, twelve for the newest, since a pause
     mid-speech looks just like silence). A row is one speaker's run of
     speech, so like Meet's segments it is written a sentence at a time while
     it grows, and when it grows again after going quiet the new words arrive
     as sentences too. Note what this does and does not buy: leaving a
     meeting or stopping the daemon gracefully flushes pending lines via
     finish(), but a crash or SIGKILL writes nothing. Writing sentence by
     sentence shrinks what a crash can cost to the last sentence or two of
     each row.
   - **Slack** overlays about five events on the video tiles and fades them,
     replacing the element on every revision — so one sentence arrives as a
     succession of elements sharing no id. Faded events are identified by their
     position in the huddle's conversation; the one still being spoken is
     tracked through its revisions.
     The overlay is also absent whenever nobody is talking, which says nothing
     about whether captions are on.
     On joining, the daemon also reads back the huddle so far from the side
     panel's Captions tab, selecting that tab if another is showing, and
     scrolling the list top to bottom. Those lines are written first, stamped
     with the join time and marked `"history": true`; live captions are held
     back until then (at most a minute) so the transcript stays in order.
   - **Google Meet** keeps one block per speaker holding a list of segments,
     appending as each finishes and revising only the last. A segment is a
     run of speech up to a pause, not a sentence, so someone who talks without
     stopping makes one segment that just keeps growing: a lunch-and-learn
     talk once landed as a single 14,400-character line, written only when
     someone else finally spoke. So Meet segments are written a sentence at a
     time, each once a whole sentence has followed it (recognition keeps
     revising the newest words and punctuation), and each stamped with when
     its first words appeared. The lines share the segment's `node_id` but
     are not `"continues"` tails, which the merge tool would glue back
     together. When Meet trims old words off the front of a segment, writing
     picks up after the last words already written, wherever they now sit.
     Nothing carries a
     DOM id, so a segment is identified by its position in that list rather
     than by its text — people say "Yeah." twice, and hashing would file that
     as one.
     The speaker's name is a block of its own, written just before the words,
     which invites reading the list as pairs. That is wrong twice over: Meet
     prunes old captions off the *front*, so pairs counted from index 0 invert
     every line as soon as it prunes an odd number, and the alternation does
     not hold end to end anyway — one live list had its names on the even
     indices at the top and the odd ones at the bottom. It failed silently,
     for a whole meeting: `[15:32:21] a whole sentence spoken by someone.:
     Emily Allan`. What holds is typography. Meet sets a name in smaller type
     than the caption (measured live: 15–16pt against 25, 144 blocks against
     74, nothing in between), so each block is judged on its own — a block of
     several sentences is never a name, and otherwise the smallest type
     present is the names. The threshold is relative, because caption size is
     a setting, and anchored to the small end, so a caption that wraps to two
     lines cannot drag it up over the one-line captions.
3. **Read the chat.** In Teams, message ids are epoch milliseconds, which double
   as timestamps; anything already on screen when you join is treated as seen.
   Google Meet moved its chat into the Chat product, so the panel is now an
   iframe of its own — an `AXWebArea` described "Chat", holding one group per
   message. A message is recognised by the relative age Meet writes after it
   ("3 min"), wrapped in commas so a screen reader pauses around it; that
   triple is what keeps the notices, the "HISTORY IS ON" banner and the
   "Today" heading out. Before the age come the sender and the text, and the
   sender is written once however many messages that person sends in a row.
   Ids are hashed (FNV-1a, not `Hasher`, whose seed changes every run) from
   sender and text but deliberately NOT from the age, which ticks while the
   message sits there and would otherwise re-record the whole panel every
   minute; identical words from one person are told apart by position instead.
   Zoom chat is not wired up yet.

   This panel was rebuilt underneath us: the old reader anchored on a composer
   described "Send a message", and when that left the tree, Meet chat stopped
   being recorded silently — captions kept flowing, so nothing looked wrong.

Google Meet has no desktop app, so the target here is the Safari web app — Meet
added to the Dock from Safari, which macOS runs as its own process. A Meet tab
in an ordinary browser window is not supported: the browser would be the
process, every other tab would share its tree, and finding the call would mean
searching all of them.

Being WebKit rather than Chromium, it also answers the "has this tree woken
up?" question differently. The shared test looks for DOM ids, which Chromium
and Electron publish when their accessibility tree switches on; WebKit
publishes none at all — measured mid-call, 857 nodes and zero — so Meet was
permanently "hollow" in the daemon's eyes. It warned that captions could not
be read while it was recording them, and anything gated on that flag (the
roster snapshot) never ran. Meet answers with its `AXWebArea` instead, which
is what actually appears on waking: a hollow web app has none.

A finished utterance is often re-rendered under a fresh id, so identical text
from the same speaker is dropped if an active entry already carries it as a
prefix, or if it was written in the last thirty seconds.

### Adding an app

Implement `MeetingApp` — roughly a dozen small methods over the accessibility

tree — and add it to `supportedApps`. Everything else (sessions, files, the
terminal view, the daemon) is app-agnostic.

### Adding an interface language

The words Teams and Slack print in their own interface, and that
meeting-capture looks for in the accessibility tree, are kept together in
`interfaceLanguages`, one entry per interface language: English and French
today. The daemon cannot tell which language an app runs in, so it tries
every entry. A new language is a new entry. Read the labels from the app's
accessibility tree, since the visible text can differ. Leave a label empty
until it has been seen. `tests/run.sh` fails on an empty label unless the
test lists it as a known gap. Zoom and Meet have only been seen in English,
so their labels are not in the table yet.

### Choosing what to anchor on

Every app redesigns, renames and rebuilds its interface, so anchor on what
changes least. In order of preference:

1. A DOM id or AXIdentifier that names the element: `hangup-button`,
   `call-duration-custom`, `huddle-language-fr-FR`. It counts as stable only
   once it has been seen the same in two sessions, or in two interface
   languages.
2. The element's AX role and a label from `interfaceLanguages`.
3. Structure: role, parent, neighbours.

Never use one of these alone. Use them only to narrow a search or confirm a
match:

- Class names, hashed or readable. Hashed ones change with a build: Slack's
  Leave button was `leaveButton__wzISw` in November 2026 and `wzISwT` a month
  later. Readable ones follow redesigns, and their names show it:
  `p-ia4_client`, `p-window_layout_wrapper--multi-view--tahoe`.
- Ids that are generated or numbered: `menu-21206-6`, a modal's UUID, a
  virtual list's row number, `roster-title-section-2`.
- Positions: the nth window, menu item or child.

When an attribute has gone missing in a past version, keep the label as a
fallback. Newer Teams builds dropped the roster's section ids, for one.
When no anchor is found, say so in the daemon's log so the drift shows. For
example, when it does not know the ⋮ menu's caption options by title, it
logs that it is taking them by position. Code written before this rule still
anchors on class names in places, Slack's mostly, and moves off them as it
is touched.

## Tests

The pure logic (clock parsing, timestamps, slugs, wrapping, caption-segment
identity) has unit tests:

```sh
tests/run.sh
```

They compile the daemon with its entry point stripped and drive the rest.
The accessibility-facing code needs a real meeting to reason about, so it is
not covered here. The same run also covers the installer's signing tri-state
and agent restart (`tests/installer.sh`) and the merge tool's collapse rules
(`tests/merge.sh`); both can be run on their own.

## Privacy

Everything stays on your machine: transcripts are plain files under
`~/.local/share/meeting-capture` and nothing is sent anywhere. It reads only
the caption and chat panels of a meeting you are already in, and with
`--slides` the screen share: the share window or Meet's presentation tile,
never the rest of the screen.

Recording people has laws and manners attached to it, both of which vary by
where you live. Tell your colleagues.

## License

MIT
