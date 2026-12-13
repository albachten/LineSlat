# LineSlat - Daisy-chained fireworks controllers for line effects

This is an ARM Cortex M0 board with:
* SAMD21 cpu
* USB for programming & serial debug
* Cortex Debug connector for bootloader install & hw debug
* 8 Pairs of PyroClips (8 cues per station)
* 2 RJ45 connectors for daisy-chaining (power & serial comm)
* 915MHz Hope RFM95 Lora module (only populated in the master station)
* Powered by 18V external LiPo battery pack (master station only, slave stations are powered by the master station)
* OLED display

Note: this board can also be used as an 8 cue standalone fireworks controller.

The images show REV C: the v2.0 PCB with the rework in [REVC.md](REVC.md), including the [CapBoard](CapBoard/README.md) daughter board.
The board as first built is in [v2.0](v2.0/).

![PCB](revC/LineSlat.png)

![Schematic](revC/LineSlat.svg)

[Schematic pdf](revC/LineSlat.pdf)

