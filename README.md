# Kompri

**A private, pocket-sized cipher phone: a Nokia-style flip phone with a seven-segment screen that encodes and decodes text, in a single HTML file.**

[**Live demo →**](https://sabzzz1409.github.io/Kompri/)

![Single file](https://img.shields.io/badge/build-single%20HTML%20file-19f6ff?style=flat-square)
![Dependencies](https://img.shields.io/badge/dependencies-none-2cff7a?style=flat-square)
![Mobile first](https://img.shields.io/badge/mobile-first-c25cff?style=flat-square)
![Offline](https://img.shields.io/badge/works-offline-ffff00?style=flat-square)

Kompri turns a Nokia-style keypad into a complete writing system. You type a compact code of digits, dots and dashes. A seven-segment display shows exactly what you typed, and a notes panel decodes it into readable text in real time. A D-pad moves a cursor through your message, a hinge folds the phone shut, and a pull-lever answers every confirmation. Everything runs in the browser: no server, no account, no network requests, no build step.

<!-- Add screenshots here, for example: docs/screenshot-dark.png and docs/screenshot-light.png -->

---

## Table of contents

1. [Highlights](#highlights)
2. [Quick start](#quick-start)
3. [The cipher](#the-cipher)
4. [The phone: controls](#the-phone-controls)
5. [Cursor and editing](#cursor-and-editing)
6. [Display system](#display-system)
7. [Phone behavior: swipe and fold](#phone-behavior-swipe-and-fold)
8. [Popups and the lever](#popups-and-the-lever)
9. [Themes](#themes)
10. [Sound design](#sound-design)
11. [Exports and file protection](#exports-and-file-protection)
12. [Passcode lock](#passcode-lock)
13. [Persistence](#persistence)
14. [Security model](#security-model)
15. [Architecture](#architecture)
16. [Browser support](#browser-support)
17. [Accessibility](#accessibility)
18. [Deployment](#deployment)
19. [Manual test plan](#manual-test-plan)
20. [Known limitations](#known-limitations)
21. [Troubleshooting](#troubleshooting)
22. [Roadmap](#roadmap)
23. [Credits and licensing](#credits-and-licensing)

---

## Highlights

- **One file, zero dependencies.** HTML, CSS, JavaScript and the display font (embedded as base64) live in a single document.
- **A flip phone you can fold.** A metallic hinge joins the screen half and the keypad half. Tap it and the screen tips away while a lid with a glowing "KOMPRI" closes over the keypad.
- **Nokia-style controls.** A 3×4 number pad, four side buttons (Photo, Text, Space, Backspace), and a square D-pad with diagonal cuts and a round center button.
- **Real cursor editing.** The D-pad moves a blinking cursor anywhere in the message. Typing inserts at the cursor, and Backspace deletes before it.
- **Seven-segment display with unlit segments.** Every character sits in a fixed-width cell with a faint ghost "8" behind it. Several digits and letters are redrawn at the glyph level.
- **Live decoding notes.** A panel of ruled paper decodes the message in lowercase as you type, with its own blinking cursor. It starts closed.
- **Swipe the phone.** Drag sideways to dock the phone bottom-left, center, or bottom-right for one-handed use.
- **Lever popups.** Confirmations slide in from the phone's side. Pull the lever up to confirm, down to cancel.
- **Hold gestures with feedback.** Five keys carry a second function on a 450 ms hold, shown by a progress bar along the key.
- **Synthesized sound.** Distinct Web Audio sounds for every key. A scale on the digits, effects on the buttons.
- **Two themes.** A neon dark theme (default) and a clean white theme, with the LED glow tied to the sound state.
- **Word-level copy and paste** directly on the display.
- **Timestamped downloads** as `.txt` or `.jpg`, optionally wrapped in an AES-256-GCM protected viewer page.
- **Optional passcode gate** on page open.

---

## Quick start

### Use it online

Open the live demo: **https://sabzzz1409.github.io/Kompri/**

### Run locally

1. Save the file as `index.html`.
2. Open it in any modern mobile or desktop browser.

No installation, server, or build tooling is required.

### Your first message

Type `-.` `1` `-7` `-7` `0` `-` and open the notes (tap the round center button of the D-pad). It reads:

```
hello.
```

| Typed | Reads as |
|---|---|
| `-.` | h |
| `1` | e |
| `-7` | l |
| `-7` | l |
| `0` | o |
| `-` | . (full stop) |

---

## The cipher

Kompri uses a monoalphabetic substitution built from eleven base symbols: the digits `0` to `9` and the dot `.`. Each symbol has two meanings. The plain symbol gives one letter, and the same symbol preceded by a minus gives a second letter. That yields 22 letters directly.

### Letter table

| Symbol | Plain | With minus | | Symbol | Plain | With minus |
|:--:|:--:|:--:|---|:--:|:--:|:--:|
| `1` | E | I (`-1`) | | `7` | R | L (`-7`) |
| `2` | K | G (`-2`) | | `8` | P | B (`-8`) |
| `3` | Y | J (`-3`) | | `9` | F | V (`-9`) |
| `4` | N | M (`-4`) | | `0` | O | U (`-0`) |
| `5` | S | C (`-5`) | | `.` | A | H (`-.`) |
| `6` | T | D (`-6`) | | | | |

### Compound letters

Four rare letters have no dedicated code. They are spelled with letters that already exist:

| Letter | Spelled as | Keys |
|:--:|:--:|---|
| Q | KV | `2` `-9` |
| W | VV | `-9` `-9` |
| X | KS | `2` `5` |
| Z | SJ | `5` `-3` |

Example: "wow" is typed `-9-9` `0` `-9-9` and decodes to `vvovv`. The reader folds each `vv` back into a W by context.

### Punctuation and whitespace

| Input | Output |
|---|---|
| `-` on its own | `.` full stop |
| `--` | `,` comma |
| Space button | space |
| Space pressed right after a space | that space becomes a line break |

### Decoding grammar

The decoder is a single left-to-right scan with fixed precedence:

```
stream  := ( space | newline | token )*
token   := "--"                    → ","
         | "-" ( digit | "." )     → minus-letter
         | "-"                     → "."
         | ( digit | "." )         → plain-letter
```

At each `-`, the decoder checks the next character:

1. Next is `-`: emit a comma and consume both.
2. Next is a digit or `.`: emit the minus-letter and consume both.
3. Otherwise: emit a full stop and consume one.

Every character that can be typed has a defined output, so the notes never need an error placeholder for valid input.

**Known ambiguity.** `--1` reads as a comma followed by `E`, never as a full stop followed by `I`. Press Space after punctuation, which is also natural writing, and the ambiguity does not arise.

---

## The phone: controls

### Layout

```
┌──────────────────────────┐
│       seven-segment      │
│         display          │
│   (notes open via the    │
│      D-pad center)       │
├════════ hinge ═══════════┤
│ [Photo]  ┌───────┐ [Space]
│          │ ↑     │       │
│ [Text]   │←  ●  →│ [Back-│
│          │ ↓     │ space]│
│  1    2    3             │
│  4    5    6             │
│  7    8    9             │
│  .    0    -             │
└──────────────────────────┘
```

### Number pad

A 3×4 grid, `1 2 3 / 4 5 6 / 7 8 9 / . 0 -`. Each digit key shows its two letters as a small hint (for example `E,I` under `1`). The bottom row uses `.` and `-` where a Nokia has `*` and `#`, because the cipher needs those two symbols.

### Side buttons

| Button | Position | Tap | Color |
|---|---|---|---|
| Photo | Left, top | Download the display as a JPG | Orange |
| Text | Left, bottom | Download the decoded message as a TXT | Green |
| Space | Right, top | Space (pressed twice: line break) | Blue |
| Backspace | Right, bottom | Delete the character before the cursor | Red |

These four show icons instead of letters.

### D-pad

A rounded square with diagonal cuts between four arrows and a round center button. The center button has no cursor function: it opens and closes the notes.

| Control | Action |
|---|---|
| Left / Right | Move the cursor one character |
| Up / Down | Move to the previous or next line, keeping the column when possible |
| Hold an arrow | Repeats after a short delay |
| Center | Open or close the notes |

An arrow lights up white (dark teal in the light theme) while touched.

### Hold actions

A hold is **450 ms**. A progress bar fills along the bottom of the key, starting after a 120 ms delay so quick taps never show it.

| Key | Hold | Triggers on |
|:--:|---|---|
| Backspace | Clear everything (asks for confirmation) | Timer |
| `.` | Switch between dark and light theme | Timer |
| `-` | Mute or unmute sound | Timer |
| `0` | Toggle full screen | Release |
| Space | Set or remove the passcode | Timer |

Full screen fires on release because browsers only allow it inside a user-activation event, and a timer callback during a touch does not qualify. After a hold completes, the tap that follows the release is suppressed so the key never types its character by accident.

---

## Cursor and editing

Typing no longer only appends. A cursor sits at a position in the message, and everything works relative to it:

- **Typing** inserts the symbol at the cursor.
- **Backspace** deletes the character before the cursor.
- **Space** inserts a space, or, if the character before the cursor is a space, turns that space into a line break.
- **D-pad** moves the cursor, including across lines.
- **Copy and paste** (below) inserts at the tapped position and moves the cursor to the end of the pasted word.

The cursor is drawn as a blinking horizontal bar in the shape of segment *d*, positioned under the cell where the next character will go. Because it is drawn over the text instead of inside it, moving the cursor never shifts the characters.

### Copy and paste on the display

- **Tap a word** to copy it. The word flashes, the phone vibrates briefly, and the word is stored internally and written to the system clipboard when the browser allows it.
- **Tap empty space** to paste the stored word at that position. Kompri uses the caret position under the tap to find the insertion index and adds spaces around the word when needed.
- The stored word persists, so you can paste it repeatedly.

The clipboard receives the typed code, not the decoded text.

---

## Display system

The screen takes the upper part of the phone, and the keypad takes the lower third. The notes open over the lower part of the screen area.

### Seven-segment display

- **Font.** DSEG7 Classic Bold, embedded as base64 so the page works offline.
- **Fixed cells.** Every glyph, including space, has the same advance width (0.94 em), like a physical module. The decimal point was removed from the design.
- **Ghost segments.** A second layer behind the text draws an "8" in every occupied cell at low opacity, giving the classic unlit-segment look. It has one extra cell on the last line for the cursor.
- **Size.** 14 px text with 12 px side padding, which fits **12 to 14 characters per line** depending on screen width (about 12 on 340 to 360 px screens and 14 on 390 px and wider).
- **No wrapping.** Long lines scroll horizontally, many lines scroll vertically, and the view follows the cursor.

### Custom segment designs

These glyphs were rebuilt from the individual segment outlines of the original font. Segments are lettered *a* (top), *b* (upper right), *c* (lower right), *d* (bottom), *e* (lower left), *f* (upper left), *g* (middle).

| Glyph | Segments lit |
|:--:|---|
| `2` | a, b, e, g |
| `3` | a, b, c, d |
| `4` | c, f, g |
| `9` | a, b, c, f, g |
| `0` | a, b, c, d, e, f |
| `A` | a, b, c, e, f |
| `B` | c, d, e, f |
| `C` | c, d, e, g |
| `D` | c, d, e |
| `.` | c, d (a full cell, with no decimal point) |
| `-` | g |

### Notes

- Closed by default. Open and close with the round center button of the D-pad.
- Decodes the whole message live, in lowercase, with its own blinking text cursor that follows the display cursor.
- Ruled lines and a margin line, themed for dark and light.
- Contents are also what the TXT export saves.

The notes cursor is found by decoding the text up to the display cursor. If the cursor sits in the middle of a two-character code such as `-1`, the notes cursor can be one position off.

---

## Phone behavior: swipe and fold

### Swipe to dock

The phone is always at the bottom of the page and is narrow (up to 220 px, about 56% of the screen width). Drag sideways to slide it between **bottom-left**, **center** and **bottom-right**, which makes one-handed reach easier.

- The phone follows your finger and snaps to the nearest position when you let go. The choice is remembered.
- A sideways drag started on a key cancels that key, so a swipe never types a character.
- Swipes that start on the display, the notes, or a popup are ignored, because the display scrolls sideways itself.
- Free space on the sides is small on narrow screens, so the slide distance is short.

### Fold the phone

Tap the **hinge** to close the phone, and tap the hinge or the lid to open it again.

1. The screen half tips away and fades out.
2. A lid comes down over the keypad from the hinge, hiding it. The lid shows a glowing "KOMPRI".
3. The phone shrinks to about the keypad's size at the bottom of the page, leaving blank space where the screen was.

While folded, the keys behind the lid cannot be tapped. Typed text is kept. When the page loads, the screen half flips up once. The hinge makes a short click unless sound is muted. Animations are skipped when the system asks to reduce motion.

---

## Popups and the lever

Confirmation and password prompts are not stuck inside the phone. They appear over the whole browser, sliding in from **the same side as the phone**: left when the phone is on the left, otherwise right.

### The lever

A round knob sits on a vertical track.

- **Pull up** to confirm. The label above the track names the action, such as "Clear" or "Download".
- **Pull down** to cancel.
- A short pull does nothing, and the knob springs back.
- The passcode prompt shown on page open cannot be cancelled, so its lever only goes up.

### Prompts that use it

| Prompt | Confirm action |
|---|---|
| Clear everything? | Clear |
| Password for this file (Photo or Text download) | Download |
| Set or remove the passcode | Set or Remove |
| Messages such as "Full screen isn't available" | OK |

Popups do not move focus into the password field, so the on-screen keyboard does not open until you tap it. Hidden Confirm and Cancel buttons remain for keyboard and screen-reader users.

---

## Themes

| | Dark (default) | Light |
|---|---|---|
| Page and screen | Near-black navy | White |
| Segments | White, with a soft glow | Dark teal |
| Keys | Solid color with LED glow | Solid color with soft shadow |
| Key labels | Dark | Dark |
| D-pad touch | White glow | Dark teal glow |
| Phone body | Dark flip-phone shell | Silver-grey shell |

Hold `.` to switch. The choice persists. The page declares `color-scheme: dark light` so browsers do not force-darken it.

### Key palette

| Key | Hex |
|---|---|
| Digits | `#aab4d4` |
| Backspace | `#ff3b5c` |
| Photo | `#ff9f1c` |
| Text | `#2cff7a` |
| Space | `#2f9bff` |
| `.` | `#c25cff` |
| `-` | `#ffff00` |

### LED glow and mute

In the dark theme, each key has a three-layer glow in its own color plus a soft inner highlight, and a thin dotted line runs just inside the key edge. The glow is tied to the sound state: **sound on means glow on, muted means flat keys.**

---

## Sound design

All audio is synthesized with the Web Audio API. There are no audio files.

### Tones

| Key | Sound |
|:--:|---|
| `1` | B3 (246.94 Hz), the note just below the scale |
| `2`–`9` | C major scale, C4 up to C5 (261.63 to 523.25 Hz) |
| `0` | D5 (587.33 Hz), the note just above the scale |

Notes use a triangle wave with a 10 ms attack and a 0.4 s exponential decay.

### Effects

| Button | Effect | Construction |
|:--:|---|---|
| Backspace | Error buzz | Two descending sawtooth bursts |
| Photo | Low chime | Sine at 330 Hz plus inharmonic partials (2.76× and 5.4×), 1.4 s ring |
| Text | Firework | Rising whistle, a filtered-noise boom, then random crackle |
| Space | Bubble blop | Sine glide from 250 to 800 Hz, with a short overtone |
| `.` | Dot dot | Two 700 Hz blips |
| `-` | Sweep | Triangle glide from 200 to 1600 Hz |
| D-pad arrows | Tick | 40 ms sine at 900 Hz |
| Hinge | Click | Short square-wave thump and a noise burst |

Sounds start on pointer-down for immediate feedback. The audio context is created on the first interaction to satisfy autoplay rules. Hold `-` to mute.

---

## Exports and file protection

### File names

Downloads use the pattern `ddmmyyyyhhmmss`:

```
14112026011113.txt
14112026011113.jpg
14112026011113-protected.html
```

### Text export (Text button)

Saves the **decoded**, lowercase message as UTF-8 plain text.

### Image export (Photo button)

Renders the display to a canvas and downloads it as a JPEG (quality 0.95).

- Size is determined by the content: the width is the longest line, the height is the line count.
- Uses the current theme's colors, including the faint unlit segments.
- Rendered at a 96 px font size for a sharp result.

### Password protection

Each download asks for an optional password through the lever popup:

- **Empty password:** the file downloads as is.
- **Password set:** the content is encrypted in the browser and wrapped in a self-contained viewer page.

| Parameter | Value |
|---|---|
| Cipher | AES-GCM, 256-bit key |
| Key derivation | PBKDF2, HMAC-SHA-256, 200,000 iterations |
| Salt | 16 random bytes |
| IV / nonce | 12 random bytes |
| Authentication | GCM tag (wrong password or tampering fails to decrypt) |

The resulting `-protected.html` file contains the ciphertext, salt and IV as base64, plus a small script that asks for the password and decrypts locally. It shows the text or the image on success and "Wrong password" otherwise. It needs no server and works offline in any modern browser.

> **There is no password recovery.** Forgotten passwords cannot be reset.

The Web Crypto API requires a secure context (HTTPS or localhost). If it is unavailable, Kompri says so instead of saving an unprotected file.

---

## Passcode lock

Hold the **Space** button to set a passcode, or to remove it if one is set.

- On page load the app shows a solid screen with a passcode prompt. The prompt cannot be cancelled.
- Wrong entries show a message and ask again.
- The stored value is a salted PBKDF2-SHA-256 hash (100,000 iterations, 16-byte salt), never the passcode itself.
- Removing the passcode requires entering it first.

This is a **screen lock**. See the [security model](#security-model) for what it does and does not protect.

---

## Persistence

State lives in `localStorage`. Every access is wrapped in `try/catch`, so the app still works (without memory) where storage is blocked.

| Key | Contents |
|---|---|
| `keypad-text` | The raw typed code |
| `keypad-light` | `"1"` when the light theme is active |
| `keypad-mute` | `"1"` when sound is muted |
| `keypad-lock` | JSON `{ s, h }`: base64 salt and hash of the passcode |
| `kompri-dock` | Phone position: `l`, `c` or `r` |

The cursor position and the folded state are not saved: the cursor starts at the end of the message and the phone starts open. Clearing site data erases everything.

---

## Security model

Kompri has three separate protection layers, and they differ a lot in strength.

| Layer | What it is | Protects against | Does not protect against |
|---|---|---|---|
| **The cipher** | Simple substitution code | Casual glances at the display | Anyone who knows or deduces the table; letter-frequency analysis |
| **Passcode lock** | UI gate with a hashed passcode | Someone picking up an unlocked phone and opening the page | Someone inspecting browser storage: the typed text is stored unencrypted |
| **Protected export** | AES-256-GCM with PBKDF2 | Anyone without the password who obtains the file | A weak password; a compromised device |

Treat the cipher as **obfuscation, not encryption**. Treat protected exports as the real security feature, and choose a long password.

Other notes:

- No data leaves the device. The app makes no network requests.
- The notes are closed by default so decoded text is not visible by accident.
- Folding the phone hides the keypad and display but does not lock anything.

---

## Architecture

### Overview

```mermaid
flowchart LR
    P[Pointer events] --> S1{Swipe?}
    S1 -- horizontal drag --> M[Move phone]
    S1 -- no --> H{Hold key?}
    H -- tap --> K[press key]
    H -- hold 450 ms --> A[Hold action]
    DP[D-pad] --> C[(cursor pos)]
    K --> V[(value string)]
    K --> C
    V --> R[render]
    C --> R
    R --> D[Seven-segment layer]
    R --> G[Ghost layer]
    R --> N[Decoder to notes]
    R --> L[(localStorage)]
    K --> Au[Web Audio]
    V --> E[Exports]
    E --> Q[Lever popup]
    Q --> X{Password?}
    X -- no --> F[Plain download]
    X -- yes --> Y[AES-GCM and viewer page]
```

### Single source of truth

Two values drive the screen: the string `value` and the cursor index `pos`. `render()` rebuilds every view from them:

1. The foreground layer, with one span per word so words can be tapped.
2. The ghost layer, with one "8" per character per line, plus one cell for the cursor.
3. The cursor bar, positioned from the line and column of `pos`.
4. The notes, via `decode(value).toLowerCase()`, with a cursor placed at the decoded length of the text before `pos`.
5. The persisted copy of `value` in `localStorage`.

### Inside the file

| Section | Responsibility |
|---|---|
| `<head>` | Viewport, color-scheme, title and favicon (inline SVG), embedded font, all CSS |
| CSS variables | Theme tokens: `--panel`, `--screen`, `--screen-ink`, `--ghost`, `--paper`, per-key `--c` |
| Markup | Phone shell (display, hinge, keypad with lid), notes, popup dialog |
| Cipher | `MAP` table and `decode()` |
| Audio | `osc()`, `noise()`, `SFX` table, `tone()`, `tick()` |
| Dialogs | `ask()`: a promise-based popup used for confirmations and prompts, driven by the lever |
| Crypto | Password hashing, AES-GCM encryption, protected-viewer generator |
| Keys | `holdBind()`, per-key handlers, hold progress bars |
| Cursor | `caretMove()`, D-pad construction, caret index lookup |
| Phone | Swipe and snap logic, fold toggle, lid |
| Gestures | Word copy and paste |

### Notable design decisions

- **Pointer Events, not touch and mouse.** One code path for fingers, mice and pens.
- **Popups live outside the phone.** The phone is moved with a CSS transform, which would otherwise trap fixed-position popups inside it and clip them.
- **Hold detection with release suppression.** A `held` flag swallows the click that follows a hold.
- **Swipe cancels keys.** When a drag turns horizontal, a synthetic cancel event clears any pending hold or pressed state on the key underneath.
- **Stuck-state cleanup.** A document-level listener clears the pressed and holding classes on every pointer or touch end.
- **Cursor drawn over the text.** It is positioned from the line and column, not inserted into the text, so fixed-width cells never shift.
- **Inline everything.** The font, icons and favicon are inline, so there is nothing to fetch.
- **Dynamic viewport height** (`100dvh`) keeps the layout steady as mobile address bars appear and disappear.
- **`color-scheme: dark light`** tells the browser the page manages its own colors, which stops Chromium-family browsers from force-darkening the keys.

---

## Browser support

Kompri targets current evergreen mobile browsers.

| Feature | Needed for | Notes |
|---|---|---|
| Pointer Events and pointer capture | All input, swipe, lever | Universal |
| Web Audio | Sound | Universal; iOS may mute it with the ringer switch |
| `color-mix()` | Key glow, pressed states, D-pad | Chrome 111+, Safari 16.2+, Firefox 113+ (approximate) |
| `aspect-ratio`, `inset`, CSS `mask` | D-pad shape and diagonal cuts | Current evergreen browsers |
| `100dvh` | Stable layout | Chrome 108+, Safari 15.4+, Firefox 101+ (approximate) |
| Web Crypto (`crypto.subtle`) | Protected exports, passcode | Requires a secure context |
| Fullscreen API | Hold `0` | Not available for web pages on iPhone Safari |
| Vibration API | Haptic feedback | Android only; skipped silently elsewhere |

---

## Accessibility

- Every key has an `aria-label` describing its function, for example "delete. Hold to clear all". The D-pad arrows are labeled "Cursor up", "Cursor left" and so on, and the center button is labeled "Notes".
- The display and notes are exposed as a read-only text box and a live region.
- The notes toggle reports its state with `aria-expanded`; so does the hinge.
- Popups use `role="alertdialog"` with `aria-modal`. The lever is decorative for pointer users, and hidden Confirm and Cancel buttons provide the same actions for keyboard and screen readers.
- Motion (cursor blink, key transitions, the flip, the fold and the popup slide) is reduced when the system asks.
- Key labels are dark on solid colors for strong contrast.

Known gaps: the hint text under keys is very small, and there is no hardware-keyboard input mode.

---

## Deployment

### GitHub Pages

1. Rename the file to `index.html` and commit it to a repository.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. Your app will be live at `https://<user>.github.io/<repo>/`.

Hosting over HTTPS also makes the passcode and protected exports work reliably, since `crypto.subtle` needs a secure context. To update the site, replace `index.html` and commit; the page refreshes within a minute or two. Reload without cache to see changes.

### Suggested repository layout

```
.
├── index.html     # the entire application
├── README.md
├── LICENSE
└── docs/          # screenshots and notes (optional)
```

### Add to home screen

On mobile, use the browser menu's **Add to Home Screen** to open Kompri without browser chrome. This is also the way to get full screen on iPhone.

---

## Manual test plan

Run through this on a real phone before publishing.

| Area | Check |
|---|---|
| Typing | Each number key types its symbol; sounds play; keys light and dim on press |
| Decoding | `-.` `1` `-7` `-7` `0` `-` gives `hello.`; `--` gives a comma; `-9-9` gives `vv` |
| Cursor | D-pad moves the cursor; typing inserts at it; Backspace deletes before it; up and down move between lines |
| Space | Adds a space; a second press makes a line break |
| Notes | Closed at start; the center button opens and closes them; text is lowercase; the notes cursor follows |
| Hold bars | Each hold key shows a progress bar after a short delay; a quick tap shows none |
| Clear | Holding Backspace opens the popup; pull down cancels and keeps the text; pull up clears it |
| Popup side | The popup slides from the phone's side; it does not open the keyboard by itself |
| Theme | Hold `.` switches themes; the choice survives a reload |
| Mute | Hold `-`; the glow turns off and sounds stop; repeat to restore |
| Full screen | Hold `0` on Android or desktop; on iPhone, expect the explanatory message |
| Swipe | Drag the phone sideways to all three positions; no characters are typed; the position survives a reload |
| Fold | Tap the hinge to close; the lid hides the keypad; tap the hinge or lid to open |
| Copy and paste | Tap a word (flash), tap empty space (inserted at that spot) |
| Exports | Photo and Text download with timestamped names; an empty password gives plain files |
| Protection | A password gives an HTML file that unlocks only with the right password |
| Passcode | Hold Space to set; reload and be asked; fail once; succeed; then remove |
| Layout | Characters per line is 12 to 14; no jump when the address bar shows or hides; check landscape |

---

## Known limitations

- **Written without a real-device pass on every step.** Individual features were tested in a simulated browser, but the final look and feel should be checked on a phone.
- **The fold is not true 3D.** The screen half tips away and the lid closes over the keypad, but it is an animation, not a real hinge swing.
- **Swipe range is short.** On narrow screens the phone has only a few dozen pixels of room to slide.
- **The D-pad press highlight is a rectangle,** not a wedge that follows the diagonal cuts.
- **Popups overlap the phone** on the side they slide in from.
- **Key hints are tiny.** The letter hints under digit keys are 7 px.
- **The notes cursor can be one position off** when the display cursor sits inside a `-x` code.
- **No hardware-keyboard input.**

---

## Troubleshooting

**The yellow key looks dark and the labels are white.**
A browser's forced dark mode (for example Brave's or Chrome's "auto dark mode for web contents") can recolor the page. Kompri declares `color-scheme: dark light` to opt out. If you still see it, turn that browser setting off.

**Changes do not appear after I update the file.**
You are probably viewing a cached or older copy. Reload without cache, or download the file again.

**Full screen does nothing on iPhone.**
iPhone Safari does not allow full screen for web pages. Use Add to Home Screen.

**The protected download will not open or unlock.**
Open the downloaded HTML file in a real browser (Safari, Chrome), not a file previewer. Password protection requires a browser with Web Crypto in a secure context.

**Sounds do not play on iPhone.**
Check the ringer or silent switch and the volume, and confirm Kompri is not muted (hold `-`).

**A quick tap on a key does something unexpected.**
A press longer than about half a second counts as a hold. Tap more briefly on Backspace, `.`, `-`, `0` and Space.

**I folded the phone and can't type.**
Tap the hinge or the lid to open it again.

---

## Roadmap

- In-app help screen listing the cipher and the hold gestures
- Home-screen icon set and installable web-app manifest
- A true 3D fold animation
- Wedge-shaped press highlight for the D-pad
- Landscape-optimized layout
- Optional auto-collapse and auto-lock after inactivity
- Encrypted-at-rest storage for the typed text
- Share-sheet integration for exports
- Hardware-keyboard input mode
- Configurable cipher table

---

## Credits and licensing

### Display font

Kompri embeds a modified build of **DSEG7 Classic Bold** by keshikan, from the [DSEG project](https://github.com/keshikan/DSEG), which is released under the SIL Open Font License 1.1. The embedded copy has redrawn glyphs for several digits and letters, a uniform glyph width, and a changed period glyph.

> **Before publishing:** review the DSEG license text for any reserved font name and for renaming requirements on modified versions, and include the license notice in your repository.

### Project license

Add a `LICENSE` file of your choice (for example MIT) and state it here.

```
Copyright (c) <year> <your name>
```
