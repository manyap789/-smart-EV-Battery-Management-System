# -smart-EV-Battery-Management-System
Smart EV Battery Management System using STM32 and CAN Communication.
# Next-Gen Smart EV BMS with Intelligent ECU Dashboard & CAN Network Diagnostics

## 1. Project Overview

The Next-Gen Smart Electric Vehicle Battery Management System (EV BMS) is an embedded systems project developed using two STM32 microcontrollers with Controller Area Network (CAN) communication.

The system monitors battery voltage and temperature in real time and enables communication between two Electronic Control Units (ECUs).

The project demonstrates the implementation of a dual-ECU architecture for electric vehicle battery monitoring using embedded C programming, STM32 microcontrollers, sensor interfacing, and CAN communication.

## 2. Project Objectives

- Develop a smart battery monitoring system for electric vehicles.
- Monitor battery voltage in real time.
- Monitor battery temperature.
- Establish CAN communication between two STM32 microcontrollers.
- Exchange battery monitoring data between two ECU nodes.
- Understand automotive embedded systems and ECU communication.

## 3. System Architecture

The proposed system consists of two main Electronic Control Units (ECUs).

### Battery ECU – STM32 Node 1

Responsibilities:
- Read battery voltage.
- Monitor battery temperature.
- Process sensor readings.
- Transmit monitoring data through the CAN bus.

### Dashboard ECU – STM32 Node 2

Responsibilities:
- Receive battery monitoring data through CAN communication.
- Process the received information.
- Provide battery voltage and temperature information for dashboard monitoring.

### Communication Architecture

Battery ECU (STM32 Node 1)  
↓  
CAN Transceiver  
↓  
CAN Bus  
↓  
CAN Transceiver  
↓  
Dashboard ECU (STM32 Node 2)

## 4. Implemented Features

### 1. Real-Time Battery Voltage Monitoring
- Monitors battery voltage using a sensor input.
- Processes voltage readings through the STM32 microcontroller.

### 2. Real-Time Temperature Monitoring
- Measures battery temperature using a temperature sensor.
- Processes temperature readings for battery monitoring.

### 3. CAN Communication Between Two STM32 Boards
- Establishes communication between two STM32 microcontrollers.
- Transmits and receives battery monitoring information through the CAN network.

## 5. Hardware Components

- STM32 Microcontroller Boards – 2
- Voltage sensing circuit
- Temperature sensor
- CAN transceiver modules
- CAN communication bus
- Supporting electronic components and power supply

*Exact component models and specifications will be added after verification.*

## 6. Software and Development Tools

- STM32CubeIDE
- Embedded C
- STM32 microcontroller development environment
- CAN communication protocol

## 7. Working Principle

1. The Battery ECU reads battery voltage and temperature.
2. The STM32 processes the sensor readings.
3. The Battery ECU transmits the monitoring data through CAN communication.
4. The Dashboard ECU receives the transmitted data.
5. The received information is used for battery monitoring.

## 8. Applications

- Electric vehicle battery monitoring.
- Automotive embedded systems.
- CAN-based ECU communication.
- Battery monitoring and safety applications.

## 9. Future Enhancements

The following features are considered for future development:

- CAN network health monitoring.
- Eco-driving score calculation.
- Thermal runaway detection and safety cutoff.
- Predictive battery failure alerts.
- FreeRTOS-based task scheduling.
- Diagnostic Trouble Code (DTC) logging.

## 10. Project Status

- Hardware implementation: Completed.
- Software implementation: Completed and demonstrated.
- CAN communication between two STM32 boards: Implemented.
- Real-time voltage and temperature monitoring: Implemented.
- Original source code: Currently unavailable; firmware reconstruction is planned.

## 11. Conclusion

This project demonstrates a dual-ECU architecture for electric vehicle battery monitoring using STM32 microcontrollers and CAN communication.

It provides practical experience in embedded systems, sensor interfacing, microcontroller programming, and automotive communication protocols.

---

**Project Domain:** Embedded Systems | Automotive Electronics | Electric Vehicles

**Controller:** STM32 Microcontrollers

**Communication Protocol:** CAN Bus

**Development Environment:** STM32CubeIDE
