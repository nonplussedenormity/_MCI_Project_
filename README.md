# _MCI_Project_
My notes and additions for our Microcontroller Interfacing course project.

## The Lesson: Use the 80/20 Rule on Course Projects

For a university semester course project, apply the 80/20 rule: get 80 percent of the project done with 20 percent of the effort.

I spent a lot of effort on this project, trying different sensors, controllers, and approaches. On showcase day, the bare minimum working model was achieved with about 10 minutes of work.

That does not mean the earlier tests taught me nothing. It does mean I should have built the simplest complete version much earlier, demonstrated that it worked from sensor to motor, and only then spent time improving individual parts.

If I did a similar course project again, I would:

1. Write down the minimum behavior the project needs to demonstrate.
2. Build and test that complete behavior as early as possible.
3. Keep that working version saved, so there is always something to return to.
4. Add improvements one at a time, starting with the ones that make the biggest difference.

## Project Overview

This was a collaborative project for my Microcontroller Interfacing course: a two-wheeled robot intended to navigate a maze using sensors. The motor code switches between configurations for Arduino and TI Tiva C, using an L298N motor driver to control two DC motors.

The original code and reports are in a private repository. They include:

- Tests of an HC-SR04 ultrasonic sensor and an infrared sensor.
- Motor tests that swept PWM values to see at which speeds the motors actually turned.
- Encoder experiments to calculate motor speed, and timing measurements for reading the sensors.
- An early PID experiment to keep the robot at a target distance from a wall.
- Simple navigation sketches that decide whether to move forward or turn based on the measured distance.

## What I Worked On

My part of the recorded work included these sensor, motor, encoder, and control test sketches, along with the milestone documentation. Testing each component separately helped me understand its limits. For example, an early test with DC motors without encoders showed that those motors stopped at PWM values below 50.

## What Was Difficult

Combining the separate tests into one robot that behaved consistently was the harder part. The saved sketches use different pin assignments for different boards, and several versions of the same idea were kept in separate folders, which made the project harder to follow.

## What I Would Do Differently

I would start with one integrated sketch and one fixed wiring layout, commit each working version with a clear message, and add features only after the basic robot could complete a run. A later version could add more consistent wall following and compare simple navigation with PID-based control.
