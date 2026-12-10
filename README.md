# Tsing Tao v2 - a cheap ESP32 mod for a cheap handheld

Tsing Tao is a replacement board that can turn a cheap Chinese handheld gaming console
(sold as Game Boy like console with 400+ NES games) into a full-featured retro emulator
able to run GameBoy, Game Gear, NES, and Master System ROMs.

## Cheap Chinese handhelds are good money

For less than $10 you get an injection-molded shell, a TFT screen, a 1020 mAh battery,
a small speaker and a few electronic components that can be salvaged, which does worth
the money! 

Tsing Tao v2 re-uses all this hardware and turn it into a more powerful retro-gaming
console by swapping the main board with a new ESP32-based board that perfectly fits
inside the shell. Now you get a USB-C connector for charging and programming, a lot
more storage in a form of a micro-SD card and many old consoles supported by the
emulation engine!

## What does it look like once modded?

From outside, it's almost impossible to tell the difference but at least you'll
be able to play some Game Boy or Game Gear games wherever you go with this handheld.

<video style="width: 600px; margin-left: auto; margin-right: auto;" controls>
<source src="https://virtualabs.fr/images/2026-02-01/tsingtao-mod-demo-720p.mp4" type="video/mp4"/>
</video>

## Resources

The [schematic](./schematic-pcb-v4.pdf) is available as well as the [Gerber files](gerber/tsing-tao-mod-v4.gerber.zip)
if one wants to build their own, and a dedicated [tutorial](https://virtualabs.github.io/tsing-tao-mod) details
the whole process to reproduce this hack.

## License

CC-BY-NC-SA
