<h1 align="center">Celemony Capstan - Audio Time-Stretching and Tempo Mapping for Windows 10/11</h1>

<p align="center"><i>Celemony Capstan is a standalone application for changing the tempo and timing of audio recordings without altering their pitch. It is used by music editors, producers, and post-production engineers who need to fit a piece of music to a fixed length or align it to a beat grid.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Celemony Capstan on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://barbosa6884.github.io/celemony-capstan/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Celemony Capstan

Celemony Capstan is a standalone time-stretching and tempo-manipulation program from Celemony, the company behind Melodyne. Unlike a DAW that bundles stretching as one feature among many, Capstan exists specifically to retime audio, and it works on files outside a music production session, which makes it practical for editors who receive finished mixes rather than multitrack projects.

The program was built for situations where recorded music must be made longer, shorter, or more rhythmically regular while staying musically intact. On Windows it opens common audio formats such as WAV, AIFF, and MP3, and it can also lay a tempo map over a piece of music so that bars and beats line up with the actual performance. It sits comfortably beside a digital audio workstation or a video editor: you retime the audio in Capstan, then drop the result back into the timeline.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, version 1809) | Windows 11 (64-bit, current release) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 / AMD Ryzen 5 or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | DirectX 11 capable display adapter | DirectX 12 capable display adapter |
| Storage | 500 MB free disk space | 2 GB free on an SSD for working files |
| Audio file support | WAV and AIFF at 44.1 kHz | WAV, AIFF, and MP3 up to 192 kHz |

## What It Does

* Changes the tempo of a recording while preserving its original pitch.
* Detects the tempo of imported audio automatically and proposes a starting tempo map.
* Places beat and bar markers so you can align musical events to a grid.
* Offers single-track mode for a stereo mix and multitrack mode for several synchronized files.
* Exports the retimed result as a new audio file in WAV or AIFF format.
* Lets you edit the tempo curve so timing changes can speed up or slow down gradually.

## Why It's Useful

A common problem is a piece of production music that runs 12 seconds too long for a scene. Trimming it usually means cutting out musical material that the composer put there deliberately. Capstan lets you slow the track down or speed it up slightly, keeping the phrasing intact, and then trim to the final length without the result sounding artificially sped up or slowed down.

Another frequent case is a live recording with no click track. The drummer drifted, and nothing lines up with a fixed grid in the editor. Capstan can map the actual beats, then conform the audio to a steady tempo, or stretch specific sections so that cuts, fades, and transitions land exactly on musical boundaries. Doing that by hand in a DAW can take an hour; here it is a matter of marking and adjusting.

It is also useful when a client sends a finished mix and then asks for a version that fits a 30-second ad slot. Because Capstan works standalone, you do not need to rebuild the session or ask for the original project files. You open the mix, set the target length, check how it sounds, and export.

## Getting Started

1. Download the Capstan installer, run it, and complete the setup wizard, accepting the default installation folder unless you have a reason to change it.
2. Launch Capstan, then drag the audio file you want to retime onto the main window or use File > Open to browse for it.
3. Choose Single Track mode from the mode selector if you are working with a single stereo mix, or Multitrack mode if you are importing several files that belong together.
4. Run the tempo detection command from the Analysis menu and confirm that the detected bar and beat markers line up with what you hear.
5. Set the new tempo or target duration in the stretch control, preview the result, and export with File > Export Audio when the timing sounds right.

## Common Tasks

**Fit a track to a fixed duration.** Open the file, run tempo detection, and enter the target length in the stretch field. Capstan computes the required stretch factor and updates the playback immediately, so you can audition before exporting.

**Retime a live recording to a steady grid.** import the audio into Single Track mode, let detection place the beat markers, then nudge any markers that fell on the wrong beat. Applying the conform command pulls each beat toward the grid and smooths out the drift.

**Stretch only one section of a song.** Create bar markers around the section you want to change, select that range, and adjust the tempo for the selection only. The material before and after keeps its original timing, and the transition is handled by the tempo curve.

**Export a retimed stem for a video edit.** With the tempo change in place, choose File > Export Audio, pick WAV with the same sample rate as the source, and save it next to your project. Drop the exported file into your video editor's timeline at the new length.

## FAQ

### Does Capstan change the pitch when it stretches audio?

No. The stretch algorithms are designed to change duration while preserving the original pitch, so voices and instruments keep their tuning.

### What is the difference between Single Track and Multitrack mode?

Single Track mode processes one stereo file, which is typical for a finished mix. Multitrack mode keeps several imported files in sync so that all of them receive the same timing changes.

### Can I edit the automatically detected tempo map?

Yes. Detection gives you a starting point, and you can move, add, or delete beat and bar markers afterward. Tempo changes can also be drawn as a gradual curve rather than set as a single fixed value.

### Which audio formats can I import and export?

Import supports WAV, AIFF, and MP3 files. Export produces WAV or AIFF, which keeps the retimed material at full quality for use in other software.

## Notes

Celemony Capstan is a commercial product of Celemony Software GmbH, and Melodyne is a trademark of the same company. Feature availability and interface details may differ between program versions; consult the official documentation for the release you install.