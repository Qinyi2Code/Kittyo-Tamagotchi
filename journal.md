---
title: "Kittyo Tamagotchi"
github: (https://github.com/Qinyi2Code/Kittyo-Tamagotchi)
description: "Handheld Digital Pet"
created_at: "December 30, 2026"
---

# December 30: <Schematic Design>

I set up Kicad and easyeda2kicad. I imported the symbols and wired everything according to the tutorial. I had a little problem figuring out how to import the symbols from easy2kicad but with some help online, I got it done.

<img width="1165" height="1239" alt="image" src="https://github.com/user-attachments/assets/d05d7bb3-c83b-494a-ad7d-d16084b64aa9" />

**Total time spent: 2h**

# December 30: <Assigning Footprints>

I assigned the symbols used in the schematic to footprints added from easy2kicad. I ran into issues with finding the footprints but found I had linked it to the outermost extracted folder instead of the nested one for the esp32 footprint.

<img width="1278" height="800" alt="{C46331C1-2D03-498C-A958-02A8A9587452}" src="https://github.com/user-attachments/assets/e4082b3c-7a43-40de-9e11-950d8c000840" />

**Total time spent: 30m**

# December 30: <PCB Layout and Footprint Fixes>

I updated the PCB from Schematic editor, created a circular PCB board, and arranged everything cleanly onto the board. Then, I fixed some of the footprints that would cause shorts or were not properly numbered. 

<img width="641" height="794" alt="{704FD053-784A-4067-AA38-E4C09B9095F6}" src="https://github.com/user-attachments/assets/68d89d66-1781-4dd2-bf3c-e33a8250e6c4" />

**Total time spent: 1h**

# December 30: <PCB Routing and DRC>

I routed the components on the PCB and fixed the DRC errors. I rearranged some components and flipped the ESP to the other side to make routing easier. 

<img width="642" height="800" alt="{DA9E3A76-231E-4F58-86A1-D28DFBFEFC8F}" src="https://github.com/user-attachments/assets/c584d861-c760-43e3-8b7a-750a20572fec" />
<img width="956" height="534" alt="{107D4EDE-6009-41DE-AD3A-F59EF6C9EBE9}" src="https://github.com/user-attachments/assets/b2560e87-e39f-4ffb-8268-9b553b3f475d" />
<img width="956" height="531" alt="{E321B960-D658-4D08-ADB3-E61F71FA467D}" src="https://github.com/user-attachments/assets/80791e01-b924-464f-9967-13208f8c1475" />


**Total time spent: 1h 30m**

# December 31: <Case Modeling in Fusion>

I imported all electronic components as well as the PCB into Autodesk Fusion. I modeled a circular case around the components and moved everything roughly where it's supposed to be. The components may not be exactly where they are supposed to but I left enough clearance in the case to compensate. 

<img width="1280" height="800" alt="{D23CC937-42D4-4FFB-BB97-36F6C10E5F49}" src="https://github.com/user-attachments/assets/ab45643d-d023-49ee-8094-45fffb5f3baf" />

**Total time spent: 1h**

# December 31: <Firmware>

I set up Arduino IDE along with the required libraries and wrote the code based off the tutorial. I had to get lots of help from AI because I'm not very good at coding and have no idea how to make sprites. 

<img width="1280" height="794" alt="{4427D35D-5907-4451-A4D8-313E7C3D9318}" src="https://github.com/user-attachments/assets/348f1876-4dff-4045-b569-fe910283b1d0" />

**Total time spent: 30m**


