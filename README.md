<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="Radar. A sensor on a servo sweeps from side to side and the letters of the name light up as it passes them.">
</picture></p>

I'm not working on this anymore. The code is here as I left it.

# Radar

An ultrasonic sensor on a servo that sweeps from 15 to 165 degrees and back, and sends `angle,distance.` over serial. [Radar_Menu](https://github.com/desmonub/Radar_Menu) is the Processing sketch that draws it as a radar screen.

## Wiring

| Arduino Uno pin | Goes to |
|---|---|
| D10 | ultrasonic Trig |
| D11 | ultrasonic Echo |
| D12 | servo signal |

Sensor and servo also take 5V and ground. The same thing as a picture:

<img src="radar%20pin%20dig.png" width="380" alt="Pin table for the Arduino Uno, the ultrasonic sensor and the servo motor">

## Setup

1. Upload [Radar.ino](Radar.ino). It needs the Servo library.
2. Run [Radar_Menu](https://github.com/desmonub/Radar_Menu) on the computer the Arduino is plugged into. Close the Arduino serial monitor first, or the port will be busy.

The baud rate is 9600. The distance is in centimetres, one reading per degree.

The same servo and sensor idea steers my [obstacle avoiding car](https://github.com/desmonub/Obstacle-Avoiding-Car).

## Licence

GPL-3.0, see [LICENSE](LICENSE).
