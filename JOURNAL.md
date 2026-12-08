---
title: "RP2040 Custom Devboard"
author: "Pratham Rupera aka theonlydesigner"
description: "custom rp2040 devboard for a hackpad"
created_at: "2026-10-01"
---

ps: dates might look weird because this started for half life and i didnt ship there. timelapses are linked for most of it.

# October 1: Getting the KiCad ready
started in kicad schematic editor and put down the base parts. placed the rp2040 chip, ldo regulator and w25q128 flash. set power pins and gpio nets and it got messy fast [wires everywhere].

[Timelapse](https://lapse.hackclub.com/timelapse/koFGrANDHxOM)
![images](images/1.png)

**Total time spent: 0.8hrs**

# October 1(Part 2): Working on the Schematic
added dual-row header connectors so external stuff can connect. checked pin pitch and matched power, ground and gpio lines to my hackpad matrix. grid snap kept jumping around.

[Timelapse](https://lapse.hackclub.com/timelapse/AStz1b4Fhh6p)
![images](images/2.png)

**Total time spent: 0.25hrs**

# October 2: Fixing labels
found a bunch of wrong net labels and gpio pins. traced lines back to the rp2040, removed bad links and fixed the labels so routing wouldnt break later.

[Timelapse](https://lapse.hackclub.com/timelapse/vmYe6KXH--Wi)
![images](images/3.png)

**Total time spent: 0.23hrs**

# October 3: Finding the right parts and assigning footprints
assigned footprints to the parts. found 0402 footprints for resistors and capacitors and the qfn-56 footprint for the rp2040. checked pad sizes so parts fit right.

[Timelapse](https://lapse.hackclub.com/timelapse/lolXFzOe4yQK)
![images](images/4.png)

**Total time spent: 0.17hrs**

# October 4: Moving on to PCB
moved to pcb layout and made the edge cuts. placed parts in groups and put decoupling caps near rp2040 power pins with space left to route. swapped some big footprints for smaller ones to save space.

[Timelapse](https://lapse.hackclub.com/timelapse/BpPRrd9Gj9HX)
![images](images/5.png)

**Total time spent: 1.5hrs**

# October 5: Routing the left headers to chip
hardest part of the week and of course i forgot to start lapse on this 2hr block.

first time making an rp2040 board from scratch and routing gpio0 to gpio15 to the left headers without crossing traces or hitting drc errors was rough. watched kicad routing and via videos between tries, fixed clearance issues and got the left side routed.

![image 1](images/6_1.png)
![image 2](images/6_2.png)

**Total time spent: 2hrs**

# October 6: Right Side now
routed right-side gpio headers to the rp2040 and resistors. used vias to move between top and bottom layers and checked that traces didnt cross or run too close.

[Timelapse](https://lapse.hackclub.com/timelapse/k2gNUP4aI8xh)
![images](images/7.png)

**Total time spent: 0.55 hrs**

# October 7: Finishing up with Routes and pouring Ground Fill
finished remaining traces and added ground fill on top and bottom. some ground areas got isolated so i rerouted traces to connect them back.

[Timelapse](https://lapse.hackclub.com/timelapse/fekKvQMEnl0S)
![images](images/8.png)

**Total time spent: 0.55 hrs**

# October 8: Design Rules and fixing the errors
ran drc and got lots of clearance and connection errors. moved vias, changed trace widths and rerouted tight spots until errors cleared.

[Timelapse](https://lapse.hackclub.com/timelapse/nZIj2UNPu_0h)
![images](images/9.png)

**Total time spent: 0.65 hrs**

# October 9: Fixing a major error and silkscreen
found two swapped resistors near the crystal circuit, fixed them and rerouted around them. used vias with some ai help to fix isolated ground fills and added my username and hack club art to silkscreen.

[Timelapse](https://lapse.hackclub.com/timelapse/HYEuobokz6vN)
![images](images/10.png)

**Total time spent: 0.82 hrs**

# October 9: More silkscreen
checked silkscreen in black and white and picked hack club stickers that showed up clear on the back. exported gerber and drill files and checked pcba cost on jlcpcb.

[Timelapse](https://lapse.hackclub.com/timelapse/TIuRY7vu_TxT)
![images](images/11_1.png)
![images](images/11_2.png)

**Total time spent: 0.43 hrs**

# October 10: Figuring out BOM
uploaded cpl and bom to jlcpcb and fixed wrong rotations, part numbers and 3d positions. pcba cost was too high for my grant so i have to order bare boards and solder parts myself.

[Timelapse](https://lapse.hackclub.com/timelapse/_C8K82IgWKmQ)
![images](images/12.png)

**Total time spent: 0.53 hrs**

# October 11: Readme and Repo
made the bom and hunted down hard to find parts. dropped the hackpad part because grant budget wouldnt cover it. wrote readmes and organized the repo. happy with how it looks now before building.

![image 1](images/13_1.png)
![image 2](images/13_2.png)

**Total time spent: 1.7hrs**

# November 5: Adding LEDS
reviewer asked for an addressable led so i tried five leds first and had no space. kept one led, found a nearby gpio pin after trial and error and used vias to fix isolated ground fills.

![schematic](images/115_1.png)
![pcb](images/115_2.png)

**Total time spent: 1 hr**


**Total Time for the project: 11hrs(Rounded Off)
Tracked: 7.5 and other is untracked**
