# Radar

An ultrasonic sensor on a servo that sweeps from 15 to 165 degrees and sends `angle,distance.` over serial. [Radar_Menu](https://github.com/desmonub/Radar_Menu) is the Processing sketch that draws it as a radar screen.

## Wiring

![Pin table](radar%20pin%20dig.png)

| Arduino Uno pin | Goes to |
|---|---|
| D10 | ultrasonic Trig |
| D11 | ultrasonic Echo |
| D12 | servo signal |

Sensor and servo also take 5V and ground.

## Setup

1. Upload [Radar.ino](Radar.ino). It needs the Servo library.
2. Run [Radar_Menu](https://github.com/desmonub/Radar_Menu) on the computer the Arduino is plugged into. Close the Arduino serial monitor first, or the port will be busy.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
