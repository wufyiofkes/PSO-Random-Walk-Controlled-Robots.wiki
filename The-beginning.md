# The Purpose

Hey everyone, I'm Faisal, a highschool student who's building a swarm robotics project for my school's science fair. The general idea came largely from staring at ants too long- I live in a humid country where ants are sickeningly common. I was fascinated by how quick and peculiarly efficient were at finding the crumbs of bread you dropped unknowingly, just 5 minutes ago. This fascination came long before the news of the science fair hit my ears- the science fair was just a catalyst. I plan on making this my masterpiece for universities.

From the impression of my writing above, you've probably realised that this is my very first big project, and to top it off, my first GitHub repository. So, be prepared to read an imperfect and scattered plan and execution of this project.

# The Plan

## Hardware:
I want to start off with 3 interconnected robots, with N20 gear motors and encoders, and DRV8833 motor driver running it, mounted on a 3D-printed chassis, and an ESP-32 serving as the microcontroller. I initially wanted to use an Arduino Uno + NRF24L01 radio module for the robot-to-robot communication, but switched to ESP-32 and its built-in ESP-NOW features, due to its lower total cost and ease of use (under the guidance of my prudent mentor and assistant, DeepSeek). I'm going with 1S 2600mAh 18650 battery for powering each robot, and a step-up buck boost converter for the stable 5V for the MCU, motor driver, sensors (yes, 5V on a 12V motor, let's see if ChatGPT advice serves me well). 