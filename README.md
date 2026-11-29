# Modular Warehouse Automation Architecture

Independent engineering design study by Victor Olaye exploring modular PLC control, robotics integration, SCADA and middleware for a warehouse cell.

## Architecture

![System architecture](architecture_diagrams/system_architecture.png)

The design explores PLC function blocks, robot handshakes, OPC UA and MQTT telemetry, SCADA visualisation and remote monitoring.

## Repository structure

- [Architecture diagrams](architecture_diagrams/)
- [Additional diagrams](diagrams/)
- [PLC logic](plc_code/)
- [Robot programs](robot_programs/)
- [Python middleware](python_middleware/)
- [SCADA configuration](scada_config/)
- [Design and testing documentation](docs/)

## Engineering considerations

Review component documentation and configuration before local execution. Dependencies, hardware interfaces and integration tests must be verified for the target environment. This design is not a validated production or safety-control system.

[Professional website](https://victorolaye.com)
