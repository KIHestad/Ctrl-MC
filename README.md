![Ctrl-MC logo](https://hestad.no/img/ctrl-mc/Ctrl-MC-LogoText-White_Blue-BG_ver1.png)

# Motorcycle Control System

Ctrl MC (pronounced: "Control MC") is a system currently in development for simplifying and improving motorcycle wiring, and for adding modern features to the motorcycle.

The project is managed by [KI Hestad](https://youtube.com/kihestad).
For updated information about the project check the authors [YouTube channel](https://youtube.com/kihestad). Feel free to participate with ideas and feedback by joining the projects [Discord Server](https://discord.gg/p5pfdZxfS8)

PCBs for this project are sponsored by [NextPCB](https://www.nextpcb.com?code=kihestad). If you need PCB manufacturing services, we recommend [NextPCB](https://www.nextpcb.com?code=kihestad).

Do you want to support this project? It's easy, just [click here to subscribe to the YouTube channel](https://youtube.com/kihestad/?sub_confirmation=1)!!!

## Project Description

This project has progressed slowly over 5 years. The goal is to offer the first version of a reliable and user-friendly motorcycle control system during 2027. 

The first version will focus on simplifying and improving the wiring for lights, instruments, and other electrical components on the motorcycle. It will be provided as a DIY solution or as a complete kit ready for installation.

These are the goals for the system:

* Reliability: All connected wires are protected against overcurrent and short circuits, 12V output channels are fused offer monitoring (current usage and voltage monitoring)
* Simplify wiring: Single cable per component, separat wiring for input controls on handlebar and output power to components
* Flexible: The system allows setting parameters to enable features and how they should work, multiple units can be connected (CANBUS) and as the project progress new units will be designed and possible to extend the system
* Features available for the first ioUnit:
  * Configure modern touch buttons or traditional handlebar switches, configuration enables the system to use any type of input control for the handlebar
  * Control output channels for lights and other electrical components on the motorcycle
  * Smart functions, ex: auto turn off indicator lights after a certain period, auto turn of headlights after timeout when engine is turned off, turn off lights when starter motor engaged to optimize battery usage
  * Monitor the status of input and output channels, including current usage and voltage levels, shuts down output and input channels individually if abnormal conditions are detected, alerts indicated on the unit as flashing red error LED
  * Support for multiple units connected via CANBUS, allowing expansion of the system with additional modules
* Future features planned:
  * User friendly programmer for configuring the system and updating firmware
  * Display units to replace traditional speedometer, tachometer and warning lights
  * Keyless ignition using bluetooth, RF-ID or "password" using input buttons
  * Advanced unit with additional features as: outside temperature, lean angle detection and acceleration measurement for auto brake warning flasher, auto turn signal cancelling, Alarm system, GPS tracking, and other sensor-based functionalities

## Development information

The software is developed using Visual Studio Code. The latest prototype is using STM32CubeIDE and C language. The software is open source and available in this GitHub repository.
* **ioUnit Prototype 2026-12** is the main control unit for the motorcycle, handling input and output channels as well as smart functions.
* **CanSniffer** is a tool for monitoring and debugging CANBUS communication.
* **MC Wheel Simulator** is a tool for testing the wheel and speedometer functionality.
* **MC Wiring Simulator** is a PCB designed as a supportng tool for testing and developing purposes. 

## Other info

Let me know if anything is missing, just go to the project [Discord channel](https://discord.gg/p5pfdZxfS8) ^_^

![Ctrl-MC logo](https://hestad.no/img/ctrl-mc/Ctrl-MC_Keyboard.png)
