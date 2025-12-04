# SIYI A8 Mini API Documentation & SDK

This project documents the API and SDK for the SIYI A8 Mini Gimbal Camera. It provides details on network configuration, packet protocol, control commands, and the web API.

## Documentation

- [Network Configuration](docs/network.md): IP addresses, ports, and protocols.
- [SDK Packet Protocol](docs/protocol.md): Structure of the UDP/TCP control packets.
- [Control Commands](docs/commands.md): List of commands for system, gimbal, camera, and AI control.
- [Web API Reference](docs/web_api.md): HTTP API for file management.

## Examples

- [CRC16 Implementation (C)](examples/crc16.c)
- [CRC16 Implementation (Python)](examples/crc16.py)

## Device Information

- **Device:** SIYI A8 Mini Gimbal Camera
- **Protocol Version:** v0.1.1 (External SDK)
- **Endianness:** Little Endian (Low byte first)
