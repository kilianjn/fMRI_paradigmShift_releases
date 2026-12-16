# ParadigmShift

A clean, film-editor style app for designing and running **fMRI paradigms** — written in **Rust**
(egui), shipped as a **single standalone executable** for Windows, macOS and Linux.

Build your run like a video edit: drag blocks onto a timeline, trim them to whole TRs, drop in pictures, preview
exactly what the participant will see, then press **Run in scanner**. The app waits for the scanner's
**trigger** and records **response-button** presses and picture ratings into BIDS-style `events.tsv` files.

> **Hardware – any manufacturer:** ParadigmShift works with scanner trigger interfaces and response button boxes of
> any manufacturer – anything that sends **key presses** (USB keyboard / HID mode) or **characters over a serial
> port**. For NordicNeuroLab's SyncBox it can also use NNL's published serial protocol. ParadigmShift is an
> independent project and is **not affiliated with, endorsed, sponsored or supported by any hardware manufacturer**;
> product names are used only to describe compatibility.

![Editor](docs/screenshots/01_editor.png)

## Download

**Website with downloads: <https://kilianjn.github.io/fMRI_paradigmShift_releases/>** – or get the file for your computer from
the **[latest release](https://github.com/kilianjn/fMRI_paradigmShift_releases/releases/latest)** – nothing to install:

| Computer | File | How to start |
|---|---|---|
| Windows 10/11 (64-bit) | `ParadigmShift-windows-x64.exe` | Double-click. SmartScreen may warn about an unknown publisher: *More info → Run anyway*. |
| macOS 11+ (Apple Silicon and Intel) | `ParadigmShift-macos-universal.zip` | Unzip and move *ParadigmShift.app* to *Applications*. The app is not notarised: if macOS refuses to open it, open *System Settings → Privacy & Security* and click *Open Anyway* (macOS 14 and older: right-click → *Open*). |
| Linux x86-64 | `ParadigmShift-linux-x86_64.tar.gz` | `tar xzf ParadigmShift-linux-x86_64.tar.gz && ./ParadigmShift-linux-x86_64/paradigmshift` |

Ready-made paradigms (Hariri, Go/No-Go, Stroop, MID, emotion regulation …) come from **File → New from template…** (Ctrl+T).
You can also pass a file on the command line: `paradigmshift my_task.paradigm.json` – or
`paradigmshift --present my_task.paradigm.json` to open it read-only for presenting (see
[Presentation mode](#presentation-mode-for-everyday-clinical-use)).

## Paradigm modules

Start from a classic task with **▦ Templates** (Ctrl+T), set the numbers, and get a complete, editable
timeline.

| Module | Default design | What is logged |
|---|---|---|
| **Emotion & reward** | | |
| Hariri face matching (Hariri 2002) | S F S F … S blocks, 6 matching trials × 5 s each; angry/fearful faces vs. shapes · 4:48 min | left/right, RT, correct |
| Emotion regulation (Ochsner 2002/04) | cue LOOK/DECREASE (opt. INCREASE) → picture 7 s → rating → jittered relax | rating, RT |
| Monetary incentive delay (Knutson 2000/01) | cue (win/lose/nothing) → anticipation 2–2.5 s → target 0.3 s → feedback → ITI; 15 trials per condition | hit/miss, RT, feedback shown |
| **Cognitive control** | | |
| Go / No-Go | 160 letters, 25 % No-Go (X), never two No-Go in a row | hit, miss, false alarm, correct rejection |
| Stroop | colour words in ink, 50 % incongruent (opt. neutral XXXX), 4 colours → 4 response buttons, jittered ITI | correct/incorrect, RT per condition |
| Eriksen flanker | arrows, 50 % incongruent (opt. neutral), left/right button, jittered ITI | correct/incorrect, RT per condition |
| **Working memory** | | |
| N-back | blocks of 0-back and 2-back (any levels, e.g. "0, 1, 2"), 15 letters, 33 % targets, cue + rest | hit, miss, false alarm, correct rejection |
| **Localizers & rest** | | |
| Motor localizer | finger tapping LEFT / RIGHT (opt. BOTH) 20 s vs. rest 20 s, 5 cycles | button presses (all logged, counted live) |
| Visual checkerboard | 8 Hz flickering radial checkerboard 20 s vs. grey 20 s, red fixation dot | – |
| Resting state | instruction, then 8 min fixation (eyes open) or empty screen | – |

These rely on block types that you can also use on their own in any paradigm:

* **Matching trial** – three pictures (target on top, two choices below), the correct side and which
  buttons mean left and right. A frame marks the picture the participant chose (colour adjustable).
* **Go / No-Go trial** – a letter or picture that is visible for a set time, followed by a fixation symbol. No-Go
  trials are shown in red on the timeline.
* **Choice trial** – a word, symbol or picture in any colour, plus the correct button, *any* button (hit) or
  *no press* (withhold). Used by Stroop, flanker, N-back and the MID target.
* **Feedback** – shows one text if the previous trial was done right and another if not (MID).
* **Flickering image** – any image block can alternate with a second picture at a set rate (checkerboard).

**Stimuli:** licensed sets such as NimStim, KDEF, IAPS or OASIS can't be redistributed, so the templates
generate *placeholder* stimuli: schematic angry/fearful faces, geometric shapes, abstract neutral/negative
scenes, MID cues and checkerboards. For real studies, point the template at your own folders: the Hariri face
folder is sorted into angry and fearful faces by file name (`angry`/`fear`, NimStim `_AN_`/`_FE_`, KDEF
`AN`/`AF`); the emotion-regulation template takes one folder of neutral and one of negative pictures. The
defaults follow the published protocols, but check them against the protocol you are replicating.

## How it works – at a glance

| Area | What you do there |
|---|---|
| **Blocks** (left) | Drag *Fixation, Image, Video, Audio, Rating, Instruction, Pause, …* onto the timeline – or double-click to append. An *Image* block can show a text underneath the picture (inspector → *Text under the picture*, with its own size and colour). Video and sound files dropped onto the timeline become video / audio blocks as long as the file (see [Video and sound](#video-and-sound)). |
| **Task blocks** (left) | Stroop/flanker/N-back trials and whole MID, emotion-regulation, N-back, Hariri, tapping, checkerboard and resting-state sequences – drag them onto the timeline like blocks. |
| **Media** (left) | All media files of the project: pictures, videos and sounds. *Import media…* or drop files/folders on the window. Pictures show a thumbnail, videos their first frame with a ▶ badge and their length, sounds a loudspeaker and their length. Drag one or many onto the timeline – each becomes an image, video or audio block (videos and sounds as long as the file) – or drag a picture straight onto a picture field in the inspector (e.g. the faces of a matching trial), a video onto a video block's file, a sound onto an audio block's file. Select several files with Ctrl/Shift+click or by **dragging a selection frame** over the empty space (also between the thumbnails), like on the timeline – dragged past the top or bottom edge, the list scrolls along. To tidy up: **×** on a file, **Del** with files selected (mouse over the panel), right-click, or the **⋯** button below (*remove the selected files / the files not used in the timeline / all*) – only the list changes, the files on disk and the timeline stay. |
| **Tool strip** (far left) | Always visible, like the tool strip of an image or video editor. *Blocks*, *Task blocks* and *Media* are independent panels: the small **×** in a panel's title minimises it into the strip, a click on its icon in the strip (or Ctrl+1 / 2 / 3, *View* menu) brings it back. Drag the gap between two panels to give one more room. With all three minimised the preview gets the whole width. The layout is remembered. |
| **Participant view** (centre) | Shows the screen at the playhead. ▶ / Space plays a preview of the run. |
| **Inspector** (right) | Edit the selected block(s). With nothing selected: TR, dummy scans, background, run summary. |
| **Timeline** (bottom) | Ruler in time *and* volumes. Click a block and the playhead jumps to it, so the participant view shows it. Grab the playhead's head (or click into the ruler) and drag to scrub through the run – it snaps to block edges, **Alt** = free. Drag blocks to move – if they don't fit into the gap where you hold them, a blue **insert** marker shows the nearest block boundary: release, and they are inserted there seamlessly (the blocks in between make room, the place they came from closes up, everything after both places keeps its timing; also for a Shift+click range of blocks, one Ctrl+Z undoes it). Drag edges to trim, everything snaps to the TR grid and to block edges (hold **Alt** to place freely). Right-click for more (duplicate, repeat ×N, split at playhead, close gaps…). With the mouse over the timeline (or after a click into it), **← / →** move the playhead block by block – to slide through the paradigm and look at every block in the participant view (the block is selected, nothing is moved). **Alt + ← / →** let the selected block trade places with the block before / after it – without gaps or overlaps; a Shift+click range (e.g. a whole trial of picture, rating and ITI) moves as one. **Home / End** go to the start / end. |
| **✦ Quick design** | Builds a whole block design (ON/OFF, alternating or randomised), an event-related design with jittered ITIs and optional ratings, or a **custom** sequence (start, a part repeated N times, end) – from your pictures, sorted into conditions (see below). |
| **⚙ Hardware** | List your inputs – the scanner trigger and the response buttons – and *live-test* them (lamps light up, measured TR is shown, built-in scanner simulator). Any manufacturer: key presses (HID) or serial. |
| **Run in scanner** | Participant ID, session, run, screen → full-screen presentation that waits for the trigger. |
| **File → Open for presenting…** | Open a paradigm read-only, on a simple page from which it is run – for everyday clinical use (see below). |
| **✓ Function test** | Test screen for the participant: response buttons light up, scanner pulses flash, the display is checked – and the participant can **try every kind of answer block** (rating scale, matching, Go/No-Go, Stroop, flanker, N-back, MID) – the paradigm's own or a standard version – with grey shapes instead of the real pictures and without right or wrong. |

**Selecting blocks:** click a block, then **Shift+click** another one – everything in between is selected (e.g. to
delete a whole stretch with **Del**; **Shift+Del** also closes the gap). **Ctrl+click** adds or removes single blocks,
dragging over empty space on the timeline draws a selection frame.

**Editing many blocks at once:** select several blocks of the same type (right-click → *Select all … blocks*,
**Edit → Select…**, or *Edit all … blocks together* in the inspector). Every setting then applies to all of them;
settings where they differ are marked **≠**. **Edit → Find and replace** (Ctrl+H) changes words in all texts at once.
One Ctrl+Z undoes each change. F1 lists the keyboard shortcuts.

**Quick design with conditions** (Ctrl+Shift+N): on the left the **conditions** (rename them right there, **+ Condition**,
**×** removes one), on the right a box with the **pictures of the chosen condition** as thumbnails. Add pictures with
*+ Add pictures…*, by dropping files or folders on the dialog, or with *From Media panel* (which adds the Media panel's
pictures that are in no condition yet). Click a picture to select it, **Ctrl+click** / **Shift+click** for more, or drag a
**selection frame** over the empty space of the box (Ctrl/Shift adds to the selection; past the edge it scrolls along); drag
the selection onto another condition to move it there (or *Move to… → + New condition*), **×** on a thumbnail or **Del**
removes pictures. The **event-related design** shows every picture once – all conditions mixed at random or condition
by condition – and marks each event with its condition, so the onset files are split by condition. The **block design**
uses the same conditions (one block per condition and cycle, the pictures share the block) plus *text conditions*
(e.g. “TAP”). The dialog remembers its conditions while you work on the same paradigm.

**Custom design** (third tab of the quick design): your own sequence on a small timeline in three rows – **Start**
(shown once, e.g. an instruction and a baseline), **Repeat** (shown again and again) and **End** (shown once). Drag
blocks from the palette – *Fixation, Image, Rating, Instruction, Pause* – into a row (or click one to add it after the
selected block), drag blocks to reorder them or move them to another row. Each block is as wide as it is long. Click a
block to set its length, its text (instructions) or where its picture comes from: the **next picture of all
conditions in turn**, the **next picture of one condition**, or the **same picture as the picture block before** (a
rating after its picture). *Repeat* runs a set number of times or **as often as there are pictures**, so every picture
is shown once; pictures in random order or as sorted. A bar shows the whole run at a glance. Example: instruction +
baseline, then picture → rating → fixation for every picture, then a closing baseline – built in a few clicks.

**Timing in the quick design:** the **TR** is set right in the dialog (building the timeline sets it for the paradigm).
*Times in* **seconds | TRs** switches every time field between seconds and TRs; next to each field the other unit is
shown, amber when a block length, rest, baseline or picture time is not a whole number of TRs – *Round to whole TRs*
fixes that with one click. With times shown in TRs, changing the TR keeps the numbers of TRs.

**Jitter (event-related):** the fixation between the pictures is set with *from … to … in N lengths* – by default the
lengths are spread evenly and each comes up equally often (e.g. 2, 3, 4, 5, 6 s). A small bar chart shows the ITIs the
pictures get, with their mean and total. To change how often each length comes up, click **✎ Edit distribution…**: a
window like an equalizer with one slider per length, shown in **percent** or as **number of pictures**. The sliders move
in steps of **one picture** (with 8 pictures: 0, 12.5, 25 … %), so a distribution can only be set the way the pictures
can really get it. Or click **Edit as list** and type the lengths yourself, e.g. `2, 3×3, 5` (in seconds or TRs, “×3” =
three times). Every picture needs exactly one length: if the numbers don't add up (e.g. after adding pictures), the
dialog says so, *Fit to N pictures* scales them, and the timeline can't be built until they do. The lengths are
shuffled; *All equally often* goes back to the even distribution.

**Check paradigm** (Ctrl+K, or click the issue count in the status bar) lists every problem – and offers a fix where
one click can solve it: an overlap of a few milliseconds is solved by shortening the earlier block; a bigger one by
moving the later block and everything after it back (all durations stay) or, as an alternative, by shortening;
*Fix all overlaps* does them all at once. Missing media files lead to *Find missing media…*, a silent sound output to
*Hardware → Audio*. **Show** selects the block in the timeline. Every fix can be undone with Ctrl+Z. Overlaps below
1 ms are rounding and don't count (they are far below one screen frame).

**Unpleasant pictures:** *Options → Blur picture previews* (Ctrl+Shift+B) blurs every picture in the editor; a
separate preference blurs the control-room mirror. The participant's screen always shows the real pictures.

## Presentation mode (for everyday clinical use)

**File → Open for presenting…** (Ctrl+Shift+O) opens a paradigm **read-only** on a simple page with the
paradigm's facts and a big **▶ Run in scanner…** button – the editor never opens, so nothing can be changed by
accident.

* First check the equipment with **✓ Function test** at the top – it uses the paradigm's own inputs – then click
  **▶ Run in scanner…** (F5) for the run dialog (participant, run number, screen …).
* After a run you come back to this page. The next run continues with the same participant and the next run
  number (the *Simulate scanner* option is never carried over).
* Settings chosen there – screen, dummy scans, hardware (**⚙ Hardware**) – apply to these runs only; the file is
  never written.
* **Open another…** presents another paradigm, **Back to the editor** leaves presentation mode.
* For a desktop shortcut that starts directly in presentation mode:
  `paradigmshift --present /path/to/task.paradigm.json` (on Windows: put this into the shortcut's *Target*).

![Presentation mode](docs/screenshots/17_presentation_mode.png)

## Function test: buttons, scanner pulses, display

**✓ Function test** in the toolbar (Ctrl+Shift+F, also in presentation mode) opens a test screen on the
participant's monitor and mirrors it in the main window – the participant and you see the same thing. Its dialog
only asks where: the screen, full screen, simulated pulses. What the participant sees, you choose on the control
screen while the test runs. It starts with the check of the equipment:

* every **response button** has a lamp that lights up when it is pressed and gets a green ring once it has worked
  – with its **function name** (“Yes”) if it has one, the finger underneath;
* a lamp flashes with every **scanner pulse**, with the count and the measured TR (or tick *Simulate scanner
  pulses* when no scanner is running);
* **corner marks** show whether the projector shows the whole screen, and a slowly **drifting logo** (bouncing
  off the edges like an old DVD player's) shows that the display runs smoothly;
* the operator's side lists a checklist (buttons pressed, pulses, screen size and frame rate) and every input as
  it arrives – including keys that are not assigned to a button. Nothing is saved. **Esc** or **End test**
  closes it.

| | |
|---|---|
| ![](docs/screenshots/18_function_test.png) The operator's view: mirror, checklist, inputs | ![](docs/screenshots/19_function_test_screen.png) …and the participant's test screen |

### Trying the answer blocks

A dry run of the paradigm would show the participant its pictures and questions before the measurement. Instead,
the bar above the mirror (**Participant sees**) switches the participant's screen between the button test
(**✓ Buttons & scanner**, the main test) and the tests in the **More tests** menu – one for every kind of answer
block, whether the paradigm has such blocks or not. The menu lists the paradigm's own first (*From this
paradigm*: built from its blocks – timing, buttons, scale, colours, letters); the others are *standard versions*
from the built-in templates, on the setup's buttons and the paradigm's background. So the participant gets a feel
for how answering works – calmly and without being told anything in advance:

| Test | What the participant sees and does |
|---|---|
| **Rating scale** | The scale (its range, mode, buttons and colours) with a grey shape for its picture. The participant moves the marker and confirms – or presses a number's button – as often as they like, with no time limit; the confirmed answer stays a moment, then the scale starts again. Instead of the question it says only how to answer (“Move the marker and confirm”); tick *Show the scale's question and labels* to show them. With several different scales in the paradigm you choose one. |
| **Matching** | Matching trials (Hariri) with grey shapes and the left/right buttons; the chosen side is framed as in the run. |
| **Go / No-Go** | Go and No-Go letters in a new order (three No-Go in ten, never two in a row). |
| **Stroop** | Colour words in coloured ink, in a new order. |
| **Flanker** | Five arrows, the middle one counts, in a new order. |
| **N-back** | Per level its cue, then a new letter sequence at the task's pace. |
| **Reaction target (MID)** | After a wait, a white square flashes briefly – the moment to press (without cues and money). |
| **Choice trials** | The paradigm's own other choice trials, pictures as grey shapes – only listed if it has such trials. |

There is **no feedback and no score**: no “correct” or “wrong”, no points – feedback blocks aren't shown. A press
only shows that it arrived – the rating marker moves, the matching frame appears, and on the other tests a small
grey dot lights up for a moment at the bottom. Trials follow each other with a calm pause (at least a second,
filled with the task's fixation) and start a new round after the last one; every test runs until you switch to
another, *↺ Start again* starts it afresh. On your side the status line and the inputs list show what happened
(“Matching, trial 3: Left index after 0.62 s”, “Rating scale: chose 3 after 2.1 s”) and whether the test is the
paradigm's own or a standard version. Nothing is saved – except a button mapping you change (below).

**Button mapping.** Next to the checklist, every test shows which button does what in it – and that differs from
block to block, as set in the timeline: *Move left / Move right / Confirm* (or one button per value) for the rating
scale, *Left picture / Right picture* for matching, one button per ink for Stroop (*Red ink → Left thumb*), the
middle arrow's direction for the flanker, *Target* for N-back, *Go – press* for Go/No-Go, and for the paradigm's
own choice trials one line per answer, named after the trials' texts. A lamp in front of each function lights up
when its button is pressed, so you can check with the participant that the right finger does the right thing.
Each function has a menu to give it another button:

* for a test **from this paradigm** the new button goes into all of the paradigm's blocks of that test at once
  (“From the paradigm's 96 Stroop trials”) – right answers included – and into the instruction screen's line
  that names it, if it still reads as the template wrote it (“RED ink  →  Left thumb”); in the editor that is one
  step that **Ctrl+Z** undoes. In presentation mode (*Open for presenting*) it applies to the runs of that session
  only and the file is not changed;
* for a **standard version** it applies to the test only (until the program is closed).

If the blocks of a test use different buttons for one function, the menu shows the most common one and how many
blocks use another (“12 use another”) – choosing one sets it for all. Two functions on the same button are marked
(“⚠ same as Blue ink”), and a button the setup doesn't have (“⚠ Left middle – not in the setup”).

| | |
|---|---|
| ![](docs/screenshots/28_function_test_menu.png) The tests to choose from: the paradigm's own and the standard versions | ![](docs/screenshots/29_function_test_matching.png) Matching with grey shapes instead of faces |
| ![](docs/screenshots/30_function_test_mapping.png) The Stroop test with its button mapping: one button per ink | |

## During a run: control room & participant screen

**Run in scanner** turns the main window into the **control room** and opens the **participant screen**
(full screen on the chosen monitor, usually the projector). *Show on screen* lists the monitors by the name they
report themselves over HDMI/DisplayPort – the name the Windows display settings show, e.g. “2: EPSON PJ ·
1280×800” – with the main screen marked; the first screen that is not the main screen is preselected.
The screens are looked up again whenever the run or function test dialog opens, and every two seconds while it is
open – a projector plugged in after the start shows up (and is preselected unless you chose a screen yourself).
On macOS the participant screen uses macOS's full screen, a Space of its own (as in Mission Control). With one
screen, swipe with three fingers (or Ctrl+← / →) between it and the control room on your desktop. With a projector
or second screen, keep *Displays have separate Spaces* switched on (System Settings → Desktop & Dock, the default),
so the control room stays visible on the main screen.

* The participant only ever sees the paradigm. Before the start – including the **dummy scans** – they see a
  fixation cross, an empty screen or a text of your choice; after the run an end text.
* The control room shows a live mirror of the participant screen – exactly the same picture, in the same
  aspect ratio as the participant's window; the status (waiting → dummy scans *n / N* →
  running → finished); elapsed/remaining time, volume and trigger counts and the measured TR; a progress strip of
  the whole run; the current and next block; a live list of answers (RT, correct/incorrect, hit/miss/false alarm,
  ratings) and a running performance summary per condition; and warnings when the participant stops answering,
  when no trigger arrives, or when another app has the keyboard focus (trigger and button keys would be lost).
* Every section can be **folded** (click its title or use **☰ Sections**); the folding is remembered.
* Everything on the participant screen – pictures, texts, rating scales – scales with the window. Texts are
  sized relative to the screen height and shrink further if they would not fit, so nothing runs off the
  screen, even in a small or portrait window.
* Aborting takes two clicks or two presses of Esc (configurable). After an abort the clock stops, the part of the
  run that never happened is hatched, and the participant sees an empty screen.

| | |
|---|---|
| ![](docs/screenshots/08_control_room.png) Control room during a (simulated) Hariri run | ![](docs/screenshots/09_participant_screen.png) …and what the participant sees: the chosen face is framed |

## Project folders: copy a project to another computer

Every project lives in a **folder of its own**, with its media next to it:

```
Studies/
├── Hariri/
│   ├── Hariri.paradigm.json
│   └── media/            ← every picture, video and sound the paradigm uses
└── Emotional rating/
    ├── Emotional rating.paradigm.json
    └── media/
```

* **Save as…** always creates this folder: saving as `Studies/Hariri.paradigm.json` gives
  `Studies/Hariri/Hariri.paradigm.json`. If that project already exists, you are asked before it is replaced.
* **Save** in a project folder copies every media file that lies elsewhere into its `media/` folder; the paradigm then
  only refers to `media/…`. A file that is already there is used again, a different file of the same name gets
  “ (2)”. So several projects can share a big “Studies” folder and stay cleanly apart – and a project folder can simply
  be copied to a USB stick or another computer.
* **Opening:** media that moved together with the paradigm file are found again by themselves (also paths from
  another computer, e.g. `C:\Users\…`). If files are still missing, a dialog lists them: **Search in folder…** – pick
  the folder that contains them, and all files with matching names are linked again at once, also from its
  sub-folders (with several files of the same name, the folders of the old path decide). The same works when a file
  is opened for presenting – there only for the runs, the file is not changed. Later: **File → Find missing media…**
* **Projects from earlier versions:** open them, let the dialog find the media if needed, then **Save as…** – the
  project and all its media end up in one folder of its own. The old file stays as it was.

## Video and sound

* **Video block** – plays an MP4 / MOV / M4V video with **H.264** (baseline, main and high profile – what phones,
  cameras and HandBrake produce). Other codecs (e.g. HEVC from iPhones) give a clear message; convert them with
  HandBrake or `ffmpeg -i in.mov -c:v libx264 -c:a aac out.mp4`. Size on screen, what happens when the block is
  longer than the video (*keep the last frame*, *loop*, *empty screen*) and the video's own sound (on/off, volume)
  are set in the inspector; *Block as long as the file* fits the block to the video. Videos are decoded on a
  background thread a few frames ahead (from 1.5 s before their onset), and the participant screen shows the frame
  that belongs to the time since the block's onset – the same picture in the editor preview and the control-room
  mirror.
* **Audio block** – plays a WAV, MP3, OGG, FLAC or M4A/AAC file while the participant sees a fixation cross, an empty
  screen or a text. Volume per block; **▶ Listen** in the inspector plays it once.
* **Sound output: off by default.** Choose it in **⚙ Hardware → Audio** – the system default output or a specific
  device by its name (e.g. the MR-compatible headphone amplifier) – and check it with **♪ Test sound** (also in the
  function test). Until then audio blocks and videos stay silent; the inspector, the run dialog and *Check paradigm*
  say so.
* All sounds of a run are decoded into memory **before** the run (no disk access while running). The run clock starts
  each one at its block's onset and it is cut at the block's end; an aborted run is silent at once.

| | |
|---|---|
| ![](docs/screenshots/20_video_block.png) A video block: the preview shows the frame at the playhead | ![](docs/screenshots/21_hardware_audio.png) Hardware → Audio: the sound output, off by default |
| ![](docs/screenshots/22_media_panel.png) The Media panel: a picture, a video (first frame, length) and a sound | |

## Scanner trigger & response buttons – any manufacturer

ParadigmShift is not tied to one vendor. It needs two kinds of input – the scanner's **trigger pulse** and the
participant's **response buttons** – and takes them the way most fMRI hardware can deliver them:

* **Key presses (USB keyboard / HID mode)** – the default and the simplest: most trigger interfaces and response
  button boxes can type keys (for example devices from NordicNeuroLab, Current Designs or PST offer such a mode –
  see your device's manual). Nothing to install. In **Hardware → Inputs** you just list your inputs: the **scanner
  trigger** (always there) and as many named **buttons** as you need (*+ Add input* – a second button box, more
  fingers, a foot pedal …). Click an input's key field and press the button – or let the scanner send a pulse – to
  teach it its key. Every input has a lamp that lights up when it arrives, and the TR is measured from the
  pulses.
* **Input schemes** – the inputs start with NordicNeuroLab's layout (trigger `s`, buttons `a`–`d`). The
  **Input schemes ▾** button next to *Simulate scanner* takes over another device's trigger key and buttons (names
  and keys) at once and says how to set the device up:

  | Standard scheme | Trigger | Buttons |
  |---|---|---|
  | NordicNeuroLab SyncBox + ResponseGrips | `s` | Left thumb `a`, Left index `b`, Right index `c`, Right thumb `d` |
  | Current Designs fORP 932, mode *HID KEY BYGRT* | `t` | right hand `b` `y` `g` `r` (blue, yellow, green, red), left hand `e` `w` `n` `d` |
  | Current Designs fORP 932, mode *HID KEY 12345* | `5` | right hand `1`–`4` |
  | PST Celeritas (2 × 5 buttons) | `=` | left hand `1`–`5`, right hand `6`–`0` |

  These are the usual layouts, but sites set their devices up differently (a Celeritas's keys are configured per
  site, the fORP's second hand depends on the cabling) – press every button once and watch its lamp; if the wrong
  one lights, click that input's key field and press the button. The buttons get finger names (*Left index*,
  *Right index* …), so the standard answers of the task blocks keep working. If blocks ask for a button the setup
  doesn't have (e.g. *Left index* with a single right-hand box), **Check paradigm** says so.
* **Function names** – next to its name, every button can get a **function**: what it does in this paradigm
  (*Yes*, *No*, *Next*, *Left*, a colour …). The participant sees it under the button's lamp in the function test, and
  the control room shows answers with it – “Yes (Left thumb)” instead of just the finger. Optional;
  a standard or imported scheme keeps the function names.
* **Your own equipment** – *Input schemes → Export these inputs…* saves the trigger key and the inputs (names and
  keys, plus the rating defaults) as a small file, e.g. `Lab 3T.inputs.json`; *Import scheme…* takes it over again –
  on another computer, for another paradigm or after trying a standard scheme. A paradigm file can be imported the
  same way (its buttons are taken). Renaming a button keeps it as the rating scales' default.
* **Serial port (COM / USB-serial)** – for devices that send characters. The computer's keyboard is then ignored –
  triggers and button presses only count when they come from the device, so a key pressed by accident is never
  taken for a scanner pulse or an answer (Esc still aborts a run). Right under the port, *Serial port not showing
  up? (driver)* explains the most common cause (a missing FTDI driver). **Find device** looks through the serial ports:
  a NordicNeuroLab SyncBox answers right away; any other device is found by what it sends (let the scanner run or
  press buttons). The characters are taught to the inputs exactly like keys.
  * **NordicNeuroLab SyncBox protocol** (optional, off by default): following NNL's published serial protocol
    ([py_syncbox](https://github.com/nordicneurolab/py_syncbox)), each run switches the SyncBox to computer mode,
    configures it with the paradigm's TR and number of volumes (+ dummy scans + margin) and starts it; afterwards it
    is stopped and returned to manual mode (57600 baud, trigger `s`, buttons `a`–`d`). *Simulate scanner* then
    uses the SyncBox's own simulation, which tests the real cable path. *Find device* switches this on by itself
    when a SyncBox answers. For any other device leave it off – ParadigmShift then only listens.
  * Errors say what to do: port not found, port in use (e.g. by the device maker's software), Linux `dialout`
    permission, and – with the NNL protocol – "the SyncBox did not confirm …".
  * **Connection status in the status bar:** in serial mode the app checks the device right at start-up and shows
    in the bottom-right corner **● Trigger device connected · COM3** or **● Trigger device not connected** (the
    tooltip says why; a click checks again). Any device: its port is there and free; with the NNL protocol: the
    SyncBox answers (if it moved to another USB socket, the new port is used). It notices when the device is
    unplugged or plugged in again and stays off the port during runs and the function test. With key presses the
    corner says so – such a device can't be asked; the function test shows whether its keys arrive.
* **Response buttons** – the default names are *Left thumb*, *Left index*, *Right index*, *Right thumb* (keys
  `a`–`d`); rename, add, remove or re-learn them as you like. Blocks refer to the buttons by name.
* **Rating scales** – *cursor* (move ◀ ▶, confirm ✓; the default) or *direct* (each button = one value).
  The buttons can be chosen freely for each rating block in the inspector (*Buttons*: ◀ / ▶ / ✓, or one button
  per value) – also for many selected ratings at once. The defaults are set in **Options → Rating scale
  buttons…**. Per rating
  block you can also hide the numbers under the options and choose where the cursor starts (the middle by
  default – on an even scale the upper of the two middle values, e.g. 3 on 1–4).
* **Simulate scanner** – test any paradigm on a laptop; triggers are generated at the TR.

Please test your setup with the built-in **function test** before scanning participants.

> **Driver for serial mode:** many USB-serial trigger devices (e.g. NordicNeuroLab's SyncBox) connect through an
> **FTDI** chip and only show up as a serial/COM port when FTDI's **VCP driver** (Virtual COM Port) is installed.
> The device maker's software usually installs it; otherwise download it from
> [ftdichip.com → Drivers → VCP Drivers](https://ftdichip.com/drivers/vcp-drivers/) (Windows and macOS; Linux has the
> driver built into the kernel). **Alternatively, switch the device to keyboard (HID) mode**, which needs no driver
> at all. The Hardware dialog shows the same note with a download link.

## Output

For each run (in the chosen folder):

* `sub-01_task-<name>_run-01_events.tsv` – BIDS-style: `onset`, `duration`, `trial_type` (= condition),
  `stim_file`, `response`, `response_time`, `rating`, `correct`, `outcome` (hit, miss, false_alarm,
  correct_rejection, correct, incorrect) and `planned_onset` for timing checks.
* `sub-01_task-<name>_run-01_buttons.tsv` – **every** button/key press of the whole run as a separate backup, written
  and flushed to disk the moment the button is pressed (survives a crash or an abort): `time`, `time_since_open`,
  `volume`, `wall_clock`, `key`, `button`, and the `block` on screen with its `block_kind` and `condition`.
* `sub-01_task-<name>_run-01_log.tsv` – every trigger, button press and stimulus onset with its time.
* `sub-01_task-<name>_run-01_paradigm.json` – a copy of the paradigm that was run (can be switched off).

Aborted runs get `_ABORTED` in the file names. **Data is never overwritten by accident:** if files of the same
participant, session, run and task already exist in the folder, a dialog lists them before the run starts and
asks whether to *add today's date* to the new file names (`…_run-01_20261113_events.tsv`, with the time added if
that exists, too), to *overwrite* the old files, or to *cancel* and change the run settings. Onsets are relative to the first trigger after the dummy scans.
**Export onsets** writes the planned design as `events.tsv` plus FSL 3-column files per condition.

> **Timing note:** the run clock runs on its own thread with 1 ms resolution – independently of which window has
> the focus or is being redrawn. Onsets are logged when a stimulus becomes due; the participant screen shows it at
> its next display frame. In serial mode, triggers and button presses are time-stamped by a dedicated thread the
> moment they arrive; in USB-keyboard mode they are time-stamped when the window receives the key (within about one
> frame). For publication-grade timing, verify with a photodiode.

Paradigms are saved as `*.paradigm.json` (picture paths stored relative to the file).

## Screenshots

| | |
|---|---|
| ![](docs/screenshots/02_templates.png) Templates: Hariri | ![](docs/screenshots/03_templates_stroop.png) Templates: Stroop |
| ![](docs/screenshots/04_bulk_edit.png) All 8 rating blocks edited together (≠ = different values) | ![](docs/screenshots/05_quick_design.png) Quick design wizard |
| ![](docs/screenshots/06_hardware.png) Hardware: trigger and buttons with live lamps; *Input schemes* – standard schemes of common devices, import / export | ![](docs/screenshots/07_run_dialog.png) Run setup |
| ![](docs/screenshots/12_hariri_editor.png) Hariri in the editor | ![](docs/screenshots/13_mid_editor.png) MID in the editor |
| ![](docs/screenshots/10_find_replace.png) Find and replace in all texts | ![](docs/screenshots/11_preferences.png) Preferences |
| ![](docs/screenshots/15_panels.png) *Task blocks* minimised into the tool strip | ![](docs/screenshots/16_drop_picture_on_inspector.png) Dragging a face from *Media* onto the matching trial's top picture |
| ![](docs/screenshots/14_blurred_previews.png) Blurred previews | ![](docs/screenshots/23_syncbox_status.png) Trigger device status in the corner of the status bar |
| ![](docs/screenshots/26_missing_media.png) Missing media after copying a project: one folder search links them all again | |
| ![](docs/screenshots/24_quick_design_conditions.png) Quick design, event-related: pictures sorted into “negative” and “positive” | ![](docs/screenshots/25_quick_design_jitter.png) Jitter distribution: one slider per fixation length, like an equalizer |
| ![](docs/screenshots/27_quick_design_custom.png) Custom design: start, a part repeated for every picture, end | |

## Credits

ParadigmShift was made by **Kilian Jain** together with **Claude**, an AI by Anthropic. *Help → About* shows the
version and links to this repository.

Bundled fonts: Inter (SIL Open Font License) and DejaVu Sans (Bitstream Vera license).
Video decoding uses Cisco's [OpenH264](https://github.com/cisco/openh264) (BSD-2-Clause), compiled from source via the
`openh264` crate; sound uses [symphonia](https://github.com/pdeljanov/Symphonia) and [rodio](https://github.com/RustAudio/rodio).
