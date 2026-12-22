# Mjolnir Trident — Minecraft Java 26.3

A resource pack that turns the trident into Thor's hammer (Mjölnir).

![Hammers stuck in the ground](preview.png)

## Features

- The trident is a hammer in your hand and in the inventory.
- A thrown trident, and one stuck in the ground, is a hammer too.
- Its own sounds for throwing, Riptide flight, hitting, landing and returning with Loyalty. If you would rather keep the game's own trident sounds, take the vanilla sounds zip below.
- Each zip is also a data pack: put it in a world's `datapacks` folder and tridents stuck in that world no longer disappear after a minute. Tridents thrown by Drowned still disappear, as in the vanilla game.

## Installation

1. Download one of the two zips:
   - [`Mjolnir_Trident_26.3v1.2.zip`](Mjolnir_Trident_26.3v1.2.zip): the hammer with its own sounds.
   - [`Mjolnir_Trident_26.3v1.2_vanilla_sounds.zip`](Mjolnir_Trident_26.3v1.2_vanilla_sounds.zip): the same hammer, but the trident keeps the game's own sounds.
2. Put it in `.minecraft/resourcepacks` and enable it at the top of Options → Resource Packs.
3. To keep stuck tridents from disappearing in a world, also put the same zip in `.minecraft/saves/<world>/datapacks`.

## Mace

[`Mjolnir_Mace_26.3v1.0.zip`](Mjolnir_Mace_26.3v1.0.zip) is a separate resource pack that turns the mace into the same hammer. Only the look changes: the mace keeps the game's own sounds. Put it in `.minecraft/resourcepacks` and enable it in Options → Resource Packs. It works on its own or together with either trident zip.

## Notes

- The thrown hammer is drawn by the pack's own shader. With an Iris shader pack enabled, a thrown trident keeps the trident's shape.
- On a server, the data pack part only works if the server owner installs it.
