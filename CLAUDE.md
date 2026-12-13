# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

Notes_App is a freshly created Godot 4.7 project. It has no scenes, scripts, main scene, export presets, or tests yet. Update this file with the architecture, and with test/export commands, once they exist.

## Commands

Godot is not assumed to be on PATH; the binaries sit in the parent directory. Use the `_console` build from a terminal so output and errors are visible. Run from the repository root (Bash syntax; in PowerShell use `& "..\Godot_v4.7.2-stable_win64_console.exe" ...`):

```bash
GODOT=../Godot_v4.7.2-stable_win64_console.exe

$GODOT --path . --editor                                        # open the editor
$GODOT --path .                                                 # run the project (needs run/main_scene to be set)
$GODOT --path . --scene res://path/to/scene.tscn                # run one scene
$GODOT --headless --path . --import                             # import assets and refresh the class cache
$GODOT --headless --path . --check-only --script res://file.gd  # parse-check one script
```

Run `--import` after adding assets or `class_name` scripts outside the editor; otherwise they may not resolve from the command line.

## Project configuration

- The window uses stretch mode `canvas_items` with aspect `expand`, so the visible area grows with the window's aspect ratio. Lay out UI with anchors and containers, not fixed positions.
- The renderer is Forward Plus, using D3D12 on Windows.
- `.godot/` is a generated cache and is gitignored. Commit the `.import` and `.uid` files that Godot writes next to assets and scripts.
- Text files are normalized to LF (`.gitattributes`) and are UTF-8 (`.editorconfig`).

# Engine
Godot 4.7, GDScript. Use Godot 4 syntax only: @export, @onready, await,
signal.connect(callable). Never Godot 3's export/onready/yield.
Use static typing. Never edit files in .godot/ (editor cache).

# Checking work
Godot: C:\Godot_v4.7\Godot_v4.7.2-stable_win64.exe
- Parse-check a script:  <godot> --headless --path . --check-only --script res://path/file.gd
- Re-import after adding assets:  <godot> --headless --path . --import
- Smoke-test the game:  <godot> --headless --path . --quit-after 300

