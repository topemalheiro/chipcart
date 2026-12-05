# Chipcart

A small retro game console that runs in a browser tab. It has its own scripting language and editors for code, sprites, tile maps and sound, and a whole game (code, art, maps and music) is saved as one cartridge file. The sound editor shows each sound as a waveform and a spectrogram.

## Goals

- A scripting language with its own compiler and VM
- A fixed 60 fps loop, a fixed palette, sprites and tile maps
- Sprite, map and sound editors
- A deterministic synth and sequencer: the same cartridge always renders the same samples
- Cartridge files that save and reload exactly

## Stack

TypeScript, Node.js and a web front end (canvas 2D).

## Status

Early design, no release yet.

## License

MIT
