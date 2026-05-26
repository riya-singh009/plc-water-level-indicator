# PLC Water Level Indicator and Water Pump Control System

## Description
This project is a PLC-based water level indicator and automatic water pump control system developed using Arduino Uno, water level sensors, relays, and PLC ladder logic. The system detects different water levels in the tank and controls the water pump automatically based on sensor signals.

## Objective
To monitor water levels and automate water pump operation using sensor-based control and PLC ladder logic.

## Components Used

- Arduino Uno
- 3 Water Level Sensors
- 3 × 5V Relay Modules
- PLC (24V DC)
- 24V Relay
- Mini Water Pump
- 9V Battery
- Connecting Wires
- Power Supply

## System Connections

- Three water level sensors are connected to the digital input pins of Arduino Uno.
- Arduino Uno provides power supply to the water level sensors and 5V relay modules.
- Based on sensor status, Arduino Uno sends output signals to three 5V relay modules.
- Relay COM terminals are connected to the 24V PLC supply.
- Relay NO terminals are connected to the PLC input terminals.
- The PLC processes the relay input signals using ladder logic.
- PLC output terminal is connected to the positive terminal of a 24V relay.
- Negative terminal of the relay is connected to PLC ground.
- The 24V relay controls a mini water pump connected through a 9V battery supply.

## Working

Three water level sensors are placed at different heights in the water tank to detect low, medium, and high water levels. These sensors are connected to the digital input pins of Arduino Uno. Based on the sensor readings, Arduino Uno sends control signals to three 5V relay modules. The relay outputs provide input signals to the PLC operating at 24V DC. Ladder logic programmed in the PLC processes these inputs and controls the output relay for automatic operation of the mini water pump. The system automatically monitors and maintains the required water level while reducing manual intervention.

## Features

- Automatic water level monitoring
- PLC-based ladder logic control
- Automatic water pump ON/OFF control
- Three-level water indication
- Sensor-based automation
- Industrial control system concept

## Skills Used

- PLC Programming
- Ladder Logic
- Arduino Uno
- Relay Interfacing
- Water Level Sensors
- Industrial Automation
- Control Logic
- Sensor Interfacing
- Electrical Wiring
- Process Control

## Outcome

The project helped in understanding PLC ladder logic programming, relay interfacing, sensor-based automation, Arduino-PLC integration, and automatic industrial control systems.
