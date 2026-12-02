# Software Documentation

## Project: Next-Gen Smart EV Battery Management System

### Development Environment

- STM32CubeIDE – Firmware development.
- Embedded C – Microcontroller programming.
- CAN Protocol – Communication between two STM32 ECU nodes.

### Software Architecture

The system consists of two software modules:

**1. Battery ECU (STM32 Node 1)**
- Reads battery voltage.
- Reads temperature sensor data.
- Processes sensor readings.
- Transmits monitoring data through CAN communication.

**2. Dashboard ECU (STM32 Node 2)**
- Receives monitoring data through CAN.
- Processes the received information.
- Displays battery monitoring parameters.

### Implemented Features

- CAN communication between two STM32 boards.
- Real-time voltage monitoring.
- Real-time temperature monitoring.
- Transfer of battery monitoring data to the dashboard.

### Future Enhancements

- CAN network health monitoring.
- Battery safety alerts.
- Diagnostic trouble code (DTC) logging.
- FreeRTOS-based task scheduling.
- Predictive battery monitoring.
