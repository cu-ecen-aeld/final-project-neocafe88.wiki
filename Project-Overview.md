# Overview

The goal of the project is to implement a basic flow of the IoT devices for sensing: sensing the environment and reporting the sensor data to the cloud server (one-way flow), utilizing what we've learned from the course. An embedded system in Linux will be built using Buildroot with the software components of a temperature sensor driver and a MQTT client which sends the temperature data to AWS IoT Core at a regular interval. The hardware target is Beaglebone Black with a small temperature sensor circuit connected.

The following components are included in the embedded system:
- **AWS IoT Device SDK for CPP v.2**: required to build MQTT client
- **A device driver for temperature sensor**: reads temperature from the pseudo sensor (a test mock to be used before the circuit is ready)
- **A MQTT Client**: reads temperature from the device driver and publish them to AWS IoT Core. In actual deployment on the board, the device driver is provided)

<img src="https://github.com/cu-ecen-aeld/final-project-neocafe88/blob/main/project_diagram_1.png" alt="components" width="400"/>

# Target Build System

The project will use Buildroot.

# Hardware Platform

The target system is BeagleBone Black purchased personally.

# Open Source Projects Used

- AWS IoT Device SDK for CPP V.2 (https://github.com/aws/aws-iot-device-sdk-cpp-v2.git): The SDK is required to build a MQTT client to publish to AWS IoT Core

# Previously Discussed Content

The project will reference the previous Buildroot for QEMU setup with the aesdchar device driver and the aesdsocket server. The 'aesdchar' component will be referenced to build the temperature sensor driver. Also, the aesdsocket server will be referenced to build the MQTT client.

# New Content

The reading in the temperature from a temperature sensor will be a new content not covered in the class.

# Shared Material

Reading from a temperature sensor was covered in the course on sensors but using a different MCU with FPGA. Whether any part of the contents can be used for this project is yet to be seen. 

# Source Code Organization

- Buildroot repository is hosted at [Final Project Repo](https://github.com/cu-ecen-aeld/final-project-neocafe88.git)
- The MQTT client is hosted at [Temp Sensor Repo](https://github.com/neocafe88/temp-sensor.git)
- The temperature sensor driver (a Test Mock) is hosted at [Temp Driver Repo](https://github.com/neocafe88/temp-driver.git)

# Schedule Page

Go to [Project Schedule page](https://github.com/users/neocafe88/projects/7/views/1?groupedBy%5BcolumnId%5D=54457021)

# References

- [How to add Project Schedule](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Creating-and-organising-your-final-project-on-GitHub)
- [Setting up Buildroot for Hardware Builds](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Setting-up-Buildroot-for-Hardware-Builds)
- [Hardward Support](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki)
- [Connecting a device to AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/sdk-tutorials.html)
- [Getting started with AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/iot-gs.html)
- [Buildroot for Beaglebone Black](https://bootlin.com/doc/training/buildroot/buildroot-labs.pdf)

