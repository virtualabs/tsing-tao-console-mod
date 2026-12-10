---
layout: default
title: Installation
nav_order: 4
---

Installation
============

This section details the installation of the *TsingTao* PCB inside the console.

Make sure you have soldered all the components salvaged from the original handheld
on the PCB before installing it: battery connector, push button, audio socket and power switch.

Connecting the original screen
------------------------------

First, place the two adhesive foam strips on the *TsingTao* PCB as shown below:

{:refdef: style="text-align: center;"}
![Adhesive foam strips](/tsing-tao-console-mod/assets/img/assembly/foam-strips.jpg)
{: refdef}


Then, connect the screen's cable into the 24-contact FPC connector and make sure the
ribbon is correctly positionned. Adjust the strips' position if they touch the screen's
ribbon.

{:refdef: style="text-align: center;"}
![Screen placement](/tsing-tao-console-mod/assets/img/assembly/screen-placement.jpg)
{: refdef}


Prep the shell
--------------

In order for the ESP32 to fit in the shell, you must cut out the LED guide near the screen's
border to make enough room for the ESP32' shield, as shown below:

{:refdef: style="text-align: center;"}
![Making room for the ESP32](/tsing-tao-console-mod/assets/img/assembly/shell-cut-out-esp32.jpg)
{: refdef}

With an exacter knife or a Dremel, grind the USB connector hole to make enough room for the
mod's USB-C connector, as shown below. No need to get a perfect fit, this can be adjusted later.

{:refdef: style="text-align: center;"}
![Making room for the USB-C connector](/tsing-tao-console-mod/assets/img/assembly/usbc-cut-out.jpg)
{: refdef}

Similarly, cut the shell' side to make an opening for the SD card holder, as shown below:

{:refdef: style="text-align: center;"}
![Making room for the micro-SD card holder](/tsing-tao-console-mod/assets/img/assembly/sdcard-cutout.jpg)
{: refdef}


Install the mod's PCB
---------------------

Once the shell prepped, place the PCB into it. Be careful not to scratch the screen or letting
dust between the screen and the glass. Once in position, screw it in place with a single screw
the same way the original PCB was fixed to the shell:
{:refdef: style="text-align: center;"}
![Our mod installed in the shell](/tsing-tao-console-mod/assets/img/assembly/install-pcb.jpg)
{: refdef}


Close the shell
---------------

Place the power switch cap and adjust the bottom shell to make the screw holes aligned, then
place 6 screws and screw them to seal the shell. Place the battery and clip the lid, and it's
ready!
