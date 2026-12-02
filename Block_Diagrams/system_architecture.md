EV BMS – System Architecture

Dual ECU Communication Architecture

flowchart TB
    A["Battery Voltage Sensor"]
    B["Temperature Sensor"]

    A --> C["Battery ECU - STM32 Node 1"]
    B --> C

    C --> D["CAN Transceiver"]
    D --> E["CAN Bus"]
    E --> F["CAN Transceiver"]

    F --> G["Dashboard ECU - STM32 Node 2"]
    G --> H["Battery Monitoring Dashboard"]

System Description

1. Battery ECU reads voltage and temperature sensor inputs.
2. Battery ECU processes the sensor readings.
3. CAN communication transfers monitoring data between the two STM32 nodes.
4. Dashboard ECU receives the transmitted data.
5. The dashboard displays the battery monitoring information.

Main Components

- STM32 Microcontroller – Battery ECU
- STM32 Microcontroller – Dashboard ECU
- Battery Voltage Sensor
- Temperature Sensor
- CAN Transceivers
- CAN Bus Communication

Implemented Features

- Communication between two STM32 boards using CAN.
- Real-time voltage monitoring.
- Real-time temperature monitoring.
- Battery monitoring data transfer to the dashboard ECU.
