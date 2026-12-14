<p align="center">
  <a href="https://github.com/Jongwan93/SingTogether/releases/latest"><img src="Resources/banner.svg" width="100%" alt="SingTogether — transpose any score to the key you can actually sing"></a>
</p>

<p align="center">
  <a href="https://github.com/Jongwan93/SingTogether/releases/latest"><img src="https://img.shields.io/github/v/release/Jongwan93/SingTogether?label=download&color=7c3aed&style=flat-square" alt="Download the latest release"></a>
  <img src="https://img.shields.io/badge/macOS%2014%2B-Apple%20Silicon-1e1b4b?style=flat-square&logo=apple&logoColor=white" alt="macOS 14 or later, Apple Silicon">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Strict%201.0.0-4f46e5?style=flat-square" alt="PolyForm Strict License 1.0.0"></a>
</p>

A macOS menu bar app that transposes sheet music to the key you can actually sing.
Drag a score, pick a key, and a transposed copy appears next to the original. The original is never touched.
Text chord sheets, MusicXML, and pictures of scores (web images, scans, PDFs) all work.

![Hold Shift, drag a score onto the ring of −5 … +5, drop it on −2: the score is read and Song (-2, F).png appears next to the original](docs/ring-semitones.gif)

## Install

**You need a Mac with Apple Silicon (M1 or later) and macOS 14 (Sonoma) or later.**
To see what you have, open the Apple menu and choose **About This Mac**. On macOS 12 or 13 the app does not open: macOS says it
needs a newer version. Every Apple Silicon Mac can be updated for free in **System Settings → General → Software Update**.
Intel Macs are not supported.

1. Download `SingTogether-<version>.dmg` from the [latest release](https://github.com/Jongwan93/SingTogether/releases/latest).
2. Open it and drag SingTogether to Applications.
3. The first time, macOS stops the app with *"SingTogether" Not Opened*. This is expected. Allow it once as described in
   [Opening the app the first time](#opening-the-app-the-first-time).
4. A ♪ icon appears in the menu bar. For image scores, also turn on the [chord reader](#reading-chords-in-image-scores).
   If the app was opened from Downloads or the disk image, it offers to move itself to Applications.

macOS may ask once for permission to access the Desktop or Documents folder.

### Opening the app the first time

<img src="docs/not-opened.png" width="257" align="right" alt="&quot;SingTogether&quot; Not Opened. Apple could not verify &quot;SingTogether&quot; is free of malware that may harm your Mac or compromise your privacy. Done">

The first time you open SingTogether, macOS shows *"SingTogether" Not Opened: Apple could not verify "SingTogether" is
free of malware that may harm your Mac or compromise your privacy.*

macOS shows this for every app that Apple has not checked in advance (this check is called notarization).
SingTogether is not notarized yet, so you see this message. It does not mean macOS found anything wrong with the app.
You allow the app once, and after that it opens like any other app.

**macOS 15 (Sequoia) or later**

1. Double-click SingTogether in Applications. When *"SingTogether" Not Opened* appears, click **Done**.
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Next to *"SingTogether" was blocked to protect your Mac*, click **Open Anyway**.
   macOS asks once more: click **Open Anyway** and confirm with your Mac password or Touch ID.

![System Settings, Privacy & Security: "SingTogether" was blocked to protect your Mac, with the Open Anyway button](docs/open-anyway.png)

The *was blocked* line stays there for about an hour after you tried to open the app. If you do not see it, double-click
the app again, click **Done** and go back to **Privacy & Security**. You do not need to change *Allow applications from*.

**macOS 14 (Sonoma)**

Control-click (or right-click) SingTogether in Applications, choose **Open**, then click **Open** in the message.

When you install a new version from a new disk image, macOS may ask again. Do the same steps.

## How to use

1. Click the ♪ icon to check it is running.
2. In Finder, start dragging a score file and hold **Shift** (or ⌘⇧).
3. A ring with −5 … +5 appears around the cursor. For text and MusicXML files it also shows the key each slot gives you,
   and the center shows the change (`G → A`) while you hover.
4. Drop the file on a slot. The transposed copy is created in the same folder. Drop on the center to cancel.

For images and PDFs the app first has to find the notes and read the chords, which takes 10 seconds to a minute. The ring shows progress, and when it is done a review window opens.

## Supported files

| File | What gets transposed | Accuracy |
|---|---|---|
| `.txt` `.cho` `.chordpro` `.crd` (chord sheets) | chord lines above lyrics, inline `[G]` chords, runs like `Bb9-Dm7-Eb-F`; spelling follows the new key (E major's `B/D#` becomes `C#/E#` in F♯) | exact |
| `.musicxml` `.xml` `.mxl` | every note, key signature, accidentals, chord symbols | exact (verified against music21 on 212 files) |
| `.png` `.jpg` `.webp` `.pdf` with staff notation | noteheads, key signature, accidentals and chord symbols moved on the original picture, everything else untouched | chords on 13 test scores: 98.7% with Apple Intelligence, 97.7% with the built-in reader; notes depend on image quality |
| `.png` `.jpg` `.webp` `.pdf` chord charts (chords + lyrics only) | chords rewritten in place on the original image | 100% with Apple Intelligence on 4 test charts, 84–100% without it |

Nothing to try it on? [`samples/`](samples/) has three public-domain hymns as clean score images: Amazing Grace, Silent Night and Holy, Holy, Holy. Drop one on the ring.

## Reading chords in image scores

Everything happens on your Mac: no account, no subscription, and the score never leaves your Mac. Notes are found by the app
itself. Chords are read in one of two ways:

- **Built-in reader:** part of the app, no AI, works on macOS 14 and later. It reads the chords of staff scores about as well as
  Apple Intelligence (97.7% on the 13 test scores). Chord charts are read with Apple Vision alone (84–100% on the 4 test charts).
- **Apple Intelligence:** built into macOS 27 and later, free. It reads the chords of staff scores (98.7% on the 13 test scores).
  For chord charts, Apple Vision reads the page and Apple Intelligence reads the single chord letters it misses (100% on 4 test charts).

To use Apple Intelligence, turn it on in **System Settings → Apple Intelligence & Siri**; macOS then downloads its model in the
background, which can take a while.
When the app starts it asks *How should SingTogether read your scores?* with **Apple Intelligence** and **Built-in reader**.
If Apple Intelligence is not ready, the app says why and opens System Settings for you; until then it uses the built-in reader.
Change the choice later with **Reading with … — Change…** in the ♪ menu or in Settings.

If a reading does not match the image (a different song, made-up chords), it is discarded and Apple Vision is used for that score.

**Privacy:** nothing leaves your Mac except a once-a-day version check, which you can turn off in Settings.

## Settings

♪ menu → **Settings…** (⌘,):

- **Open SingTogether at login.**
- **Ask which AI to use when the app starts.** Turn it off once you have chosen.
- **Open the review window after reading an image score**, and **play a sound** when a file is created.
- **Check for updates when the app starts.**
- **Transposing:** when the new key can be written both ways (F♯ or G♭), follow the original (a ♯ score gets F♯, a ♭ score gets G♭), always sharps, or always flats. And whether the result of an image score is checked against the original and fixed.
- **Reading image scores:** Apple Intelligence or the built-in reader (see [Reading chords](#reading-chords-in-image-scores)), with whether Apple Intelligence is ready and a **Check** button.
- **Recognition cache:** how much space the remembered chord readings and chord charts take, and a button to clear it.

## License

© 2026 Jongwan Hur. SingTogether is licensed under the [PolyForm Strict License 1.0.0](LICENSE): you may download and use it
free of charge for any noncommercial purpose, which includes personal use, worship and use by churches, schools and other
charitable organizations. You may not redistribute it, change it or build on it. For anything else, such as commercial use,
ask for permission by [opening an issue](https://github.com/Jongwan93/SingTogether/issues).

See [THIRD_PARTY.md](THIRD_PARTY.md) for the software by others that the app ships with, and their licenses.
