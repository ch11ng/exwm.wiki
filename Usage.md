# Usage
This page contains some instructions on the usage of EXWM. The descriptions are based on the default behavior and *may change in the future*.

## Input modes
There are two input modes for an `exwm-mode` buffer, i.e. `line-mode` and `char-mode` (the phrases are borrowed from `ansi-term`). In `line-mode`, all key bindings are available for Emacs except those dedicated to EXWM. Whereas in `char-mode`, EXWM does not intercept any key but only responds to the globally defined key bindings.

All `exwm-mode` buffers are in `line-mode` by default. To switch to `char-mode`, simply press `C-c k`. To go back, press the key binding you specified that runs `exwm-reset`.

You may use `C-c q` (which runs `exwm-input-send-next-key`) to send a key to the window in `line-mode`. This command can be prefixed with `C-u` to send multiple keys.

## Tiling, floating and fullscreen
Windows in EXWM are normally arranged in a tiling layout. However, for some types of windows (e.g. modal windows, fixed-size windows), EXWM automatically makes them floating. To explicitly toggle the floating state of a window, simply invoke `C-c m`.

A window in floating mode can be moved (or resized) by holding `s-down-mouse-1` (or `s-down-mouse-1`) and dragging the mouse. You may change this behavior by modifying `exwm-input-move-event` and `exwm-input-resize-event` respectively.

A window can also be made fullscreen with `C-c f`, no matter whether it's in floating state or not. To leave the fullscreen mode, press the key binding that runs `exwm-reset`.

## Workspace
You can switch between workspaces with `exwm-workspace-switch`, which you should probably bind globally. See [[Configuration-example]] for useful guides. Every time you invoke `exwm-workspace-switch` interactively, you are provided with a prompt like this:

```
 0 [1] 2  3
```

`[1]` indicates the workspace you are currently working in. You can switch to a workspace by pressing a figure or moving `[ ]` with line-editing keys followed by a `<return>`.

You may move the current window to another workspace with `C-c v`. Note that the moved window are hidden by default.

## RandR
Todo