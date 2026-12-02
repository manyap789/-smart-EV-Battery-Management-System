
# EV BMS – System Architecture

## Dual ECU Communication Architecture

```mermaid
flowchart TB
    A["Battery Voltage Sensor"]
    B["Temperature Sensor"]

    A --> C["Battery ECU - STM32 Node 1"]
    B --> C

    C --> D["CAN Transceiver"]
    D --> E["CAN Bus"]
    E --> F["CAN Transceiver"]

    F --> G["Dashboard ECU - STM32 Node 2"]
    G --> H["Battery Monitoring Data"]
```

## System Description

- Battery ECU reads voltage and temperature sensor inputs.
- Battery ECU processes the sensor readings.
- CAN communication transfers monitoring data.
- Dashboard ECU receives the transmitted data.
