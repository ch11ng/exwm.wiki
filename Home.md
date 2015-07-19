# Overview
EXWM (Emacs X Window Manager) is a tiling X window manager for Emacs. It's
currently very immature, so use with caution.

A basic idea behind EXWM is that all X windows are regarded as buffers, and
that their geometries are entirely decided by Emacs. Indeed, EXWM creates an
`exwm-mode` buffer for each X window to record all info required to manage an X
window. `exwm-mode` also provides key bindings to efficiently interact with
the X window just like how you work with a normal buffer. So you can easily
master EXWM if you are already familiar with Emacs.

Please visit other pages on this wiki to get a better understanding of EXWM.

# Screenshots
### Chromium and EWW running side by side:
[[images/chromium_and_eww.png]]

### GIMP in multi-window mode:
[[images/gimp.png]]