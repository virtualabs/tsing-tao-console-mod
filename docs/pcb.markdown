---
layout: default
title: PCB Assembly
nav_order: 2
---

PCB Assembly
============

{:refdef: style="text-align: center;"}
![3D render of the mod's PCB](/tsing-tao-console-mod/assets/img/intro/pcb-v4.transp.png)
{: refdef}

Gerber export
-------------

This mod's PCB can be produced by many Chinese low-cost PCB manufacturers like [JLCPCB](https://jlcpcb.com) or
[PCBWay](https://pcbway.com) using [this Gerber file (ZIP)](https://raw.githubusercontent.com/virtualabs/tsing-tao-console-mod/refs/heads/main/gerber/tsing-tao-mod-v4.gerber.zip).

Bill of Materials
-----------------

| Designator           |  Value              |  Footprint       | Description                    |  Quantity |
|----------------------|---------------------|------------------|--------------------------------|-----------|
| R12                  | 1 M                 | 0805             | Resistor 250mW                 | 1         |
| R4                   | 47.5 k              | 0603             | Resistor 250mW                 | 1         |
| R3                   | 22.1k               | 0603             | Resistor 250mW                 | 1         |
| R18, R11, R6, R7, R8 | 10 k                | 0603             | Resistor 250mW                 | 5         |
| R5                   | 1 k                 | 0603             | Resistor 250mW                 | 1         |
| R13, R14, R15, R16   | 4.7 k               | 0603             | Resistor 250mW                 | 4         |
| C9                   | 10 uF               | 0603             | Capacitor                      | 1         |
| C2, C3, C6           | 10 uF               | 0805             | Capacitor                      | 3         |
| C5, C8               | 1 uF                | 0805             | Capacitor                      | 2         |
| C1, C7, C10          | 100 nF              | 0603             | Capacitor                      | 3         |
| C11, C12             | 220 pF              | 0603             | Capacitor                      | 2         |
| C4                   | 100nF               | 0805             | Capacitor                      | 1         |
| FB1, FB2             | -                   | 0805             | Ferrite bead                   | 2         |
| Q1, Q2               | SS8050              | SOT-23-3         | NPN transistor (BEC)           | 2         |
| J1                   | FH12-24S-0.5SH-1MP  | -                | FPC connector, 24p, pitch 0.5mm| 1         |
| J2                   | -                   | -                | Audio jack (original handheld) | 1         |
| J7                   | GCT_USB4085         | -                | USB-C Receptacle USB 2.0       | 1         |
| J8                   | -                   | -                | Batt. connector (original)     | 1         |
| J9                   | DM3AT-SF-PEJM5      | -                | micro-SD Card holder           | 1         |
| SW1                  | PCM12               | SW_SPDT_PCM12    | angled slide switch            | 1         |
| SW2                  | PTS645              | SW_SPST_PTS645   | Push button (original)         | 1         |
| U1                   | AMS1117-3.3         | SOT-223-3        | LDO 3.3V 1A                    | 1         |
| U2                   | CP2102N             | QFN-28-1EP_5x5mm | USB-to-UART bridge             | 1         |
| U3                   | ESP32-S3-WROOM-1    | -                | ESP32 S3, Espressif            | 1         |
| U5                   | MAX98357A           | TQFN-16-1EP_3x3mm| I2S Audio DAC + Amp.           | 1         |
| U6                   | BQ24073RGT          | VQFN-16-1EP_3x3mm| Charge controller, pitch 0.5mm | 1         |
| U7                   | MCP23017_ML         | QFN-28-1EP_6x6mm | I2C GPIO expander, 16 IO       | 1         |

Soldering
---------

The PCB has numbers on it indicating the order in which components need to be soldered: first the ESP32 and 
CP2012 components, then the LDO, charge controller and screen connector, followed by the MCP23017 and the
I2S audio DAC. The last step is on the other side of the board (number 4) and consists in soldering the
micro-SD card holder and the battery connector taken from the original console.

{:refdef: style="text-align: center;"}
![Soldering areas 1 & 2](/tsing-tao-console-mod/assets/img/pcb/soldering-order-1_2.jpg)
{: refdef}

{:refdef: style="text-align: center;"}
![Soldering area 3](/tsing-tao-console-mod/assets/img/pcb/soldering-order-3.jpg)
{: refdef}

{:refdef: style="text-align: center;"}
![Soldering area 4](/tsing-tao-console-mod/assets/img/pcb/soldering-order-4.jpg)
{: refdef}

The audio socket, push button, speaker and battery connector must be soldered last.


