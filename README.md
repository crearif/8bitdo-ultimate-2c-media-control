# 8bitdo-ultimate-2c-media-control
Control background media playback and system volume on Windows using 8BitDo Ultimate 2C L4/R4 buttons (AutoHotkey v2)
# 8BitDo Ultimate 2C — Background Media & Volume Control (AutoHotkey v2)

A lightweight **AutoHotkey v2** script that lets you control background media playback and system volume on Windows 10/11 using an **8BitDo Ultimate 2C** (or any XInput-compatible controller)—without leaving your game or active window.

Instead of relying on AutoHotkey's legacy `Joy` hotkeys (which often stop responding in the background), it passively polls **`xinput1_4.dll`** and dispatches virtual media keys via **`user32\keybd_event`**. This works reliably across fullscreen games and desktop media apps such as Apple Music and Spotify.

## Features

- **Low overhead:** Polls XInput at 40 Hz (`25 ms` interval) with negligible CPU usage.
- **No controller software required:** Uses the Ultimate 2C's built-in hardware mapping for `L4` and `R4`.
- **Hold-to-repeat volume control:** Tap for single steps or hold to smoothly raise/lower volume.
- **System tray controls:** Pause/resume (`Ctrl + Alt + M`) and toggle **Start with Windows** directly from the tray icon.
- **Guide button ready:** Loads `XInputGetStateEx` (ordinal `#100`) when available so you can optionally switch the modifier key to `Guide / Home`.

## Default Button Combinations (Hold `View / Back`)

| Combination | Action |
| :--- | :--- |
| `View` + `L4` (`LB`) | Previous track |
| `View` + `R4` (`RB`) | Next track |
| `View` + `Start` (`Menu`) | Play / Pause |
| `View` + `D-Pad Up` | Volume up *(hold to repeat)* |
| `View` + `D-Pad Down` | Volume down *(hold to repeat)* |
| Keyboard: `Ctrl + Alt + M` | Pause / resume script |

> **Tip:** To enable Mute or remap any action, edit the constants at the top of `8bitdo-media-control.ahk` (for example, `MUTE_BTN := BTN_R3`).

## Requirements

- Windows 10 or Windows 11
- [AutoHotkey v2](https://www.autohotkey.com/)
- **2.4 GHz wireless dongle** or **USB wired** connection *(Bluetooth mode may expose the controller as DInput on Windows, which XInput does not read)*

## Setup

1. Install **AutoHotkey v2**.
2. Map the extra shoulder buttons directly on your **8BitDo Ultimate 2C**:
   - Hold **`L4` + `LB`** together, press the small **Mapping** button once, then release all buttons.
   - Hold **`R4` + `RB`** together, press the **Mapping** button once, then release all buttons.
3. Download `8bitdo-media-control.ahk` to a permanent folder and double-click it to run.
4. *(Optional)* Right-click the green **`H`** icon in the system tray and check **Start with Windows** to launch it automatically on login.

## Notes & Troubleshooting

- **Input passthrough:** Because the script reads XInput passively rather than blocking inputs with a virtual driver, pressed buttons (such as `LB`, `RB`, or `Start`) still reach the active game. If a combo conflicts with a game, either remap `L4`/`R4` and the script constants to less-used buttons, or toggle pause with **`Ctrl + Alt + M`**.
- **Games running as Administrator:** Windows blocks standard-privilege keystrokes inside elevated windows. To control media in those games, open **AutoHotkey Launch Config** and enable **UI Access** next to **Latest 2.x**.
- **Anti-cheat games:** For competitive online games with strict anti-cheat systems, pausing or exiting the script from the tray menu before launching is recommended.
- **Using the `Guide / Home` button as modifier:** Disable the controller button shortcut for Windows Game Bar in **Settings → Gaming → Game Bar**, then change `MOD_BTN := BTN_BACK` to `MOD_BTN := BTN_GUIDE`.
- **Multiple media sources:** If a browser tab (such as YouTube) is open and active for media controls, Windows may route play/pause and track-skip commands to that tab instead of your music player.

## License

Released under the [MIT License](LICENSE).
