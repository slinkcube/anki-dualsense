![DualSense Contanki Banner](DualSense%20Contanki_%20Anki%20Controller%20Support.png)

# DualSense Contanki
# DualSense Contanki: PS5 DualSense & Controller Support for Anki

**DualSense Contanki** is an enhanced fork of [Contanki](ORIGINAL_CONTANKI_GITHUB_URL) that allows users to control Anki using a PlayStation 5 DualSense controller, DualSense Edge, and other compatible gamepads.

This fork builds upon the original Contanki project with improved macOS Bluetooth support, controller detection, analogue stick controls, battery monitoring and interface improvements.

## Installation

Download the latest `.ankiaddon` file from the [GitHub Releases](https://github.com/slinkcube/anki-dualsense/releases) page.

Alternatively, install through [AnkiWeb](https://ankiweb.net/shared/info/345046714) using add-on code `345046714`.

## What's New in DualSense Contanki

- **Native macOS Bluetooth Support:** Adds a native Apple `GameController` framework backend, allowing PS5 DualSense controllers to connect wirelessly over Bluetooth on macOS.
- **Fixed Analogue Stick & Cursor Controls:** Fixes an axis-binding lookup bug so the right stick smoothly moves the mouse cursor and the left stick handles scrolling and navigation.
- **Improved Controller Detection:** Adds DualSense Edge support (PID `0df2`), improves wireless PlayStation controller recognition, polls every 1.5 seconds to detect dropped connections, and fixes Switch Pro controllers being misidentified as Joy-Cons.
- **Live Battery Status & Low-Battery Alerts:** Displays DualSense battery percentage and charging status on macOS, with a warning when battery drops to 15% or below.
- **Modern UI Refresh:** Updates the Quick Select menu with rounded, translucent cards and blue selection highlights, alongside improved button hints for Light and Night modes.
- **Built-in Diagnostics:** Adds a **Tools → Contanki Diagnostics** menu to inspect controller and backend status.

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
- **Right stick:** Moves and clicks the mouse cursor.
- **L2 + Right stick:** Performs secondary mouse clicks.
- **Left stick:** Scrolls and navigates between views.

Sticks can be reassigned and configured in button mode, allowing actions to be assigned to individual stick directions.

## Known Issues

- Interaction outside the main Anki window, particularly in the browser and preferences, is only partially implemented.
- Clicking outside Anki or in the title and menu bars does not work.
- The add-on does not function in the profile window.
- Webview context menus cannot be opened or closed.
- Touchpad clicks are not exposed through the native macOS Bluetooth backend.

### Compatibility

- Requires Anki **2.1.66 or later**.
- Not compatible with Anjoy.
- Has minor issues with Customize Keyboard Shortcuts. As a workaround, create a custom action in Contanki's options using your assigned keyboard shortcut.

## Credits & Licence

DualSense Contanki is a modified fork of [Contanki](ORIGINAL_CONTANKI_GITHUB_URL), originally created by **roxgib** (AnkiWeb add-on code `1898790263`).

This project builds upon the original work and retains its applicable licensing and copyright notices.

Licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the `LICENSE` file for details.

This is an independent community project and is not affiliated with Sony or Anki.
Development assistance provided by Claude (Anthropic).
