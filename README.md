# arduino-obstacle-avoiding-rover
A simple autonomous rover project built using an Arduino Uno, an HC-SR04 ultrasonic distance sensor, and DC motors controlled via an L298N motor driver.

## Components Used
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- L298N Dual H-Bridge Motor Driver
- 2x DC Gear Motors
- 9V Battery Pack & Jumper Wires

## How It Works
The ultrasonic sensor continuously measures the distance to obstacles in front of the rover. When an object is detected closer than 20 cm, the rover stops, reverses briefly, and turns to find a clear path.
