# Camera Track Software Requirements Specification
## Introduction

###1.1 Purpose
This document outlines the specifications and requirements of the Camera Track system being developed. The system will aid in the production of high quality visuals in the form of time-lapse photography sequences, and, if possible, panning video.

The track will help maintain a steady motion vector throughout, eliminating camera shake caused by wind, mechanical noise, and any human interaction. Ultimately resulting in a more consistent and polished production.

The track will also enable more dynamic camera movement to occur throughout the timelapse, setting the footage apart from stationary shots, or those with a virtual movement created by panning within an image in a post-production environment.

###1.2 Scope
The Camera Track shall be able to be left for a long period of time to capture the many images required for time lapse footage to be created. Primarily it will use a DSLR to capture images, A myriad lenses can be used on the camera so it needs to be able to carry a fairly heavy load, however the camera mount will be interchangeable with other photography and videography equipment.

The Track will enable the camera to Truck, Dolly (within a limited space) and Pan. Tilt is beyond the scope of the project at this time. A remote trigger will also fire the camera shutter at the correct interval in order to maintain the correct speed of the video. This speed interval should also be programmable, to enable smooth manipulation of time throughout the shot.

The Track will have several programs built into the onboard memory that will be selectable with a simple indicator of what program is running. These programs will be able to be created and loaded onto the micro-controller.
To this end, there is also a requirement for a software to program the motion of the track visually. Multiple graphs will illustrate the translation and rotation of the Camera. This tool will then generate data that can then be stored on the controllers memory.

###Technical Specifications
The Track will be controlled by an [Arduino Duemilanove](https://github.com/tombarks/CameraTrack/wiki/Arduino%20Duemilanove)Arduino duemilanove with a Adafruit motorshield. Powered by a 12V battery.

