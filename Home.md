Welcome to the CameraTrack wiki! This wiki provides information related to the CameraTrack project. This project aims to develop a system to provide automated time lapse DSLR photography with the camera body on a moving platform.

This project does not aim to do anything exciting new, put simply it's an interesting learning experience with a beneficial end goal and the collaborators first experience with a GitHub collaborative project.

A bespoke hardware platform was found for use with this software project. It was part of a defunct 3D printer that we have modified for the purpose. It has one primary stepper motor which drives a belt driven platform which is mounted on rails. As the stepper motor rotates the belts pull the platform from one end to the other. A second motor and rotation platform will be added to this platform to allow for rotation of the camera body about the vertical axis as the camera moves back and forth along the rails. 

The camera will be automatically triggered to take an image by the CameraTrack system following the completion of each movement phase. The user will be able to program specific sequences for the time lapse shoot, allowing for variation in factors such as the time and distance between motion events.

One particular aim is to allow the user to configure the system with a time lapse profile which will determine the number and timing of movement and camera trigger events without modifying the application source code or leaving another device attached to the system. This may be achieved through the use of a command interpreter which operates on commands stored in EEPROM which can be loaded by the user via serial.

This GitHub project specifically provides the source code which when built and loaded onto an [http://www.arduino.cc/en/Main/ArduinoBoardDuemilanove](Arduino Duemilanove) equipped with an [AdaFruit Motor Shield V2.3](https://www.adafruit.com/products/1438) and the appropriate wiring to the track hardware will drive the CameraTrack system to the [user requirements](https://github.com/tombarks/CameraTrack/wiki/Camera-Track-Requirements-Specification).
