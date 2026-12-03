# Overview
The goal of this project is to develop a networked embedded environmental monitoring system using a Raspberry Pi 4 Model B running a custom Buildroot Linux image. The system will communicate with a BME280 environmental sensor over the I2C bus to collect temperature, humidity, and pressure measurements.

A custom Linux I2C device driver communicates with the sensor and exposes the measurements through a character device interface. A userspace C application periodically retrieves sensor readings, processes and logs the measurements. A separate TCP server retrieves sensor readings through the character device and makes them remotely accessible to a TCP client.

The project combines embedded Linux development, kernel driver development, hardware interfacing, and network communication in a single system.

### Project Goals
* Configure and build a custom Linux image using Buildroot
* Interface a BME280 environmental sensor with the Raspberry Pi 4 over I2C
* Develop a Linux kernel driver to communicate with the sensor
* Expose sensor data to userspace through a character device interface
* Develop a C application to periodically collect and log sensor measurements
* Implement TCP socket communication to allow a remote computer to retrieve sensor readings
* Test and document the complete system

### System Architecture
The system consists of a Raspberry Pi 4 connected to a BME280 sensor through the I2C interface. The Raspberry Pi runs a custom Buildroot Linux image with the required hardware and networking support. The custom kernel driver and userspace applications are built separately and deployed to the Raspberry Pi.

The environmental monitoring application retrieves measurements from the character device and logs them locally. A separate TCP server independently retrieves measurements from the same character device and provides them to a remote computer through a TCP connection.

```mermaid
flowchart TB
    subgraph HW["Physical Hardware"]
        direction LR
        PI["Raspberry Pi 4 Model B"]
        SENSOR["BME280 Sensor<br/>Temperature<br/>Humidity<br/>Pressure"]
        PC["Remote Computer<br/>TCP Client"]
    end

    subgraph LINUX["Raspberry Pi 4 — Buildroot Linux"]
        direction TB

        subgraph KERNEL["Linux Kernel Space"]
            I2C["I2C Controller<br/>and Linux I2C Subsystem"]
            DRIVER["Custom BME280<br/>I2C Device Driver"]
            CHR["Character Device<br/>/dev/bme280"]
            I2C --> DRIVER --> CHR
        end

        subgraph USER["Userspace"]
            APP["Environmental<br/>Monitoring Application"]
            LOG["CSV Sensor Data Logging"]
            SERVER["TCP Server<br/>Port 9000"]
            APP --> LOG
        end

        CHR <-->|"Read sensor data"| APP
        CHR <-->|"Read sensor data"| SERVER
    end

    SENSOR <-->|"I2C communication"| I2C
    PI -.->|"Runs Buildroot Linux"| LINUX
    SERVER <-->|"TCP over Wi-Fi"| PC

    classDef hardware fill:#e8f1ff,stroke:#3478c8,color:#16365c,stroke-width:2px
    classDef kernel fill:#e9f5ec,stroke:#38834a,color:#194b28,stroke-width:1.5px
    classDef userspace fill:#fff2df,stroke:#c88728,color:#68400d,stroke-width:1.5px
    class SENSOR,PI,PC hardware
    class I2C,DRIVER,CHR kernel
    class APP,LOG,SERVER userspace
```
# Target Build System
The project will use Buildroot to generate a custom embedded Linux image for the Raspberry Pi 4 Model B.

Buildroot will be used to configure and build the Linux kernel, root filesystem, and required userspace components. The final image will be deployed to a microSD card and run directly on the Raspberry Pi 4.

# Hardware Platform
The primary hardware platform will be a Raspberry Pi 4 Model B with 2 GB of RAM.

The project will use the following hardware:
| Component | Purpose |
|---|---|
| Raspberry Pi 4 Model B (2 GB) | Main embedded Linux platform |
| BME280 sensor module | Measures temperature, humidity, and pressure |
| MicroSD card (32 GB or larger) | Stores the Buildroot image and system data |
| USB-C power supply | Powers the Raspberry Pi 4 |
| Breadboard and jumper wires | Connects the sensor to the Raspberry Pi |

The BME280 sensor will connect to the Raspberry Pi through its I2C interface. Only one Raspberry Pi board and one environmental sensor are required.

Useful documentation:
* [Raspberry Pi 4 Documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
* [Buildroot Documentation](https://buildroot.org/docs.html)
* [BME280 Sensor Documentation](https://bme280.readthedocs.io/en/latest/)

# Open Source Projects Used
The project will use the following open-source software:
* Buildroot: Used to configure and generate the embedded Linux image.
* Linux Kernel: Provides the operating system, kernel module support, I2C subsystem, and character device infrastructure.
* Linux userspace networking APIs: Used by the application to implement TCP socket communication.

Documentation and hardware resources will include the BME280 datasheet and Raspberry Pi hardware documentation.

# Previously Discussed Content
The project will incorporate concepts covered in lectures and previous assignments, including:
* Buildroot configuration and embedded Linux image generation
* Linux kernel modules and device driver development
* Character device drivers and file operations
* I2C communication and device interfacing
* C programming in Linux userspace
* Linux networking and TCP socket programming
* Kernel synchronization and safe access to shared resources
* Linux system calls and userspace/kernel-space interaction

These topics provide the foundation for implementing the sensor driver, userspace monitoring application, and network communication.

# New Content
### Class-Discussed Topics Not Included in Previous Assignments
* Integrating a physical I2C environmental sensor with a custom Linux device driver
* Configuring Raspberry Pi firmware settings to enable the I2C interface and registering external sensor hardware through the Linux I2C subsystem
* Integrating a custom kernel driver, character device interface, and userspace application into a complete Buildroot Linux system
* Applying kernel synchronization techniques to coordinate periodic sensor data collection and access to shared data

### Topics Not Yet Discussed in Class
* Understanding the BME280 register map, calibration coefficients, and initialization sequence
* Implementing the sensor-specific compensation algorithms to convert raw measurements into temperature, humidity, and pressure readings
* Designing a periodic environmental data collection and logging application
* Evaluating sensor measurement plausibility and handling sensor access errors
* Testing the reliability of remote sensor data transmission in a complete embedded monitoring system

# Source Code Organization
All project source code will be maintained in a single GitHub repository to simplify development, integration, and version control.

The repository will contain the following components:
* **Buildroot**: Project-specific Buildroot configuration and files required to generate the embedded Linux image for the Raspberry Pi 4 Model B
* **Device Driver**: Custom BME280 I2C kernel driver and character device interface
* **Application**: Userspace C application for collecting, processing, and logging environmental measurements
* **Networking**: TCP server and client implementation for remote access to sensor readings
* **Build and Verification**: Makefiles, documented deployment procedures, and system verification instructions
* **Documentation**: Project architecture, setup instructions, and testing documentation

**Additional Repository Request**: No additional repositories are requested at this time. All project components will be maintained in the primary project repository

Organized repository structure:

```text
environmental-monitoring/
├── README.md
├── .gitignore
├── buildroot/
│   ├── configs/
│   ├── board/
│   ├── Config.in
│   ├── external.mk
│   └── external.desc
├── driver/
│   ├── Makefile
│   └── bme280_driver.c
├── application/
│   ├── Makefile
│   └── environmental_monitor.c
├── network/
│   ├── Makefile
│   ├── server.c
│   └── client.c
└── docs/
    ├── headless_setup.md
    ├── integration_verification.md
    ├── network_protocol.md
    ├── sprint2_verification.md
    └── sprint3_verification.md
```
# Schedule Page
[Schedule page](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/wiki/Project-Schedule)

# Student Video Demo
[Video demo page](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/wiki/Hafsa-Shaukat-Final-Project-Video)