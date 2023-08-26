# Overview

This page provides the summary of my project.

# Video Outline

This video explains the hardware setup and the software components briefly:

![IMG_7975](https://github.com/cu-ecen-aeld/final-project-neocafe88/assets/240433/fe3ace2b-9d23-473c-bef6-098c52ca1404)

The board and the sensor circuit is shown below:

<img width="847" alt="image" src="https://github.com/cu-ecen-aeld/final-project-neocafe88/assets/240433/9176fd18-a164-4c27-9e50-598c31e51e33">

# Challenges

The most difficult challenge when implementing this project were:

- ** Installation of AWS IoT Device SDK in Buildroot **: It was a C++ CMake package which I hadn't dealt before. I had to learn about CMake itself and had to resolve many issues with Buildroot. Basically, I had to change C library, add C++ support and had to do a clean build.
- ** Building Buildroot for Beaglebone **: I've faced many issues. For example, the toolchain downloaded from the ARM developer site had a directory structure which doesn't match with the expectation from Buildroot. The linux patch provided by the board caused an error so went without it. 
- ** Enabling Analog Input ports in Beaglebone Black **: The device tree provisioned in the kernel source didn't have the analog inputs enabled. I had to manually edit the `dts` file.

# Lessons Learned

The most important topics I learned from this project were:

- First time, I've built an embedded system end-to-end. 
- The topics I've got to have deeper knowledge were: CMake, MQTT Protocol, AWS IoT, Device Tree, and Buildroot.

Thank you. 