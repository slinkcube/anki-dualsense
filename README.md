![DualSense Contanki Banner](Dualsenseimage.jpeg)

# DualSense Contanki

### PS5 DualSense & Controller Support for Anki

**DualSense Contanki** is an enhanced fork of [Contanki](https://github.com/roxgib/anki-contanki) that lets you review and control Anki with a PlayStation 5 DualSense controller, including wirelessly over Bluetooth on macOS.

This fork builds upon the original Contanki project with native macOS Bluetooth support, improved controller detection, working analogue stick controls, controller feedback (rumble and light bar), a smoother cursor, and interface improvements.

## Installation

Download the latest `.ankiaddon` file from the [GitHub Releases](https://github.com/slinkcube/anki-dualsense/releases) page, then in Anki go to **Tools → Add-ons → Install from file** and restart.

Alternatively, install through [AnkiWeb](https://ankiweb.net/shared/info/345046714) using add-on code `345046714`.

## What's New

### v1.1.1

- **Fixed:** The DualSense light bar now changes colour correctly on macOS.
- **Added:** Touchpad click support over Bluetooth on macOS. Bind **Pad** to any action in the Controls tab.
- **Improved:** **Tools → Contanki Diagnostics** now shows whether macOS exposes a light bar and haptics for your controller.

### v1.1.0

- **Rumble feedback (macOS):** A short vibration when you answer a card. *Again* is the strongest, *Easy* the lightest. Strength is adjustable.
- **Light bar colours (macOS):** The light bar changes with what you're doing: blue on the deck list, green while reviewing, purple in dialogs, and red when the battery is low. Brightness is adjustable.
- **Smoother cursor:** Optional smoothing eases in stick movement and filters jitter. Slow movement is now also even in all directions (previously it drifted left and up).
- **Precision mode:** Hold the left trigger to slow the cursor to a percentage of normal speed (30% by default) for fine movements.
- **Auto-hide cursor:** The mouse pointer hides after a pause and reappears as soon as you move the stick or mouse.
- **New Extras tab:** Every new feature can be switched on or off, and tuned, in the add-on's settings.
- **Refreshed settings window:** Modernised tabs, group cards and buttons for Light and Night modes.

### v1.0.0

- **Native macOS Bluetooth support:** Adds a native Apple `GameController` framework backend, allowing DualSense controllers to connect wirelessly over Bluetooth on macOS.
- **Fixed analogue stick & cursor controls:** Fixes an axis-binding lookup bug so the right stick moves the mouse cursor and the left stick handles scrolling and navigation.
- **Improved controller detection:** Adds DualSense Edge support (PID `0df2`), better recognition of wireless PlayStation controllers, a periodic scan (every 1.5 seconds) that picks up controllers the browser engine misses, and fixes Switch Pro controllers being misidentified as Joy-Cons.
- **Live battery status & low-battery alerts:** Shows DualSense battery percentage and charging status on macOS, with a warning at 15% or below.
- **Modern Quick Select menu:** Rounded, translucent cards with blue selection highlights, and improved button hints for Light and Night modes.
- **Built-in diagnostics:** **Tools → Contanki Diagnostics** shows controller and backend status.

## Core Features

- Review Anki flashcards using a gamepad.
- Control almost any Anki feature without a keyboard or mouse.
- Display an overlay showing the current control mappings.
- Use cursor controls when the gamepad alone is insufficient.
- Fully customise controller bindings.
- Configure separate controls for different Anki contexts.

## Usage

Connect your controller via USB or Bluetooth, install the add-on, restart Anki and press any controller button to get started.

**macOS:** If cursor movement is blocked, enable Anki under **System Settings → Privacy & Security → Accessibility**.

Controls can be reassigned through the add-on's configuration dialog. You can assign controls for individual contexts (review, deck browser, etc.), alongside global settings used when a context-specific control isn't assigned.

It is recommended that you start with the default bindings and customise them as needed.

Contanki also includes a Quick Select menu, which by default is opened using the right trigger. This menu provides access to additional Anki functions and displays an overlay showing the available controls for the current screen.

### Analogue Sticks

By default:
- **Right stick:** Moves the mouse cursor. Pressing it clicks.
- **L2 + right stick press:** Performs a secondary mouse click.
- **Hold L2 while moving the right stick:** Precision cursor movement.
- **Left stick:** Scrolls and navigates between views.

Sticks can be reassigned and configured in button mode, allowing actions to be assigned to individual stick directions.

> **Tip:** Precision mode uses the left trigger, so if you've bound that trigger to an action, the action will also fire while you hold it. You can turn precision mode off in the Extras tab.

### Extras (Settings → Extras)

| Option | What it does |
| --- | --- |
| Rumble on Answer / Strength | Vibration when answering a card (macOS, DualSense) |
| DualSense Light Bar / Brightness | Colour-codes the light bar by Anki state (macOS, DualSense) |
| Cursor Smoothing | Eases in cursor movement; 0 turns it off |
| Precision Cursor on Left Trigger / Speed % | Slows the cursor while the left trigger is held |
| Auto-Hide Cursor / Delay | Hides the pointer after a pause |

## Known Limitations

- Interaction outside the main Anki window, particularly in the browser and preferences, is only partially implemented.
- Clicking outside Anki or in the title and menu bars does not work.
- The add-on does not function in the profile window.
- Webview context menus cannot be opened or closed using the controller.

### Compatibility

- Requires Anki **2.1.66 or later**.
- Native Bluetooth support, rumble, light bar control, battery status and touchpad click are macOS-only.
- Not compatible with Anjoy.
- Has minor issues with Customize Keyboard Shortcuts. As a workaround, create a custom action in Contanki's options using your assigned keyboard shortcut.

## Credits & Licence

DualSense Contanki is a modified fork of [Contanki](https://github.com/roxgib/anki-contanki), originally created by **roxgib** (AnkiWeb add-on code `1898790263`).

This project builds upon the original work and retains its applicable licensing and copyright notices.

Licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the `LICENSE` file for details.

This is an independent community project and is not affiliated with Sony or Anki.
Development assistance provided by Claude (Anthropic).
