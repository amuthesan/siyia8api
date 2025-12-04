# SDK Packet Protocol (UDP/TCP)

All control commands share this frame structure.

## Frame Structure

| Index | Field | Byte Length | Description |
| :--- | :--- | :--- | :--- |
| 0 | **STX** | 2 | Starting Mark: `0x5566` (Fixed) |
| 2 | **CTRL** | 1 | `0`: Need ACK (Standard Request)<br>`1`: ACK Pack (Response) |
| 3 | **Data_Len** | 2 | Length of **DATA** field only (Low byte first) |
| 5 | **SEQ** | 2 | Sequence number (`0`~`65535`) |
| 7 | **CMD_ID** | 1 | Command ID (Hex) |
| 8 | **DATA** | N | Payload (Length determined by `Data_Len`) |
| 8+N | **CRC16** | 2 | CRC16 Checksum of the entire packet (STX to DATA) |

## Notes

- **Endianness:** Little Endian (Low byte first).
- **Integer Mapping:** Angles are often mapped x10 (e.g., 90.5° = 905).

## Heartbeat (TCP Only)

If using TCP, you must send this packet periodically:

```
55 66 01 01 00 00 00 00 00 59 8B
```

- **CMD ID:** `0x00`
