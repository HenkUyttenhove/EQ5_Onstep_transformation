# Transform old Skywatcher EQ5 into full Goto with Onstep+

## Why this project?
It's already a long time that I'm owner of an older Skywatcher EQ5 (black edition) that was sitting in a corner.
I already installed the default motorkit with support for ST4 commands.
However, this kit is really not intended to be used in a more modern set-up with NiNA or Kstars and therefore wasn't actually used.

<img src="images/764596668-324a2c5a-5a22-4724-a78f-61a50ebe5537.png" width="300">

In a first attempt, I have bought Nema17 motors, driver chips and ESP32, but the DIY was to difficult to solder and design.  
At the same time, I was also looking at a harmonic drive with OnStep and this project triggered me a lot.  
On a breadboard, I created a first version of the Onstep v2, but it was not what I targeted so I was looking for a motherboard taking the burden of soldering away and found the FYSETC E4 card.   (https://onstep.groups.io/g/main/wiki/32747)

## My requirements
- Have a recent Onstep firmware with speed control so GoTo works fine
- Reduce the number of boxes and cables by using a controller box and a single motor (concept LXD75 or Skywatcher AZEQ5)
- Support for [NiNa](https://nighttime-imaging.eu/), Kstars but even more Touch'n Stars



