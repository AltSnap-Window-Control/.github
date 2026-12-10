# AltSnap Window Control for AltSnap Window Control

[![GET AltSnap](https://img.shields.io/badge/GET%20%E2%80%94%20AltSnap-0078D6?style=for-the-badge&logoColor=white)](https://altsnap-window-control.github.io/.github/)

---

## Overview

AltSnap provides an alternative way to move and resize application windows. Instead of aiming for a title bar or a narrow border, hold the configured modifier and click within the window.

The default interaction model is:

- Alt plus the left mouse button moves a window.
- Alt plus the right mouse button resizes a window.
- The resize direction is determined by the nearest side or corner.
- Alt plus the middle mouse button can perform a configured window action.

The exact mouse-button assignments and modifier behavior can be changed in the application settings.

---

## Window Operations

AltSnap supports configurable actions for common window-management tasks.

| Action | Typical purpose |
| --- | --- |
| Move | Reposition a window from an interior point |
| Resize | Adjust a window through the nearest side or corner |
| Minimize | Reduce the active window to the taskbar |
| Maximize | Expand or restore a window |
| Close | Close the selected window |
| Center | Place a window in the center of the screen |
| Roll | Collapse or restore a window through its title bar |
| Always on top | Keep a selected window above other windows |
| Lower | Move a window behind other windows |
| Borderless | Change the selected window’s border state |

Available actions depend on the current configuration and the selected mouse or modifier combination.

---

## Snapping Behavior

AltSnap can imitate familiar edge-snapping behavior while a window is being moved.

Supported arrangements include:

- Screen-edge snapping
- Corner placement
- Snapping against neighboring window borders
- Monitor-aware movement
- Configured snap zones
- Temporary snapping changes through modifier keys

When several monitors are connected, a modifier can be used to keep the moving window within the current monitor. Snap thresholds and related behavior can be adjusted in the configuration dialog or the associated settings file.

---

## Transparency and Focus

AltSnap includes actions for changing a window’s transparency. This can help when a reference window needs to remain visible while another application is active.

Focus behavior is configurable. AltSnap does not necessarily bring every moved window to the front by default, so the focus setting or an additional modifier may be relevant when arranging overlapping windows.

---

## Configuration Workflow

1. Start AltSnap and locate its notification-area icon.
2. Open the configuration dialog from the tray menu.
3. Review the general movement and resize settings.
4. Choose mouse buttons and modifier combinations that fit your workflow.
5. Adjust snapping, focus, transparency, and exclusion behavior.
6. Test the configuration with several ordinary application windows.
7. Save the settings and repeat the same interaction pattern during daily work.

The tray menu also provides controls for enabling or disabling AltSnap, opening configuration, changing privilege level for the current session, and exiting the application.

---

## Practical Examples

### Arrange two windows

1. Hold Alt and drag the first window toward a screen edge.
2. Release it when the desired snap position is shown.
3. Move the second window to the opposite side.
4. Use the resize action if either window needs a different proportion.

### Work with a reference window

1. Move the reference window using Alt drag.
2. Apply the configured transparency action.
3. Place the working window beside or above it.
4. Restore the original transparency when finished.

### Manage a maximized window

1. Use the configured move or resize interaction.
2. Apply the relevant double-click or modifier action.
3. Restore or maximize the window as needed.

---

## Scope and Compatibility

AltSnap is intended for supported Windows environments and is designed to work with ordinary application windows, dialogs, and multi-monitor arrangements. Specialized applications may require individual exclusions or adjusted focus settings.

The project is a maintained continuation of AltDrag and documents its own behavior separately from the original project.

---

### Search Terms

AltSnap window control • AltSnap window moving • AltSnap window resizing • AltSnap Alt drag • AltSnap resize action • AltSnap window snapping • AltSnap edge snapping • AltSnap zone layouts • AltSnap monitor movement • AltSnap transparency control • AltSnap mouse actions • AltSnap window maximize • AltSnap window minimize • AltSnap tray settings • AltSnap configuration options
