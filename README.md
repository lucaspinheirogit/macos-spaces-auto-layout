# macOS Spaces Auto Layout

A macOS app for people who move between desks. You define **setups** (for example *MacBook only*, *MacBook + 1 monitor*, *MacBook + 2 monitors*) and choose which apps go on each display. The goal is for the app to rearrange your windows when you plug into a different setup, either automatically or after asking you.

## Status

Early development. The app is a **setup editor**:

- It lists your setups and lets you rename them.
- You can add apps to each display of a setup. An app can be on only one display of a setup.
- Everything is saved to disk.

The **window engine** ([`Packages/WindowEngine`](Packages/WindowEngine)) is built and tested, but the app doesn't call it yet. It can:

- Put one app's window on a chosen display, **maximized** or in **native fullscreen**, checking each step and retrying.
- Order a display's fullscreen Spaces so the setup's apps come first, in setup order.

You can try it today from the command line with the [fullscreen spike CLI](spike/README.md). Recognizing which desk you're at and applying a setup from the app are next. See [docs/architecture.md](docs/architecture.md#not-built-yet) for what's missing, [docs/roadmap.md](docs/roadmap.md) for the phases, and [docs/research/](docs/research/README.md) for the feasibility research.

## How it works

- **Public APIs only:** Accessibility, CoreGraphics and `NSWorkspace`. No private Spaces APIs, no Hammerspoon or yabai, no dependencies.
- **Not sandboxed:** the Accessibility API doesn't work in the App Sandbox, so the app will ship as a notarized download rather than on the Mac App Store.
- **Needs Accessibility permission** to move other apps' windows (System Settings → Privacy & Security → Accessibility).

## Requirements

- macOS 15 or later
- Xcode 26 or later

## Build, run, test

Open `macos-spaces-auto-layout.xcodeproj` in Xcode and run the `macos-spaces-auto-layout` scheme, or from the command line:

```sh
xcodebuild -project macos-spaces-auto-layout.xcodeproj -scheme macos-spaces-auto-layout -destination 'platform=macOS' build test
cd Packages/WindowEngine && swift test
```

The full build, single-test and formatting commands are in [CLAUDE.md](CLAUDE.md#build-and-test); [docs/testing.md](docs/testing.md) explains what the tests cover. CI runs all of them on every pull request.

## Contributing

Work is tracked in [GitHub Issues](https://github.com/lucaspinheirogit/macos-spaces-auto-layout/issues), grouped into one milestone per [roadmap](docs/roadmap.md) phase. [docs/workflow.md](docs/workflow.md) covers branches, commits and pull requests, and [docs/conventions.md](docs/conventions.md) covers naming and code placement.

## Project structure

```
macos-spaces-auto-layout/          App target
  MacosSpacesAutoLayoutApp.swift   Entry point, owns the DeskSetupStore
  DeskSetups/                      DeskSetup, DeskSetupDisplay, AppPlacement, the editor model
  Persistence/                     DeskSetupStore (observable) and the versioned JSON file
  Views/                           Setups list, setup editor and their parts
macos-spaces-auto-layoutTests/     Unit tests (Swift Testing) and Fixtures/ with saved-file examples
Packages/WindowEngine/             Window engine package: displays, Accessibility, placing windows, ordering fullscreen Spaces
spike/                             Fullscreen spike CLI and bench (see spike/README.md)
CLAUDE.md                          Instructions for Claude Code sessions, build and test commands
.github/                           CI workflow and pull request template
docs/
  architecture.md                  How the code is organized
  conventions.md                   Naming, code placement, concurrency, saved-data rules
  testing.md                       Automated tests and manual checks
  glossary.md                      Domain terms and coordinate systems
  roadmap.md                       Phases (GitHub milestones)
  workflow.md                      How work is tracked and shipped with GitHub Issues
  research/                        Feasibility research and spike results (dated snapshots)
  design-1.png, design-2.png       UI mockups
```

## Data

Setups are saved as JSON at:

```
~/Library/Application Support/com.lucaspinheiro.SpacesAutoLayout/setups.json
```

- To reset the app to its first-launch setups, delete that file.
- If the file can't be decoded, it's renamed to `setups.corrupt-<timestamp>.json` next to it and the app starts fresh.
- If the file can't be read, can't be renamed, or was saved by a newer version of the app, the app shows a warning and doesn't save, so the file is never overwritten.
