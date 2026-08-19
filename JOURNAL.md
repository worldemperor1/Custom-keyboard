# Work logs  

## 1. Keyboard schematic (5 hours 17 mins)  

![My Keyboard Schematic](./images/1/my-keeb.svg)
![My RGB Schematic](./images/1/my-keeb-RGB.svg)

**What I did:**

I am almost done with the schematic! I am only missing the footprints. I added RGBs, an RGB toggle switch, and a rotary encoder to my keyboard schematic.

**Problems I encountered:**

* I got stuck on the net labels and had to redo the circuits a few times. I didn't know how labels worked and thought I had to place one at each pin so it would automatically connect them all.

![Labels](./images/1/Labels.png)

* I also realized after copy-pasting all my RGB circuits that my capacitors weren't connected to my VDDs, so I had to manually rewire all 83 of them.

![RGB](./images/1/RGB.png)

* I also ran into some issues with formatting the journal markdown and committing on Github.


## 2. Keyboard PCB (5 hours 54 mins)

**Problems I encountered:**

I messed up the grid and took too long before realizing it. I had to search online for the size of the keyboard and the keys and redo my layout.  

![My Keyboard PCB halfway](./images/2/PCB_half.png) 

**What I did:**

* I added the footprints and placed the switches and the microcontroller on the PCB. 

![My Keyboard PCB](./images/2/PCB.png)

* I removed the extra switch and RGB I had. 

* I changed the capacitors to bigger ones, so instead of 0603 I am now using 0805.


**Potential issues:**

The microcontroller seems too close to the switches beside it.


## 3. Diodes PCB (2 hours 5 mins)

**What I did:**

I added the diodes in my PCB and fixed a few switch alignments.

![My Diodes PCB](./images/3/Diodes.png)

**Problems I encountered:**

To make the diodes' ratsnest align with their corresponding switch, I had to snap the diodes' pin onto the switches' pin and then place them. Doing this manually took a lot longer than expected, maybe I should have just changed to a really smaller grid size.

**Issues to fix:**

The 2u stabilizers are overlapping with the diodes.

## 4. RGB PCB (4 hours 26 mins)

**What I did:**

* I added the RGB LEDs and the capacitors in my PCB.

![My RGB PCB](./images/4/RGB.png)

* I fixed the overlapping issue by moving the diodes a bit further away from the 2u stabilizers. I also flipped the diodes on the back layer for a cleaner front layer.

* I realized that my bottom-left keys (such as "Ctrl", "Windows", and "Alt") were actually 1.25u, instead of 1u, so I had to redo the bottom row's layout.  

* Finding a tactile switch and its cap that fits my keyboard was difficult, so I changed the RGB toggle switch to a rotary encoder, which gives me more control over RGB customization.  

Here is the updated schematic:

![My new SCH](./images/4/my-keeb.svg)


**Problems I encountered:**
* Managing the grid snapping and spacing for the capacitors was difficult when placing them to the left of the RGB LEDs. I ended up placing them underneath the RGB LEDs instead.

![Grid](./images/4/Grid.png)


## 5. Routing the copper traces (6 hours 14 mins)

**What I did:**  
* I routed the copper traces. 

* I rotated the RGB LEDs and relocated the capacitors to the right side of the LEDs because routing took more steps with the capacitors underneath the RGB LEDs. 

![Capacitor](./images/5/Capacitor.png)

**Problems I encountered:**

* I forgot I had to let the USB cable connector stick out of the PCB, so I had to redo the routing. 

![USB](./images/5/USB.png)

![Keyboard](./images/5/Keyboard.png)

* My new routing is still problematic because the RGB GPIO pin on my Raspberry Pi is blocked by surrounding traces.

![Routing](./images/5/Routing.png)

**What I will do next:**

* Swap my pin assignmnts on my Raspberry Pi in the schematic to match my current PCB layout and simplify the trace routing.

## 6. Fixed routing (6 hours 43 mins)

**What I did:**

* I updated my Raspberry Pi's schematic to match my PCB's layout.

![Schematic](./images/6/SCH.png)

* I redid my routing with the updated GPIO pins, made the routing cleaner, and routed the +5V power traces. I also made them thicker than the data lines.

![UpdatedPCB](./images/6/UpdatedPCB.png)

* I manually added via routing for my GND pins on the RGB LEDs and capacitors, which took a lot of time.

![GND](./images/6/GND.png)

**Here is the current final version of my PCB:**  

![PCB](./images/6/PCB.png)

**Problems I encountered:**

* Having a daisy chain for my RGB LEDs  could cause a voltage drop at the end of the chain, so I redid my routing and changed the +5v routing to a main line that branches off each into each row. 

![Branch](./images/6/Branch.png)

## 7. Updated and fixed my routing (1 hour 10 mins)

I took a small break and now I am back on this project! 

**What I did:**

* I redid my entire RGB layout. Instead of connecting the power trace to the RGB LEDs first, the trace now connects to the capacitor first. 

* I made my GND trace wider to match my 0.4mm power trace width.

![GND](./images/7/GND.png)

* I moved some traces away from the stabilizer holes.  

**Here is the current final version of my PCB:**

![PCB](./images/7/PCB.png)

**What I will do next:**

* Start designing the keyboard case.

## 8. Bottom part of keyboard case (2 hours 41 mins)

**What I did:**

* I made the bottom case! However, I am still missing the screw holes and the USB port hole.  

![Case](./images/8/Bottom%20case.png)

**Problems I encountered:**

* It took me a long time before figuring out how Onshape works. I was confused by the Part Studio, the Assembly, the in-context editing. I also couldn't find the buttons from the KEEB tutorial.

* I didn't know how to align my sketch with the keyboard model, my sketch was somehow bound to the axis plane.

![Plane](./images/8/Plane.png)

* I made a few spacing errors. The Raspberry Pi was sticking out through the bottom of the case.

![Raspi](./images/8/Raspi.png)

## 9. Updated my PCB and keyboard case (3 hours 5 mins)

I asked a friend to review my PCB and made a few modifications to it.  

I also currently have a dilemma regarding my keyboard case. I am not sure which material I should use for printing my case. Each material has its own pros and cons, and my design will be influenced by the choice I make. For example, I will have to add supports and grids to reduce warping, or split my case due to print dimension limits. Currently, I've just made my walls thinner.

![Case](./images/9/Case.png)

**What I did:**

* I rounded the corners of my PCB.

* I added stitching GND vias to prevent the copper islands from becoming isolated. The stitching vias are not really necessary for a keyboard, but since my ground planes are fragmented, adding a few vias wouldn't hurt.

![GND](./images/9/GND.png)

* I also added a level shifter for my RGB data routing. The LEDs could technically work without the level shifter, but since this is my first hardware project, I wanted to make sure it works without problems.

![Level](./images/9/Level.png)  

**Here are my new schematics:**

![Keeb](./images/9/my-keeb.svg)

![RGB](./images/9/my-keeb-RGB.svg)

## 10. Bottom case (7 hours 58 mins)

It took me many hours to try different placements and designs to prevent potential warping. I sent my design to a few Slack channels for advice and I am currently waiting for replies. (I have also been quite busy recently, so this log covers the progress I made about 2 days ago.)

**What I did:**

* I removed the double wall and added a grid to the keyboard floor to prevent warping (hopefully). 

![Grid](./images/10/grid.png)

* I added screw pillars and a USB-C port hole. I also removed a few grids below the Raspberry Pi because of limited space.

![keyboard](./images/10/keyboard.png)

![Pico](./images/10/Pico.png)

* I added 3D models in KiCad.

![Kicad](./images/10/Kicad.png)

**Problems I encountered:**

* I redid the design of my screw pillars a couple of times. I started with something simple, but I forgot that my top pillar needed to be larger because of the heat-set inserts, which would have made my top walls too thin.

![Cylinder2](./images/10/Cylinder2.png)

![Screw](./images/10/Screw.png)

* When I moved the cylinders outward, they created small gaps in the corners and along the grid. To fix this, I decided to make islands instead.

![Cylinder1](./images/10/Cylinder1.png)

![Gap1](./images/10/Gap.png)


* I had some difficulty with the dimensions of the USB port because I am using a USB-C Raspberry Pi instead of the micro-USB version. It took me some time to find the dimensions online. Since I wasn't sure about the clearance and the top-mount design, I finally decided to go with a large rectangular hole with a wall just to keep the dust out.

![USB](./images/10/USBport.png)

![Fillet](./images/10/Fillet.png)

## 11. Plate (6 hours 49 mins)

This took me many more hours than what I logged. I didn't count the time spent researching, trying to figure out how to design a plate, and choosing material. 

Making my plate out of fiberglass costs around 30$, which is quite expensive, so rip, I wasted all my time on Kicad. I decided to look into 3D printing instead.

I quoted my plate design on JLCPCB 3D using SLS Nylon, which came out to a reasonable 13$. However, my plate is only 1.5mm thick, and JLCPCB requires a minimum thickness of 2 mm. I guess I will redesign my plate again. :(

**What I did:**

* I made my bottom case smaller and thinner to save money. I also discovered that, somehow, FDM printing is more expensive than SLS Nylon on JLCPCB 3D.

![Bottom](./images/11/bottom.png)

* I made a keyboard plate designed for top mounting. A potential issue is that, depending on the material I use, the center lacks screw supports and might bend downward.

![Plate2](/./images/11/plate2.png)

**Problems I encountered:**

* I wasn't sure about the dimensions and tolerances for the switch holes. I tried different sizes and ended up using 14.1mm for the switch cutouts. Since I originally planned to make my plate out of fiberglass, I also had to make sure that the corners (designed with a 0.5 mm fillet) wouldn't overlap with the switches.

![Fillet](./images/11/fillet.png)

* I ran into many issues with the stabilizer holes. I couldn't find reliable dimensions online, so I had to use my 3D model to make custom-sized holes. I tried using a DXF file to generate a few sample holes, but they had strange dimensions (like 13.9955mm) and every line was broken with no constraints whatsoever. As a result, I had to manually redo my entire plate layout. Trying to fix the stabilizer holes was a nightmare because the lack of constraints made it impossible to figure out what was breaking.

![stabs](./images/11/stabs.png)

![hole](./images/11/hole.png)

* I initially made my stabilizer holes in an "H" shape, but later I removed them because the thin section circled in blue (see image below) could easily break whether the plate was made of fiberglass or 3D printed.

![H1](./images/11/H1.png)
![Plate1](./images/11/plate1.png)
![H2](./images/11/H2.jpg)

* I wanted to check the price of a fiberglass plate first, so I exported my sketch to KiCad. Unfortunately, my sketch had broken lines in KiCad.

![Kicad](./images/11/Kicad.png)

![Kicad3d](./images/11/Kicad3d.png)

## 12. Final design (hopefully) (7 hours 23 minutes)

I took some time off again, but now I am back!

**What I did:**

* I added a few supporting pillars to the bottom case.

* I made a few changes to the keyboard dimensions, including the screw pillar height and the USB port hole.

![bottom](./images/12/bottom.png)

* I modified the top case design. I decided to change to an integrated plate.

![top](./images/12/top.png)

**Problems I encountered:**

* I updated my PCB STEP file, and it broke everything. Fortunately, Onshape allowed me to create a branch from an earlier version, restoring my progress. I thought I had to redo everything. T-T

![broken](./images/12/broken.png)
![broken1](./images/12/broken1.png)

* What took me so long was that I kept redoing and tweaking the design because it wasn't satisfactory. I was debating whether I should keep doing a top-mount or just go with an integrated-plate design. At least I've made a design that satisfies me.

Here is the top-plate design that I abandoned: 

![first](./images/12/first.png)
![pillar](./images/12/pillar.png)