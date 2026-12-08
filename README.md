# Autonomous Line-Following Vehicle with Robotic Arm

An Arduino-based mobile robot prototype combining line-following navigation, ultrasonic obstacle detection and a servo-operated robotic arm.

## Problem statement

In settings such as material handling and small-scale logistics, moving an item along a defined route and then manipulating it can require separate navigation and handling operations. This project explores a compact, self-contained prototype that can follow a marked path, detect an object ahead, stop, and use a robotic arm to perform an object-handling sequence.

This problem statement is formulated from the project goals and applications described in the supplied capstone presentation; the presentation does not contain a separately titled problem-statement slide.

## Project objectives

- Build a vehicle that follows a marked line using IR sensors.
- Detect an object ahead using an ultrasonic sensor.
- Stop the vehicle when an object is detected.
- Use a four-servo robotic arm for object handling.
- Operate as a self-contained system without wireless communication, as described in the presentation.

## Hardware

- Arduino Uno
- Two IR line sensors
- Ultrasonic sensor
- Four servo motors
- PCA9685 PWM servo driver
- L293D-based motor-driver hardware (confirmed by the project owner)
- DC geared motors, wheels and chassis
- Robotic arm frame
- Battery pack and switch

## Working principle

1. **Line sensing:** Two IR sensors read the line/surface state. The Arduino reads these inputs and selects the vehicle movement.
2. **Navigation:** The supplied sketch commands both drive motors forward, stops them, or drives them in opposite directions to steer, depending on the two sensor readings.
3. **Obstacle detection:** The ultrasonic sensor sends a trigger pulse and measures the echo duration. The sketch converts the duration to an approximate distance in centimetres.
4. **Obstacle response:** In the supplied sketch, if the measured distance is 9 cm or less, the vehicle releases/stops the motors, briefly reverses, stops again, and calls the robotic-arm routine.
5. **Arm movement:** The PCA9685 controller drives four servo channels through a programmed sequence of PWM values.
6. **Resume movement:** After the arm routine, the sketch commands the drive motors forward briefly; otherwise, the line-following routine continues.

The exact object-gripping and placement sequence should be confirmed against the working demonstration video and physical test. The sketch's arm routine uses preset servo positions; it does not show object recognition or wireless control.

## System block diagram

The diagram below is the block diagram included in the supplied presentation. It shows the Arduino Uno, L293D motor-driver block, four drive-motor blocks, PWM servo driver, four arm servos, ultrasonic sensor and two IR sensors.

![System block diagram](Circuit-Diagrams/block-diagram.png)

## Project photographs

The repository includes the actual project photograph extracted from the supplied PowerPoint and a second photograph uploaded separately by the project owner.

## Repository contents

- `Arduino-Code/original-code-as-received.ino` — source preserved as supplied.
- `Arduino-Code/main-candidate.ino` — candidate cleanup with two source-level fixes; not compiled or hardware-tested.
- `Images/` — project photographs, including the photo from the PowerPoint.
- `Circuit-Diagrams/block-diagram.png` — block diagram from the PowerPoint. This is a system block diagram, not a pin-to-pin wiring schematic.
- `Presentation/project-overview-public.pdf` — public-safe project overview.
- `Demonstration/` — location for the working demonstration video or a video link.
- `Documentation/components-list.md` — hardware list.

## Software and libraries

The supplied sketch includes:
- AFMotor
- Wire
- Adafruit PWM Servo Driver

Install the matching Arduino libraries and select the correct Arduino board before compiling.

## Code and hardware verification notes

1. The original sketch declares the PCA9685 object as `pathname` but calls it as `srituhobby`. The candidate file changes the declaration to `srituhobby`.
2. The original sketch calls `Serial.println()` without `Serial.begin()`. The candidate file adds `Serial.begin(9600)`.
3. `AFMotor` is commonly used with Adafruit Motor Shield V1-compatible hardware. The owner has identified the motor driver as L293D, but the exact board/shield compatibility and wiring must be checked before claiming the sketch is verified for that hardware.
4. The sketch declares two `AF_DCMotor` objects (motor channels 2 and 3), while the presentation's block diagram shows four motor blocks. Confirm whether the four physical motors are paired into two drive sides or whether the code/hardware arrangement differs.
5. The ultrasonic `pulseIn()` call has no timeout in the original sketch. A timeout and safe handling of invalid readings should be considered before unattended operation.
6. Servo PWM values are calibration values. Check mechanical travel and avoid forcing the arm against its stops.

## Validation status

The supplied presentation reports testing line navigation, object detection and arm pick/place, with minor alignment issues during turns improved through calibration. A demonstration video is to be added to this repository. The candidate code has not been compiled or tested on the physical robot.

## Applications mentioned in the presentation

Potential applications include warehouse logistics, agriculture, material handling and robotics education. These are proposed application areas, not claims of commercial deployment.

## Credits

Engineering capstone project. Individual team-member names are intentionally omitted from this public repository at the owner's request.
