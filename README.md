# HiFi XI texture pack

Sharper textures for FINAL FANTASY XI on Phoenix, for players of the HiFi XI plugin. The scenery, ships, furniture and
characters' gear and hair are drawn at two to four times the game's own resolution.

The pack never changes a game file. HiFi XI reads it from its own folder and keeps it on the graphics card, so the game
itself still loads its small original files and its memory stays small. Anything the pack doesn't have is drawn with the
game's own texture.

## What you need

- **[HiFi XI](https://github.com/relliko/hifixi/releases) 0.68 or newer.**
- **About 17 GB of free disk space** while the pack is made. The finished pack is about 7 GB.
- **A graphics card with 4 GB of memory or more.** A typical area takes 100 to 250 MB of it, a crowded city more. When the
  card is nearly full, HiFi XI skips the sharpest level of new textures and then hands the least recently seen characters
  back to the game's textures, so a smaller card still works, just less sharply.

## Make the pack on your own PC

1. **Get the tool.** Download `hifixi-texpack-v0.3.zip` from the
   [texpack-v0.3 release](https://github.com/relliko/hifixi-enhanced-textures/releases/tag/texpack-v0.3) and unzip the whole
   zip anywhere, but not inside the game's folder.
2. **Close the game** and double-click `hifixi-texpack.exe`. Windows may warn that it doesn't know the program, because it
   isn't signed: **More info**, then **Run anyway**.
3. Check that **Phoenix's folder** is right. It's the one with `bootloader`, `plugins` and `SquareEnix` in it, usually
   `C:\Games\PhoenixXI`.
4. Press **Make and set up**. The first time, it asks to download the upscaler (43 MB, from its authors' page on GitHub).
5. When it says **Done**, start the game. The textures are on.

The whole game took 42 minutes on an RTX 4070 Ti; a slower graphics card takes longer. The bar shows how far it is and about
how long is left.

- **Stopping:** press **Stop** or close the window. What's finished is kept, and **Continue** goes on from there.
- **Starting the game meanwhile:** the tool waits, and goes on a minute after you close the game.
- **When Phoenix updates the game:** run it again and press **Update**. It makes only what changed.
- **If you have the ready-made pack from "Version 0.1":** delete `bootloader\hifixi-pack` first. Its textures would all be made
  again, and the old ones would go on taking up space.

### What it does

It reads your own game files, makes each texture bigger on your graphics card with the HDCube upscaling model (trained on
GameCube and Wii textures, which are compressed the way FFXI's are), keeps every hand-painted texel's colour, and compresses
the result as BC7. Scenery is made at 2x, characters and other models at 4x. Then it adds **relief** to the scenery, so stones,
bricks and bark catch the light by their own bumps.

Setting up means:

- the pack goes into `bootloader\hifixi-pack`, where HiFi XI looks for it;
- the pack and its relief are turned on in HiFi XI's settings (`config\hifixi\settings.ini`);
- if you have the old `hifi-textures` overlay, it's taken out of XIPivot's list (`config\pivot\pivot.ini`), because the pack
  replaces it. Your other overlays stay as they are, and the overlay's files aren't deleted.

Each settings file is copied beside itself (`.before-texpack-...`) before it's changed. No game file is ever changed. The pack
isn't an XIPivot overlay, so there's nothing to add to XIPivot.

### From the command line

The window does the same as these, run in the tool's folder with the game closed (PowerShell needs `.\` in front, as here;
Command Prompt takes it too):

```
.\hifixi-texpack get-upscaler
.\hifixi-texpack make --ffxi "C:\Games\PhoenixXI\SquareEnix\FINAL FANTASY XI" --out C:\Games\PhoenixXI\bootloader\hifixi-pack
.\hifixi-texpack heights --kind zone --ffxi "C:\Games\PhoenixXI\SquareEnix\FINAL FANTASY XI" --pack C:\Games\PhoenixXI\bootloader\hifixi-pack
.\hifixi-texpack setup --ashita C:\Games\PhoenixXI
```

`make --kind zone` makes the scenery only, which is quicker. Ctrl+C stops it, and the same command goes on from there. The
commands want 20 GB more free disk space than the window does; `--reserve-gb 2` asks for as little as the window.
`progress.txt` in the pack folder says how far it is, and `texpack.log` has everything it said.

## Install a pack you already have

1. Close the game.
2. Unzip the pack so you have a folder named `hifixi-pack` inside the `bootloader` folder, next to HiFi XI's `dxgi.dll` and
   `d3d8.dll`. On Phoenix that is usually:

   ```
   C:\Games\PhoenixXI\bootloader\hifixi-pack\pack.idx
   C:\Games\PhoenixXI\bootloader\hifixi-pack\pack-000.bin
   ...
   C:\Games\PhoenixXI\bootloader\hifixi-pack\pack-006.bin
   ```

   `pack.idx` and every `pack-NNN.bin` file must be there. Make sure you didn't end up with `hifixi-pack\hifixi-pack\`.
3. Start the game. Open the HiFi XI menu (`/hifi`), go to the game's tab, and tick **Use the texture pack** in the "Texture
   pack" section at the bottom. Or type:

   ```
   /hifi textures on
   ```

   The setting is saved, so it stays on next time. If HiFi XI can't find the pack, the section says so.

## What you'll see

- **Characters** switch to the pack within a second or two.
- **Scenery** switches at the next area you enter, not the one you're standing in. After you arrive somewhere, the ground and
  walls look soft for 2 to 4 seconds and then sharpen. That is the pack loading in the background, not a bug.
- The menu's "Texture pack" section shows how much of the current area and of the characters around you comes from the pack,
  for example "This area: 27 of 29 scenery textures from the pack". A few textures are never in it; they stay as the game's.
- **Relief:** stones, bricks and bark have bumps that catch the light, if the pack was made with relief (v0.3 always adds it).
  **Depth from the texture pack (experimental)** in the menu makes cobbles and bricks stand out further; it's off until you tick it.
- **Mog Houses** stay as the game draws them (HiFi XI doesn't draw those rooms itself), but characters in them still get
  the pack.
- **Areas served by another XIPivot overlay** (for example the zitah-canopy overlay in The Sanctuary of Zi'Tah) keep that
  overlay's look and get nothing from the pack.
- **Gear that uses colour palettes** stays at the game's own resolution.

## Commands

| Command | What it does |
|---|---|
| `/hifi textures on` | Use the pack (saved). Scenery switches at the next area. |
| `/hifi textures off` | Stop using it (saved). Everything goes back to the game's own textures at once. |
| `/hifi textures compare` | Flip to the game's textures and back, to compare. Frees nothing, switches at once. |
| `/hifi textures reload` | Read the pack folder again, for example after replacing it. |
| `/hifi textures status` | What the pack is doing: how much is loaded, on the graphics card, and why anything was left out. |

## If something is wrong

- **The tool says it couldn't be finished:** the reason is in the window, and `bootloader\hifixi-pack\texpack.log` has the rest.
  Pressing **Continue** goes on from there. If the upscaler failed, update your graphics driver first.
- **The menu says "No texture pack yet":** the folder isn't where HiFi XI looks. Check step 2 of Install, then
  `/hifi textures reload`.
- **"Texture pack can't be used: ..."** in the menu: the folder is damaged or incomplete, or a file is missing. Copy the whole
  folder again (with the game closed) and `/hifi textures reload`.
- **Some textures stay soft:** a pack is made from one set of game files. Where Phoenix's files have changed since, those
  textures simply aren't upgraded; nothing breaks.
- **The game hangs or crashes:** after a graphics card crash HiFi XI starts the next session with the pack off. Type
  `/hifi textures on` to use it again, and please send the crash report and `bootloader\hifixi.log`.

## Uninstall

1. Type `/hifi textures off` (or untick "Use the texture pack").
2. Close the game and delete the `bootloader\hifixi-pack` folder.

Nothing else was changed, so nothing else needs undoing.

## Notes

The pack is the game's own textures upscaled. FINAL FANTASY XI and its artwork belong to SQUARE ENIX. This pack is an
unofficial fan modification, not made or supported by Square Enix or by Phoenix.

Third-party software the tool uses (texconv, the HDCube model, Real-ESRGAN) and their licences: `THIRD-PARTY-NOTICES.txt`.

## For developers

The sources here are copied from [HiFi XI](https://github.com/relliko/hifixi), which keeps the pack format its plugin
reads (`SOURCE.txt` names the commit; `tools/synced.txt` lists the files). Change them there, then
`python -I tools/sync_from_hifixi.py <hifixi checkout>`. `build\texpack_test.exe` runs the tests; the ones that need
the game's files skip themselves when the game isn't installed. The pack format: `docs/texture-pack/format.md`.
