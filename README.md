![DualSense Contanki Banner](V2image.jpeg)

# DualSense Contanki 2.0

**Study Anki with your PS5 DualSense. Lean back and get through your cards with your thumbs.**

DualSense Contanki brings together native DualSense support and the study features of Ultimate Anki Controller. It builds on [Contanki](https://github.com/roxgib/anki-contanki).

## Fixes DualSense connection problems

The original Contanki struggled with the DualSense, especially over Bluetooth on macOS. This add-on:

- connects wirelessly on macOS through Apple's `GameController` framework
- recognises the DualSense and DualSense Edge correctly
- keeps scanning, so a controller you switch on later is picked up
- fixes analogue stick and cursor movement

## Install

- **GitHub:** download the `.ankiaddon` from [Releases](https://github.com/slinkcube/anki-dualsense/releases), then use **Tools → Add-ons → Install from file**.
- **AnkiWeb:** use code [`345046714`](https://ankiweb.net/shared/info/345046714).

Use one or the other, then restart Anki. Connect by USB or Bluetooth and press any button.

Requires **Anki 23.10 or newer**. On macOS, if the cursor won't move, allow Anki under **System Settings → Privacy & Security → Accessibility**.

## Features

**Studying**
- Grade, undo, bury, flag and replay audio from the controller.
- Hold a D-pad direction to move quickly through decks.
- On-screen button guide and Quick Select on R2.
- Optional button hints under your card.

**DualSense extras (macOS)**
- Touchpad mouse, press to click, two-finger scrolling.
- Light bar colours: blue for decks, green for review, purple for dialogs, red for low battery.
- Optional rumble when you answer.
- Battery level, charging status and low-battery warning.
- Precision cursor on L2, cursor smoothing and auto-hide.

**Setup**
- Controller window with a drawing of your controller, a button tour and ready-made styles.
- Custom button mappings and keyboard shortcuts.
- AnkiMobile User Actions for revealing hints and clozes.

## Default buttons (DualSense)

| Button | Reviewing | Deck list |
| --- | --- | --- |
| Cross | Show answer, then Good | Select |
| Circle | Again | Expand / collapse |
| Square | Hard | Browser |
| Triangle | Easy | Statistics |
| L1 | Undo | Undo |
| R1 | Replay audio | |
| L2 (hold) | Precision cursor | Precision cursor |
| R2 | Button guide / Quick Select | Button guide / Quick Select |
| D-pad up / down | Scroll | Previous / next deck |
| D-pad left / right | Bury / flag | Previous / next due deck |
| Share | Card info | |
| Options | Main screen | Deck options |
| Right stick | Move cursor, press to click | Move cursor, press to click |
| Touchpad | Move cursor, press to click | Move cursor, press to click |

Change any of these in the Controller window. DualSense-only settings are on its **DualSense** tab.

## Upgrading from 1.x

Your settings and custom shortcuts carry over. A one-time cleanup removes clashes: if the touchpad press was Sync, it becomes Click. If you have Contanki, Ultimate Anki Controller or a second copy of this add-on installed, their setup is brought over and they are switched off.

## Phone support

AnkiMobile can't run add-ons, and your desktop button layout doesn't sync to it. The **Phone** panel only sets up what each User Action does on your cards. Assign buttons in AnkiMobile's own gamepad settings. It edits note type templates, so **back up first**.

## Compatibility and limitations

- Tested by the maintainer on macOS. Windows, Linux and other controllers are not yet tested in this release.
- Native Bluetooth and the DualSense extras are macOS only.
- Control outside Anki's main window is limited, and unavailable in the profile window.

Problems? [Open an issue](https://github.com/slinkcube/anki-dualsense/issues) with the text from **Tools → DualSense Contanki Diagnostics**.

## Credits and licence

- [Contanki](https://github.com/roxgib/anki-contanki) by Sam Bradshaw (roxgib)
- [Ultimate Anki Controller](https://correllsoftware.com/anki/) by Matthew Correll
- Button art by Nicolae (Xelu) Berbece (CC0); three.js by the Three.js Authors (MIT)
- Development assistance by Claude (Anthropic)

Licensed under the [GNU AGPL v3.0](LICENSE). Independent project, not affiliated with Sony or Anki.
