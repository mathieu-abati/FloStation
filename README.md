# FloStation - An arcade stick dedicated to emulation

![Preview](preview.jpg)

This arcade stick is primarily designed to integrate a RaspberryPi. The back
panel is made to provide HDMI to plug TV, USB for an additional controller,
power supply connector and bottom backlight switch.

Visit the [project official page](https://mathieu-abati.com/en/projects/flostation).

## CAD files

The project has been designed on FreeCAD. Source files are in the `cad` folder.

Structure parts:
- **side.FCStd**: left and right sides,
- **side.pdf**: sides cutting map,
- **top.FCStd**: control panel with joystick and buttons holes,
- **top.pdf**: control panel drilling map,
- **front.FCStd**: front panel with buttons holes,
- **front.pdf**: front panel drilling map,
- **back.FCStd**: back part with back connectors place,
- **bottom.FCStd**: bottom part.

Accessories:
- **back_panel.FCStd**: connectors panel,
- **back_panel.stl**: connectors panel for 3D printing,

Place holders:
- **SANWA_osbn_24.fcstd**: Sanwa 24mm buttons,
- **ZIPPY_joystick.fcstd**: Zippy joystick with short shaft.

There is also a full assembly files:
- **assembly.FCStd**.

## Artwork files

There is a Gimp template file `artwork/template.xcf`, to help you create your
own artwork. The FloStation artwork file is provided in
`artwork/flostation.xcf` file.

## Bootsplash

The boostphash video Blender project is in `bootsplash` directory.

The `bootsplash/assets/ps2-startup-screen-sound-effect-hd.mp3` is not provided,
so you have to get it by your own or replace it with another sound.
