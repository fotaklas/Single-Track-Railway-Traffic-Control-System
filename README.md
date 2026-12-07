# Single-track railway traffic control

An Arduino system that controls traffic on a railway line where trains run in both directions on one track. Four ultrasonic sensors watch the two sides of the line, and two sets of traffic lights show which side may move.

[Open the circuit in Tinkercad](https://www.tinkercad.com/things/bwjfd9sKEyU-e3ypna-periballonta-kai-efarmoges/editel)

## How it decides

Each side has two sensors. If both see something, the system treats it as a train. If only one does, it treats it as a small object on the track.

| Situation | Ascent light | Descent light |
| --- | --- | --- |
| Train on the ascent side | Green | Red |
| Train on the descent side | Red | Green |
| Trains on both sides | Red | Red |
| Small object on the track | Yellow | Yellow |
| Nothing detected | Blinking green | Blinking green |

## Parts

- 1 Arduino Uno or compatible board
- 4 HC-SR04 ultrasonic sensors
- 6 LEDs: 2 green, 2 yellow, 2 red
- 6 resistors, 220 Ω
- Breadboard and wires

## Wiring

| Part | Pins |
| --- | --- |
| Ascent sensor 1 | TRIG 2, ECHO 3 |
| Ascent sensor 2 | TRIG 4, ECHO 5 |
| Descent sensor 1 | TRIG 6, ECHO 7 |
| Descent sensor 2 | TRIG 8, ECHO 9 |
| Ascent light | Green 10, yellow 11, red 12 |
| Descent light | Green 13, yellow A0, red A1 |

## Run it

1. Wire the parts as in the table, or open the Tinkercad link.
2. Upload `super_waasa1.ino` to the board.
3. Open the serial monitor at 9600 baud to see the distances.

You can change the detection distance (`DETECTION_DISTANCE_CM`) and the blink speed (`BLINK_INTERVAL`) at the top of the file.

## Limits

This is a model for learning, not a real railway safety system. It knows which side a train is on, but the lights do not yet use the direction it is moving in.
