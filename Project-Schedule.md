# Overview

My Embedded Environmental Monitoring System will be developed over three sprints, followed by a final project demonstration on December 2, 2026.

The project will be completed individually. Each sprint will focus on specific development milestones, with tasks and deliverables organized to ensure that the hardware, software, and networking components are completed and integrated before the final demonstration.

# Project Timeline

| Milestone | Start Date | Due Date | Estimated Hours |
|---|---|---|---|
| Sprint 1: Hardware and Buildroot Setup | November 2, 2026 | November 8, 2026 | 10–12 |
| Sprint 2: Driver and Monitoring Application | November 9, 2026 | November 15, 2026 | 12–15 |
| Sprint 3: Networking and System Integration | November 16, 2026 | November 29, 2026 | 10–15 |
| Final Demonstration | December 2, 2026 | December 2, 2026 | Included in Sprint 3 |

# Sprint 1: Hardware and Buildroot Setup

**Dates:** November 2–8, 2026

**Estimated Effort:** 10–12 hours

### Tasks

- Obtain the Raspberry Pi 4 Model B and required hardware accessories
- Set up the development environment and install the necessary Buildroot tools
- Configure Buildroot for the Raspberry Pi 4 Model B
- Build a custom Linux image using Buildroot
- Boot the Raspberry Pi using the generated image
- Connect the BME280 environmental sensor to the Raspberry Pi through the I2C interface
- Configure Raspberry Pi firmware settings to enable I2C communication
- Verify that the sensor is detected and can be accessed through the I2C interface

### Deliverables

- Buildroot image successfully running on the Raspberry Pi
- BME280 sensor connected to the Raspberry Pi
- Verified I2C communication between the Raspberry Pi and sensor
- Documentation of the hardware and Buildroot setup

### Sprint Completion Criteria

The Raspberry Pi must successfully boot the custom Buildroot Linux image, and the BME280 sensor must be connected and accessible through I2C.

### Github Issues

* [Set Up Raspberry Pi 4 Buildroot Environment](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/1) - Complete
* [Configure I2C Support and Generate Raspberry Pi 4 Linux Image](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/2) - Complete
* [Raspberry Pi 4 and BME280 Hardware Bring-Up](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/3) - Complete

# Sprint 2: Driver and Monitoring Application

**Dates:** November 9–15, 2026

**Estimated Effort:** 12–15 hours

### Tasks

- Develop a custom Linux I2C device driver for the BME280 sensor
- Implement a character device interface to allow userspace applications to access sensor data
- Implement sensor initialization and measurement-reading functionality in the driver
- Test communication between the driver and the BME280 sensor
- Develop a userspace monitoring application in C
- Retrieve sensor measurements through the character device interface
- Implement periodic sensor sampling and data logging
- Display temperature, humidity, and pressure readings

### Deliverables

- Custom BME280 I2C kernel driver
- Character device interface for accessing sensor measurements
- Userspace C monitoring application
- Ability to retrieve and display temperature, humidity, and pressure readings
- Basic periodic sampling and logging functionality

### Sprint Completion Criteria

The userspace monitoring application must successfully retrieve sensor measurements through the custom driver and character device interface and display the readings.

### Github Issues

* [Develop Custom BME280 Linux I2C Driver](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/4) - Complete
* [Develop Environmental Monitoring Application](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/5) - Complete

# Sprint 3: Networking and System Integration

**Dates:** November 16–29, 2026

**Estimated Effort:** 10–15 hours

### Tasks

- Develop a TCP server that runs on the Raspberry Pi
- Develop a TCP client that runs on a separate computer
- Implement communication between the TCP client and server to request and retrieve sensor measurements
- Integrate the Buildroot system, I2C driver, character device, monitoring application, and networking components
- Test periodic sensor sampling and remote data access
- Implement basic error handling for sensor communication and network connections
- Debug and resolve integration issues
- Complete project documentation and prepare the final demonstration

### Deliverables

- TCP server running on the Raspberry Pi
- TCP client capable of connecting from a remote computer
- Remote access to environmental sensor readings
- Fully integrated environmental monitoring system
- Project documentation and demonstration materials

### Sprint Completion Criteria

A remote computer must be able to connect to the Raspberry Pi through TCP and retrieve environmental measurements collected by the BME280 sensor.

### Github Issues

* [Implement TCP Server and Client](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/6) - Complete
* [Integrate and Test Complete System](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/7) - Complete
* [Prepare Final Documentation and Demonstration](https://github.com/cu-ecen-aeld/final-project-hafsashaukat/issues/8) - In Progress

## Final Project Demonstration

**Date:** December 2, 2026

The final demonstration will showcase the complete Networked Embedded Environmental Monitoring System.

### Demonstration Tasks

- Boot the Raspberry Pi using the custom Buildroot Linux image
- Demonstrate communication with the BME280 sensor over I2C
- Show the custom Linux I2C driver and character device interface working
- Run the userspace monitoring application
- Display and log temperature, humidity, and pressure measurements
- Demonstrate remote communication between the Raspberry Pi TCP server and a client computer
- Show that sensor measurements can be requested and retrieved remotely
- Demonstrate simultaneous local sensor monitoring and remote TCP measurement retrieval
- Demonstrate basic TCP error handling and successful recovery
- Verify that environmental measurements are recorded in the CSV log

# Risk Management

| Potential Risk | Mitigation Strategy |
|---|---|
| Buildroot configuration or boot issues | Begin system configuration early and verify the generated image before moving on to driver development. |
| I2C communication problems | Verify wiring, power connections, device addresses, and device tree configuration. |
| Kernel driver integration issues | Develop and test the driver incrementally before integrating it with the full application. |
| Incorrect or inconsistent sensor readings | Verify sensor initialization, register configuration, and measurement calculations against the BME280 documentation. |
| TCP communication issues | Test the server and client independently before integrating them with the monitoring application. |
| Limited development time | Prioritize the core sensor, driver, and networking functionality before adding optional features. |

# Progress Tracking

Project tasks, development progress, and completed milestones will be tracked through the project's GitHub repository, GitHub Issues, and commit history.

Each sprint includes links to its assigned GitHub Issues. Every issue contains a detailed Definition of Done (DoD), dependencies, identified blockers, and a checklist of tasks required for completion.

All project issues are assigned to the individual project developer. Completed issues will be closed once their Definition of Done has been satisfied, while incomplete or blocked tasks will remain open until resolved.

Each sprint will conclude with a working milestone that provides the foundation for the next stage of development. Any issues or delays will be documented and addressed during the following sprint to keep the project on schedule.