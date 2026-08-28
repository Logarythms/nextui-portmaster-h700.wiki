Animal Crossing isn't in the PortMaster app — you download it yourself and copy a few files onto the SD card.

## What you need

- **The port:** the `opencrossing-anbernic-v0.5.0-armhf.zip` (or newer) from the [OpenCrossing-Anbernic releases](https://github.com/GabeConway/OpenCrossing-Anbernic/releases).
- **Your own disc image:** an `.iso` of the **USA** version of Animal Crossing (game ID `GAFE01`). Other regions won't run.

## Steps

Put the SD card in your computer and turn on **"show hidden files"** (one folder you'll need starts with a dot). Open the zip, then copy onto the card:

1. The **`ac-gc`** folder (it's inside the zip's `ports` folder) → into `Roms/Ports (PORTS)/.ports/`
2. **`Animal Crossing.sh`** — copy this **same file into two folders** (don't skip the second one):
   - `Roms/Ports (PORTS)/`
   - `Roms/Ports (PORTS)/.ports/` (the hidden one)
3. Your **`Animal Crossing.iso`** → into `Roms/Ports (PORTS)/.ports/ac-gc/rom/`

Put the card back and start **Animal Crossing** from the Ports list. The first launch takes a moment while it sets itself up. Your save is stored inside `ac-gc`, so it's safe if you re-copy the port later.
