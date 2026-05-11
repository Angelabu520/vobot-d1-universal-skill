# VOBOT D1 Universal Skill

A Codex/Claude-style skill for building generic **VOBOT D1 / Vobot Mini Dock** MicroPython apps.

This skill helps generate and review VOBOT-ready apps with:
- `__init__.py` as the app entrypoint
- correct `NAME` usage
- `resources/` asset layout
- resource paths such as `A:apps/{NAME}/resources/...`
- LVGL UI and button/encoder input guidance
- built-in peripheral guidance for screen, buzzer, LED clock, and ambient light
- BLE Nordic UART Service (NUS) guidance without tying the app to one companion product
- Thonny deployment and debugging steps

## What This Skill Is For

Use this skill when you want to:
- create a new VOBOT D1 app
- modify or debug an existing app
- build a generic LVGL UI
- handle D1 buttons or encoder input
- use built-in D1 peripherals
- reason safely about pins/GPIO
- create a generic BLE NUS JSON control app
- prepare upload instructions for Thonny

This is a **general VOBOT D1 skill**, not a compatibility layer for a single app.

## Official References

- VOBOT developer getting started: https://dock.myvobot.com/developer/getting_started/
- Important resource path configuration: https://dock.myvobot.com/developer/getting_started/#important-resource-file-path-configuration
- Thonny download: https://thonny.org/

Additional VOBOT references used by this skill:
- Application architecture: https://dock.myvobot.com/developer/guides/application-architecture/
- Application design: https://dock.myvobot.com/developer/guides/app-design/
- Button events: https://dock.myvobot.com/developer/guides/button-event/
- Interface guide: https://dock.myvobot.com/developer/guides/app-interface-guide/
- Peripherals reference: https://dock.myvobot.com/developer/reference/peripherals/

## Install Locally

Clone this repository, then link it into your local skills directory.

For Codex:

```bash
ln -s "/path/to/vobot-d1-universal-skill" "$HOME/.codex/skills/vobot-d1-universal"
```

For Claude Code:

```bash
ln -s "/path/to/vobot-d1-universal-skill" "$HOME/.claude/skills/vobot-d1-universal"
```

Then restart or reload the app so the skill is discovered.

## Trigger Examples

Ask things like:

```text
Use $vobot-d1-universal to make a hello world app for VOBOT D1.
```

```text
Use $vobot-d1-universal to build a VOBOT D1 app that shows a QR code.
```

```text
Use $vobot-d1-universal to create a generic BLE NUS status monitor for VOBOT D1.
```

```text
Use $vobot-d1-universal to debug my VOBOT D1 app resource paths.
```

## Minimal App Example

A simple VOBOT D1 app should use `__init__.py` as its entrypoint:

```text
hello-world/
├── __init__.py
└── resources/
```

Example `__init__.py`:

```python
import lvgl as lv

NAME = "Hello World"
ICON = ""

scr = None
label = None
counter = 0

async def on_start():
    global scr, label
    print("on start")
    scr = lv.obj()
    label = lv.label(scr)
    label.set_text("Hello World")
    label.center()
    lv.scr_load(scr)

async def on_running_foreground():
    global counter
    counter += 1
    if label:
        label.set_text("Hello World " + str(counter))

async def on_stop():
    global scr, label
    print("on stop")
    if scr:
        scr.clean()
    scr = None
    label = None
```

## Important Resource Path Rule

VOBOT may rename the app folder to match the app `NAME`.

When referencing files in `resources/`, build paths from `NAME`:

```python
NAME = "My App"
ICON = f"A:apps/{NAME}/resources/icon.png"
```

Do not use local desktop paths or temporary folder names.

## Deployment Workflow

1. Enable **Developer Mode** on the VOBOT D1.
2. Power-cycle or reconnect the device so Developer Mode takes effect.
3. Connect the device to your computer with a USB-C data cable.
4. Open Thonny.
5. Select the ESP32 port.
6. Open `View > Files`.
7. Upload the complete app folder into the device `/apps` directory.
8. Press `Ctrl+D` after upload or delete.

## Repository Contents

- `SKILL.md` - main skill instructions
- `agents/openai.yaml` - UI metadata for skill discovery
- `references/app-structure-and-deployment.md` - lifecycle, folder, upload, and path rules
- `references/ui-and-input.md` - LVGL, fonts, screen, buttons, and encoder input
- `references/hardware-and-peripherals.md` - built-in peripherals and GPIO/pin safety
- `references/ble-nus.md` - generic BLE Nordic UART Service guidance

