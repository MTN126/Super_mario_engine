# Super Mario Engine

A 16-bit side-scrolling platform game written in x86 assembly (NASM) for DOSBox.
Course project for EL2003 – Computer Organization and Assembly Language, Fall 2026.

## Team

| Name | Roll number | Modules built |
|---|---|---|
| Tabish | 25I-0974 | 2, 3, 4, 5 (graphics, tiles, sprites, frame buffer), HUD, enemy movement and drawing |
| Muskan | 25F-0659 | 7, 9, 10 (keyboard handler, movement and physics, tile and entity collision) |

Repository: `https://github.com/MTN126/Super_mario_engine`

## Build and run

1. Install NASM and DOSBox (v0.74-3 or later).
2. Assemble. This produces a `.COM` file, so no linker is needed:

   ```
   nasm -f bin mario.asm -o MARIO.COM
   ```

3. Run in DOSBox:

   ```
   mount c c:\mario
   c:
   MARIO.COM
   ```

## Controls

| Key | Action |
|---|---|
| Left / Right arrow | Walk left / right |
| Left Shift | Run |
| Up arrow or Space | Jump (only from the ground) |
| Esc | Quit to DOS |

Debug keys: F1 (give Super Mario). Confirm this against the code before submitting, and list every debug key that stays in.

## How it works

- **Display:** VGA mode 13h (320 x 200, 256 colours) at segment `A000h`. The default VGA palette is used, with named colour constants.
- **Tiles and map:** 16 x 16 tiles. The level is a table of tile codes, 60 columns x 12 rows, one byte per tile. Row 0 is the HUD strip and the ground is rows 10 and 11. `GET_TILE` converts a pixel position to a tile code, and all collision uses it.
- **Sprites:** 16 x 16 bitmaps, one byte per pixel. Colour 0 is transparent. `DrawSprite` takes its parameters on the stack and can mirror a sprite so Mario faces left or right.
- **Camera:** `screen_x = world_x - camera_x`. Mario, enemies and items keep world coordinates, and only the draw position changes.
- **Procedures:** parameters are passed on the stack, and each procedure restores the registers it uses.

## Memory choices

- **Frame buffer:** the program shrinks its own memory block with `INT 21h AH=4Ah` to 64 KB, then allocates a second 64,000-byte block with `INT 21h AH=48h`. The segment number is stored in `BUFFER_SEG`. If the allocation fails, the program exits without touching the keyboard vector.
- **One frame:** clear the buffer with `rep stosw`, draw the map, enemies, Mario and HUD into it through `ES`, then copy it to video memory with one `rep movsw`.
- **Level map:** an original copy (`LEVEL_MAP_ORIG`) is never changed. The working copy (`LEVEL_MAP`) changes when blocks are hit and coins are taken. `RESET_LEVEL` copies the original back with a block move. Enemies are kept the same way.

## Game states

- **Playing:** the keyboard is read, Mario and the enemies move, collisions are resolved, the camera updates, and the frame is drawn.
- **Dying:** the controls and enemies freeze while Mario's death animation plays.
- **Life lost:** a screen shows the world name and the lives left, then the level restarts.
- **Game over:** shown when the last life is lost, with the final score.

## Enemies

Enemies are stored in a table of fixed 16-byte records (type, state, x with a fraction byte, y, direction, speed, vertical speed). Goombas and Koopas walk, turn at walls, and fall off ledges (Koopas turn at ledges). Their positions are stored in world coordinates.

## Deviations from the manual

| Deviation | Reason |
|---|---|
| Game speed uses the vertical retrace (`WAIT_FRAME`, port 3DAh), not a timer interrupt | The timer hook (Module 8) is not finished yet |
| Default VGA palette, no custom palette | The manual allows either, and it kept the art simple |

Update this table if you add more deviations. The manual requires every deviation to be listed.

## Bonus features

- Walking animation (stand and run poses that alternate while moving)
- Mirrored sprites so Mario and the enemies face the way they walk