# Reflex 2 Frame Warp for S.T.A.L.K.E.R. 2

Turns on NVIDIA Reflex 2 Frame Warp: each frame is shifted to the newest camera position right before it is shown, so the mouse feels more responsive.

## Install

1. Copy the `Stalker2` folder into the game folder (`...\steamapps\common\S.T.A.L.K.E.R. 2 Heart of Chornobyl\`) and overwrite.
2. In-game, set **NVIDIA Reflex** to On.
3. Raise the field of view by about 2 degrees (the mod zooms the image 4% to hide the screen edges).

**Ctrl+F10** turns Frame Warp on and off.

## Uninstall

Delete `Stalker2\Binaries\Win64\version.dll`, or run Steam > Verify integrity of game files to restore everything.

Only works with the current game version. After a game update, don't copy the exe over the new version.

## Files

- `version.dll` + `LatewarpBridge.ini`: the mod and its settings.
- `Stalker2-Win64-Shipping.exe`: game exe with a small patch, so the game loads Frame Warp.
- `StreamlineCore\...\*.dll`: NVIDIA Streamline 2.12 files, which include Frame Warp.

## Settings (`LatewarpBridge.ini`)

- `OverscanPercent=4`: how much of the screen edge is cropped. 0 = off.
- `NoWarpDistanceCm=50`: anything closer (weapon and hands) is not warped.
- `StartEnabled=1`: Frame Warp on at game start.
