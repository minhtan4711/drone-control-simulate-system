# Architectural Overview
```mermaid
graph TD
    %% Định nghĩa các thực thể
    Op[Operator]
    QGC[QGroundControl]
    Drone[Drone / Simulator]
    Bridge[Bridge Service - C++]
    Broker[MQTT Broker]
    Server[Central Management Server]

    %% Luồng dữ liệu và Giao thức
    Op -->|Điều khiển| QGC
    QGC <-->|MAVLink| Drone
    Drone <-->|MAVLink| Bridge
    Bridge <-->|JSON / MQTT| Broker
    Broker <-->|Dữ liệu tổng hợp| Server
```

# Folder Structure

```text
drone-control-system
│
├── simulator
│
├── bridge-service
│
│   ├── udp_listener
│   ├── mavlink_decoder
│   ├── telemetry_processor
│   ├── mqtt_client
│   └── command_handler
│
├── central-server
│
└── tools
```