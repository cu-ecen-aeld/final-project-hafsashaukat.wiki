# Overview

This page provides an overview of my individual contribution to the AESD Final Project: Networked Embedded Environmental Monitoring System.

As this was an individual project, I was responsible for the hardware setup, Buildroot Linux configuration, custom kernel driver development, userspace application development, TCP networking, system integration, and verification.

# Video Outline

[Video Demo](https://drive.google.com/file/d/1yMG7BqrJVQroBo4tZxNmZq6m5PTQEVkw/view?usp=sharing)

The video demonstrates:

- Overview of the project objectives and system architecture
- Raspberry Pi 4 and BME280 environmental sensor hardware setup
- Custom Buildroot Linux image running on the Raspberry Pi
- Headless access to the Raspberry Pi using Wi-Fi and SSH
- Custom BME280 Linux I2C kernel driver implementation
- Retrieval of temperature, humidity, and pressure measurements through the `/dev/bme280` character device
- Execution of the userspace environmental monitoring application
- Periodic sensor sampling and timestamped CSV data logging
- Execution of the TCP server on the Raspberry Pi
- Remote retrieval of live environmental measurements using the TCP client on Ubuntu
- Simultaneous local monitoring and remote TCP communication
- Basic error handling and recovery from invalid TCP requests
- Overview of system verification results and known limitations

## Challenges

My most difficult challenges when implementing this project were:

- Configuring Buildroot to support the Raspberry Pi 4 hardware, I2C communication, wireless networking, and SSH.
- Establishing headless access to the Raspberry Pi without a monitor or Ethernet connection.
- Implementing a custom Linux I2C kernel driver for the BME280 sensor.
- Understanding the BME280 register map, calibration coefficients, and compensation algorithms required to convert raw sensor measurements into meaningful environmental readings.
- Cross-compiling the kernel driver and userspace applications for the ARM64 target platform.
- Coordinating sensor access between the monitoring application and TCP server while preventing conflicts through kernel synchronization.
- Integrating and testing the hardware, kernel driver, userspace applications, and networking components as a complete system.

## Lessons Learned

The most important topics I learned from this project were:

- How to configure, build, and deploy a custom embedded Linux operating system using Buildroot.
- How to configure wireless networking and SSH for headless embedded Linux development.
- How to develop and deploy a custom Linux I2C kernel driver.
- How to interpret sensor datasheets and implement sensor initialization and measurement compensation algorithms.
- How to expose hardware measurements to userspace through a Linux character device interface.
- How to use kernel mutexes to protect shared hardware resources.
- How to cross-compile and deploy applications to an embedded ARM64 platform.
- How to implement TCP socket communication between an embedded system and a remote computer.
- How to implement periodic data collection, measurement validation, and CSV logging.
- The importance of incremental development, independent component testing, system integration, and error handling in embedded systems.