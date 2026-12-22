# Flappy Santa Audio Visualizer

<img width="1172" height="834" alt="image" src="https://github.com/user-attachments/assets/b7914082-182f-4d45-9151-e74c1a54ff5c" />

An audio visualizer built with HTML, CSS, JavaScript, and the Web Audio API for **Hack Club Advent Calendar - Day 8**.

Instead of standard frequency bars, the visualizer turns the ice cave from my Day 2 game **Flappy Santa** into a live music scene using my original pixel-art assets!

## Features
- **Icicle frequency visualizer**: real-time FFT analysis moves bottom stalagmites and optional ceiling stalactites (`icicle.png`).
- **Flying Flappy Santa**: bounces and tilts smoothly to the bass through the cave corridor (`santa.png` and `santa new.png` switcher).
- **Scrolling ice cave background & snow**: speeds up with music energy (`world.png`).
- **Reactive bell & gift drops**: the golden bell swings on high frequencies (`bell.png`) and pixel gifts burst out on strong bass kicks (`gift1-3.png`).
- **Custom dark audio player**: play/pause, seek bar, duration readout, volume & mute controls.
- **Built-in Bosca Ceoil tune**: includes `assets/new_song.wav`, a short looping melody made in Bosca Ceoil Blue (click **Play My Tune**!).
- **Controls**: toggle ceiling icicles, toggle snow/gifts/bell, loop toggle, and adjust icicle height sensitivity.

## Live Demo
https://maslohaslo1234-spec.github.io/flappy-santa-visualizer/

## How to Run Locally
1. Clone or download this repository.
2. Open the folder in VS Code and run `index.html` using **Live Server** (recommended so the built-in `assets/new_song.wav` works cleanly with the Web Audio API).
3. Click **Play My Tune** to hear the looping Bosca Ceoil track, or click **Choose Audio** to upload any `.mp3` / `.wav` file.

## Related Project
- Day 2 game: [Flappy Santa](https://maslohaslo.itch.io/flappy-santa)
