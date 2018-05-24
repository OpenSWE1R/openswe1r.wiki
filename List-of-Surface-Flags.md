These flags determine the reaction of the vehicle with surfaces.  
Some surfaces do not have any flags at all, probably at least the ones that cannot interact with the racer anyway.
  
This turns on a string display near the "repair" text:  
`(gdb) set *(uint32_t*)Memory(0x50C88C)=1`  
The display disappears some time after the flags have changed for the last time.  
  
The name in the table is shown as displayed by this debug feature.

| Value | Name | Description |
|---|---|---|
| 0x1 | ZOn | Turns on the vertical control (anti-gravity tubes) |
| 0x2 | ZOff | Turns off the vertical control (anti-gravity tubes) |
| 0x4 | Fast | Adds 200 forward speed. |
| 0x8 | Slow | Slows the podracer down compared to Flat. |
| 0x10 | Swst | Unknown, occurs on the track Baroo Coast. |
| 0x20 | Slip | Used on ice to let the podracer slip. |
| 0x40 | Dust | |
| 0x80 | Snow | |
| 0x100 | Wet | |
| 0x200 | Ruff | |
| 0x400 | Swmp | Unknown, maybe stands for "Swamp". |
| 0x800 | NSnw | Probably "No Snow". Used in tunnels to avoid snow from appearing. |
| 0x1000 | Mirr | Enables rendering of the reflection below the track. |
| 0x2000 | Lava | Lava. |
| 0x4000 | Fall | Lets the podracer explode on collision. *In Z-mode, it will immediately kill you, even in the air.* |
| 0x8000 | Soft | |
| 0x10000 | NRSp | Probably stands for "No Respawn" and indicates that a podracer should not respawn here. Used in pits or shortly before jumps |
| 0x20000 | Flat | Normal flat surface. No speeddown. |
| 0x40000 | | |
| 0x80000 | | |
| 0x100000 | | |
| 0x200000 | | |
| 0x400000 | | |
| 0x800000 | | |
| 0x1000000 | | |
| 0x2000000 | | |
| 0x4000000 | | |
| 0x8000000 | | |
| 0x10000000 | | |
| 0x20000000 | Side | Instructs AI to drive sideways / roll? (Occurs on Ord Ibanna and Tatooine tracks.) |
| 0x40000000 | | |
| 0x80000000 | | |