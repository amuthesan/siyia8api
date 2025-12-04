# Network Configuration

## Interface Type

| Type | IP Address | Port | Protocol | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Control (UDP)** | `192.168.144.25` | `37260` | UDP | Gimbal movement, camera settings, AI tracking. No heartbeat required. |
| **Control (TCP)** | `192.168.144.25` | `37260` | TCP | Same as UDP but requires Heartbeat packet sent regularly. |
| **Web API (HTTP)** | `192.168.144.25` | `82` | HTTP | File system access, photo/video download. |
| **RTSP Video** | `192.168.144.25` | `8554` | RTSP | Standard SIYI RTSP stream (Main stream usually at `/main.264`). |
