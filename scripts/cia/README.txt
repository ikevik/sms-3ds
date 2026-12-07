Super Mario Sunshine for New 3DS - beta
=======================================

An unofficial native port: the game's decompiled code, running on the 3DS. It plays your own
disc image. No game data, art or music comes with it.

What you need
-------------
- A New 3DS, New 3DS XL or New 2DS XL with custom firmware (Luma3DS). The Old 3DS is too slow.
- Your own Super Mario Sunshine disc image: USA (GMSE01), a plain 1.4 GB .iso.
- For sound, the DSP firmware dump SD:/3ds/dspfirm.cdc. If you have never made it, run DSP1 once.

Setting up the SD card
----------------------
1. Put your disc image at SD:/sms/GMSE01.iso.
2. Copy sms/settings.txt to SD:/sms/settings.txt. It holds the settings tested on a New 3DS (the
   lite = plus speed trades, sound on its own core, ETC1 textures). Without it, the game writes
   its own defaults there, which are slower.
3. Then either:
   - Homebrew Launcher: copy 3ds/sms3ds/sms3ds.3dsx to SD:/3ds/sms3ds/sms3ds.3dsx.
   - HOME Menu: build the .cia (below) and install it with FBI.

Building the .cia (SMS-3DS-CIA-Builder)
---------------------------------------
The .cia is not in the release: its icon (the Shine Sprite), banner (the title logo) and banner
sound (the first seconds of the title theme) are made from your disc. The builder takes about
half a minute and needs Python 3.8 or newer (https://www.python.org/downloads/).

- Windows: double-click "Build SMS CIA.bat" and choose your disc image.
- macOS: double-click "Build SMS CIA.command" and drag your disc image into the window. The first
  time, macOS refuses it as from an unidentified developer: right-click it, choose Open, then Open.
- Linux: python3 build_cia.py /path/to/GMSE01.iso, with makerom and bannertool on your PATH
  (build them from https://github.com/3DSGuy/Project_CTR and https://github.com/diasurgical/bannertool).

It writes output/sms3ds.cia and output/sd-card/, the same SD files as above with the .3dsx given
the same icon. Install sms3ds.cia with FBI. Please don't share the built .cia: it carries art
and music from your disc.

If it doesn't start, or it crashes
----------------------------------
- "The disc image can't be used": the game checks SD:/sms/GMSE01.iso before it starts, and the
  bottom screen says what is wrong. It must be the USA disc (GMSE01); a plain .iso of
  1,459,978,240 bytes is the safe choice. If the screen says the image is cut short, check the
  one on your computer: if that one is the right size, copy it to the SD card again; if not, dump
  the disc again. A compressed image (.rvz, .wia, .gcz) converts to a plain .iso in Dolphin.
- Black screen after the Nintendo logo: after 30 seconds the bottom screen says "Stuck at the
  logo?". The image passed the check but is damaged inside, or the SD card stopped answering:
  copy the image again, or try another card.
- "The game stopped" on the bottom screen: a fatal error. Copy SD:/sms/log.txt off the card
  before starting the game again (the next start keeps it as log-prev.txt, and the one after that
  replaces it), and attach it to an issue (https://github.com/ikevik/sms-3ds/issues).
- Luma3DS's "An exception occurred" screen: a crash the game couldn't catch. Attach
  SD:/sms/log.txt (or log-prev.txt if the game has been started again since) and the crash dump
  the screen names (in SD:/luma/dumps/arm11/) to an issue.

Playing
-------
- The buttons are the GameCube controller's: the Circle Pad is the stick, the C-Stick moves the
  camera, L and R are the triggers, ZL is Z.
- R is a hard press, as the GameCube's R pushed all the way: Mario stops to aim FLUDD. ZR is a
  soft press: FLUDD sprays while Mario moves. SELECT makes R a soft press too, and SELECT again
  switches it back; the bottom screen shows which, and settings.txt's r_press sets the one R
  starts with. With zr_press = opposite, ZR is whichever press R isn't.
- If Mario drifts without you touching the Circle Pad, raise settings.txt's stick_deadzone.
- To turn the C-Stick's camera the other way, set settings.txt's camera_invert_x (left and right)
  or camera_invert_y (up and down) to on. A settings.txt from an earlier release doesn't have
  them: add the lines, as "camera_invert_x = on".
- START + SELECT quits.
- Saves go to SD:/sms/card-a/, and the log of the last run to SD:/sms/log.txt.
- settings.txt is read at start; each setting there has a comment saying what it does.

AI disclosure
-------------
This port was made with heavy AI assistance, and tested rigorously. Nearly all of its code,
scripts, patches and documentation were written by Claude, Anthropic's model, working through
Claude Code. ikevik directed the work and tested it throughout, in the Azahar emulator and on a
real New 3DS: play-testing through the whole game on the console, profiling runs, before-and-after
builds of each change, and a checker for the renderer's materials against the GameCube's own
arithmetic. The game's own code is the decompilation and PC port credited below. Expect mistakes
all the same; please report problems at https://github.com/ikevik/sms-3ds/issues.

Credits
-------
Built from, or with code from:
- doldecomp/sms (https://github.com/doldecomp/sms): the Super Mario Sunshine decompilation.
- chasem-dev/sms-english (https://github.com/chasem-dev/sms-english): its fork that the game code
  is built from.
- chasem-dev/sms-pc-port (https://github.com/chasem-dev/sms-pc-port): the native PC port this one
  is built on.
- chasem-dev/sms-switch (no longer public): shim headers and the layout of a console port.
- chasem-dev/sms-launcher (https://github.com/chasem-dev/sms-launcher): the bring-your-own-disc
  model.
- SalvieMundi/sms-3ds (https://github.com/SalvieMundi/sms-3ds): a fork of this port; its room for
  32 EFB copy readbacks a frame lets Noki Bay's goop maps all be read back.
- devkitPro's devkitARM, libctru and citro3d (https://devkitpro.org).
- The CIA builder: makerom (3DSGuy's Project_CTR, https://github.com/3DSGuy/Project_CTR) and
  bannertool (Steveice10's, in diasurgical's fork: https://github.com/diasurgical/bannertool).

Learned from:
- 2gifts/melee-3ds (https://github.com/2gifts/melee-3ds): the CIA builder that makes the HOME
  Menu art from the player's own disc.
- MiniBandit/MKW-3DS (https://github.com/MiniBandit/MKW-3DS): renderer ideas for citro3d.
- Dolphin (https://github.com/dolphin-emu/dolphin): how the GameCube's GPU behaves.
- Azahar (https://github.com/azahar-emu/azahar): the emulator every change is tested in first.

This port's own code is under the MIT licence (LICENSES/sms3ds.txt); the code it includes from
other projects keeps theirs, also in LICENSES.
