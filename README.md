# Demo of Phoebus Conversion of MBF edl screens

## Intro

Michael and I spent 20 minutes or so today trying out opening the Accelerator MBF edm screens in phoebus.

I made this repo to save our work and provide a demo.

## Issues Noted

It was suprisingly good. But we noted the following issues:

- edm uses cwd relative paths but phoebus uses file relative
  - worked around this with `cd mbf; ln -s ../mbf .`
- screen and pane management is not great
  - links to screens already open just open a new tab instead of focusing on the existing one
  - window size totally left up to the user
  - popping out a window with mouse drag works but causes the screens to drop behind all other app windows
- some small panes ended up with scroll bars - fixed by setting them to 'crop' mode.
- no scripts are working but we did not follow up on that
- local symbols where not coverted (should be made into local PVs?)

Appart from these issues, we were able to open the root edl screen and have it auto-convert and its children auto-convert as we followed the tree.

## How to Run

To see the demo:

```
git clone git@github.com:gilesknap/mbf-demo.git
cd mbf-demo
./phoebus-launch.sh
```

Choose `Display Runtime` which will convert the root edl screen and display it.




