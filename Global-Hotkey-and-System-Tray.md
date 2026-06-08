# Global Hotkey and System Tray

Snipdeck is designed to stay out of the way and be summoned instantly.

## Global hotkey

A system-wide hotkey brings Snipdeck to the foreground from anywhere. The default is
**Ctrl+Alt+S**.

To change it, open **Settings → Global hotkey**, click the capture box, and press your
chosen shortcut. A valid binding needs at least one modifier (**Ctrl**, **Alt** or
**Shift**) plus a key. **Reset** restores Ctrl+Alt+S.

If the chord you choose is already registered by another application, Snipdeck tells you
and keeps your previous binding rather than leaving you with nothing.

## Single instance

Only one copy of Snipdeck runs at a time. Launching it again — or pressing the hotkey —
brings the existing window to the front instead of starting a second instance.

## System tray

Snipdeck keeps an icon in the system tray. Right-click it for:

- **Show** — bring the window to the foreground.
- **Exit** — quit Snipdeck completely.

## Close behaviour

What the window's close button does is configurable in **Settings → Close behaviour**:

- **Hide to tray** *(default)* — closing hides the window but leaves Snipdeck running in
  the tray, so the global hotkey stays live and summoning is instant. Quit explicitly
  via the tray's **Exit**.
- **Exit on close** — closing the window quits the process. The hotkey won't work until
  you launch Snipdeck again.
