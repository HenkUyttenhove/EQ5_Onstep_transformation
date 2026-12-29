# Transform old Skywatcher EQ5 into full Goto with Onstep+

## Why this project?
It's already a long time that I'm owner of an older Skywatcher EQ5 (black edition) that was sitting in a corner.
I already installed the default motorkit with support for ST4 commands.
However, this kit is really not intended to be used in a more modern set-up with NiNA or Kstars and therefore wasn't actually used.

<img src="images/764596668-324a2c5a-5a22-4724-a78f-61a50ebe5537.png" width="300">
<img src="images/20261226_154236_small.jpg" width="300">


In a first attempt, I have bought Nema17 motors, driver chips and ESP32, but the DIY was to difficult to solder and design.  
At the same time, I was also looking at a harmonic drive with OnStep and this project triggered me a lot.  
On a breadboard, I created a first version of the Onstep v2, but it was not what I targeted so I was looking for a motherboard taking the burden of soldering away and found the FYSETC E4 card.   (https://onstep.groups.io/g/main/wiki/32747)

## My requirements
- Have a recent Onstep firmware with speed control so GoTo works fine (requires the serial controlled TMC2209 drivers)
- Reduce the number of boxes and cables by using a controller box and a single motor (concept LXD75 or Skywatcher AZEQ5)
- Support for [NiNa](https://nighttime-imaging.eu/), [Kstars](https://kstars.kde.org/download/linux/) but even more [Touch'n Stars](https://touch-n-stars.eu/)
- All is 12V powered
- Wifi enabled for remote control via network
- Controller board with USB for stability 

## How is was build
As I couldn't find any 3D models online for the different housings I needed, I designed all housings myself based upon measurements on the mount.
The logic for building was first to focus on the fixation plate to have a good basis, create the box and check if we can still rotate the axes and if the cables are not blocking any rotation.   After 4 builds and prints, I finally had a design that worked.

**Some lessons learned:**
- Make sure that the fixation plate for the RA is small and low close to the mount due to the gears, cables and the head fixation screws
- Use small intermediate test prints and redesign immediate after review (not to forget limitations)
- Don't put connectors to close to walls or each other as the fixations may touch each other
- Belts are less sensitive than gears and the metal off-the-shelve alu gears/belts are not fitting the EQ5 due to obstructions

### The RA motor housing
The RA motor housing includes the FYSETC E4 card [Howto manual](https://onstep.groups.io/g/main/wiki/32747), the Nema17 RA motor, a DC input (2.1mm), a DC output (jack connectors), a GX12 4-Pin Male, an opening for the USB at side and an opening for the reset at the top.

<img src="images/RAmotor.jpg" width="300">

### The DEC motor housing
This housing only includes the Nema17 DEC motor and again a GX12 4-Pin Male connector.

<img src="images/DECmotor.png" width="300">

### The housing for the PINS PI4 controller
Normally, I use a miniPC with a full blown NiNA installation.  However, I didn't have a miniPC available and wanted something compact.  As I also considered the mount as portable, I wanted to have the experience of a ASIAIR so went for the [Touch'n Stars](https://touch-n-stars.eu/) combined with the [PINS](https://github.com/nitr57/pins).  Note that PINS is a Linux distribution running on PI4 and PI5 with INDI drivers.  Remote desktop is possible (VNC) but not required as all settings of PINS can be set in the Touch'n Stars interface.
The most important part in the housing was a 12V to 5V convertor I soldered on the PI4 so I don't have any need for USB power.  I used the Hailege 5pcs 3A DC-DC Step Down Buck Power Module Power Regulator Power Conversion Module 24V to 12V 5V 3V Adjustable, as this device is able to deliver 3A, what is normally sufficient for PI4.  Note that the PI5 has much higher power needs and because not required for PINS, I would advise the PI4 instead.  Both devices are in the same housing.  The housing only has a DC 2.1mm power input and I have printed a Vixen holder, so the PINS can easily fit below my ED100.  Good for weight and very clean.

<img src="images/PI_PINS.jpg" width="300">
<img src="images/20261221_132604_small.jpg" width="300">

### The plate for the electronic focuser
As the motherboard has 4 motor drivers, you can easily add an electronic focuser and because I had the older motors with mechanical gearbox, I used one of those on a plate.  The plate needs to be adapted to the telescope and because I used here a Skywatcher ED100, I could have used a ring or the saddle for the finderscope.  I went for the latter as it's the most compact mount.

<img src="images/focusplaat.jpg" width="300">

### Additional:  3D printed gears (20 and 30 teeth)
I had a dual problem with the gears I bought [20-60T-5B-6 GT2 Synchronous Wheels, 20 & 60 Teeth, 5 mm Bore, Aluminium Synchronous Wheel with 2 Belts, Length 200 mm, Width 6 mm (5 mm)] (https://www.amazon.com.be/dp/B0G1RW5HNK?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1) as you can't buy a kit that has two different bores (motor is 5mm, wormwheel is 6mm) and the big gear for the wormwheel doesn't fit very nicely (after widening the bore) due to metal obstruction on the EQ5.  Therefore, I printed new gears with the correct bore and solved the problem.

<img src="images/20261226_154345_small.jpg" width="300">

### Additional:  3D printed plate for the guiding telescope
I used already the findscope saddle for the focus motor and at the same time, I don't like the saddle as a connector for guidescopes as it's not stable, to high for weight and just not nice.  Therefore, I printed a small plate so I could fix my guiding telescope nicely on the rings of the ED100.

<img src="images/20261226_154354_small.jpg" width="300">

### Additional:  3D printed azimuth screw due to housing of RA
Due to the size of the RA housing (with motherboard), I couldn't turn anymore the south azimuth screw, so I replaced this one with a M8 bold with a special printed head.  It's nice and fits now the mount.

<img src="images/draaiknop.jpg" width="300">

## Final result

<img src="images/eindresultaat.jpg" width="300">

This project doesn't require a lot of material, a little bit of soldering and some 3D printed parts.
More photo's of the project can be found in the images folder.
The 3D models can be found in the 3D-template folder.
