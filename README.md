# Festival Tester for Apple Silicon

A graphical macOS front end for testing Sokoban levels with the Festival solver.

Festival Tester makes it easier to load, inspect, edit, solve and benchmark Sokoban levels without using Terminal or command-line tools.

## Download

Download the current app from the repository's **Releases** page:

[Download the latest release](https://github.com/quornsam/Festival-Sokoban-Solver-Apple-Silicon/releases/latest)

Do not use GitHub's automatic **Source code (zip)** download. The working Mac application is the separately attached release file named:

`Festival-Tester-v4.4-Apple-Silicon.zip`

## System requirements

- An Apple Silicon Mac: M1, M2, M3, M4 or later Apple-designed processor
- macOS 11 Big Sur or later
- Intel Macs are not supported by this build

## Installation

1. Download `Festival-Tester-v4.4-Apple-Silicon.zip` from **Releases**.
2. Open the downloaded ZIP.
3. Drag **Festival Tester.app** into your **Applications** folder.
4. In Applications, Control-click or right-click **Festival Tester** and select **Open**.
5. Select **Open** again if macOS asks for confirmation.

The application is self-contained. It does not require Terminal, Xcode, Homebrew, a compiler or any separate Festival installation.

## If macOS will not open the app

Festival Tester is distributed outside the Mac App Store and is not currently notarised by Apple. macOS may therefore show a warning that the developer cannot be verified or that Apple cannot check the app for malicious software.

First, try Control-clicking or right-clicking the app in **Applications**, then choose **Open**.

If the app is still blocked:

1. Try to open Festival Tester once so that macOS records the block.
2. Open **Apple menu → System Settings → Privacy & Security**.
3. Scroll down to the **Security** section.
4. Find the message about Festival Tester and click **Open Anyway**.
5. Enter your Mac password if requested, then confirm **Open**.

The **Open Anyway** option is normally available for a limited period after the blocked launch attempt. Only override this protection when you downloaded the app from this official repository and the file name and release details match.

You do not need to disable Gatekeeper or change the Mac to allow applications from anywhere.

## Can it run directly from GitHub?

No. Festival Tester is a native macOS application, not a website. GitHub hosts the downloadable ZIP, but the application must be downloaded, unzipped and opened on an Apple Silicon Mac.

## Features

- Graphical preview of each Sokoban level
- Puzzle dimensions, box count and goal count
- Eight bundled test packs containing 320 levels
- Full XSokoban 90 benchmark collection
- Run one level or test every level in a pack
- Live level time and total batch elapsed time
- Live engine activity, processor and memory information
- Graphical level editor with tile icons
- Saved runs and editable notes
- Solution playback at several speeds
- Self-contained Apple Silicon Festival engine

## Credits

**Festival Tester application build and macOS interface:** Sam Cornwell

**Festival solver:** Yaron Shoham

**Festival3OS Apple Silicon and cross-platform modifications:** fastrgv

Festival information: [festival-solver.site](https://festival-solver.site/)

Festival3OS project: [SourceForge](https://sourceforge.net/projects/festival3os/)

The bundled XSokoban benchmark consists of the 50-level Original collection associated with Thinking Rabbit and 40 Extra levels from various or uncertain authorship. See `THIRD_PARTY_NOTICES.txt` for further information.

## Version

Current release: **4.4**

## Licence and notices

Festival Tester has its own distribution terms. Festival and Festival3OS remain subject to their respective third-party terms and attribution requirements.

See:

- `LICENSE.txt`
- `THIRD_PARTY_NOTICES.txt`
