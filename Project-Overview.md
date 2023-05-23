# Overview
This is the training final project. The task is to develop a set of software tools to learn how to work with the hardware.
The device will:
- collect the current values of the environmental parameters;
- store the archive of readings for a specified period of time;
- display the current parameter values on the OLED display;
- respond to requests from other devices via socket and text set of commands 

## Goal
Develop a device to monitor temperature, humidity and air pressure. 
The device will:
* Read sensor readings;
* Archiving of parameters with a given discreteness;
* Output the information about the current parameters on the display;
* Receive commands and transmit responses to commands from external devices via TCP/IP
# Target Build System
I plan to use Buildtoot in the project.
# Hardware Platform
The Raspberry Pi 4 is used for the task. The BME680 combination environmental monitoring device is used to collect environmental parameters. To display the information a mini OLED display is used. Additionally, LEDs are used for debugging and displaying operating modes
## Diagram
![image](https://user-images.githubusercontent.com/22131565/236463405-412c5beb-9589-48f5-a782-d077e4ca025b.png)

# Open Source Projects Used
1. [buildroot](https://buildroot.org/)
2. [i2c-dev](https://www.kernel.org/doc/Documentation/i2c/dev-interface)
# Previously Discussed Content
I will use the upgraded aesdchar driver and sicketserver
# New Content
I2C driver
Targeting a Raspberry Pi
# Shared Material
# Source Code Organization
Repository for buildroot - [buildrot repository](https://github.com/cu-ecen-aeld/final-project-ifuterman)
Repository for software implementation [repository](https://github.com/ifuterman/raspi-air)
[Schedule Page](https://github.com/users/ifuterman/projects/2/views/1?groupedBy%5BcolumnId%5D=42259491)

# Sprint description
## Sprint 1
1. Created repository with buildroot submodule
2. Created base configuration for raspberry pi 4 board
3. bildroot configured
4. Created scripts for buildroot and init.d
5. Raspberry 4 started without external devices with enabled i2c bus
6. Created repository for software implementation [repository](https://github.com/ifuterman/raspi-air)
## Sprint 2
1. Wiring all devices
2. Create driver for 0.91`` OLED display
3. Create driver for air quality detectors
4. Create daemon for sending current data to display
## Sprint 3
1. Update aesd driver:
1.1 Commands for writing and reading measurement archive
1.2 Commands for reading current measuerments
1.3 Testing with desktop PC