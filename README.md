# Mixamo Pixel Sprites

Turn any Mixamo character into 8-direction pixel-art sprite sheets, right in your browser. Give it new moves from a library of 342 free animations, watch it walk and run as a pixel sprite, and download the sheets (plus the 3D model) for your own games.

**[Try it live](https://toltecs101.github.io/mixamo-pixel-sprites/)**

![The soldier from Mixamo running as a pixel sprite in the stage](docs/preview.png)

## What it does

- **Bring your own character.** Drop in a Mixamo `.fbx` (downloaded as FBX Binary, With Skin) or a `.glb`. Any animation that came with it is rendered too.
- **Pixel art, not a filter.** Each frame is rendered in 3D from a 28° camera at 4x size, shrunk to a 128 px frame, cut to the character's own 16-colour palette and outlined.
- **8 directions.** Every move is drawn facing S, SE, E, NE, N, NW, W and SW.
- **342 moves to learn.** Animations from Mesh2Motion and KayKit, retargeted onto your character's skeleton. Each card in the gallery previews your character doing the move as a pixel sprite. Tap one to learn it.
- **Walk and run in the box.** WASD walks, Shift runs, or hold the box on a phone. Clips named Walk and Run are used, with the speed read from the clip so the feet stay planted. If your files have no walk or run, your character learns the library's.
- **Downloads.**
  - One move's sprite sheet (`.png`)
  - One move as a 3D model plus its sheet (`.zip` with `.glb`, `.png` and `.json`)
  - A pack of any moves you tick: one `.glb` with every move as a named animation, a sheet per move, and a `.json` manifest
- **Private.** Everything runs in your browser. Your files are never uploaded.

## Sprite sheet layout

![A Running sprite sheet: 8 rows of directions, 8 frames each](docs/sheet-running.png)

- Frames are 128 x 128 px. Rows are directions, top to bottom: S, SE, E, NE, N, NW, W, SW. Columns are frames in order.
- The feet are at (64, 121) in every frame. Use that as the sprite's pivot.
- Moves are baked in place: travel is taken out of the hips, so your game moves the sprite.
- The `.json` next to each sheet gives the frame count, frames per second and whether the move loops.

## How to use it

1. In [Mixamo](https://www.mixamo.com), pick a character and download it as **FBX Binary** with **Skin: With Skin**.
2. Open the page and choose the file, or drop it anywhere on the page.
3. Tap moves in **Give it new moves** to learn them; the selected one plays in the box.
4. Use **Download this action** under a sheet, or tick moves in **Download a pack**.

To add more of your own Mixamo animations, download each as FBX Binary (With or Without Skin) and use **Add animations**.

## Running it yourself

It's a single file: `index.html`. Serve it from any static host (GitHub Pages, Netlify, your own site) or open it locally through a small web server. It loads three.js from jsDelivr and its fonts from Google Fonts, so it needs an internet connection.

## Credits and licences

- **Code:** MIT licence, see [LICENSE](LICENSE). Made by VOIDMONKX.
- **Moves:** the [Mesh2Motion](https://github.com/scottpetrovic/mesh2motion-app) animation library (motion by Quaternius and others) and [KayKit Character Animations](https://kaylousberg.itch.io/kaykit-character-animations) by Kay Lousberg, released under CC0.
- **[three.js](https://threejs.org):** MIT licence, loaded from jsDelivr.
- **Fonts:** Silkscreen and Barlow, from Google Fonts, under the SIL Open Font License.
- **Characters:** none are included. Characters you download from Mixamo are covered by Adobe's Mixamo terms.
