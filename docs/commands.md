# Control Command List

## A. System & Status

| CMD ID | Command Name | Payload (Send) | Response (ACK) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `0x00` | **Heartbeat** | None | None | Required for TCP keep-alive. |
| `0x01` | **Get Firmware** | None | `uint32` Cam Ver<br>`uint32` Gimbal Ver<br>`uint32` Zoom Ver | Get firmware versions. |
| `0x02` | **Get Hardware ID** | None | `uint8[12]` Hardware ID | ID String. |
| `0x0A` | **System Info** | None | `uint8` Reserved<br>`uint8` HDR (0:Off, 1:On)<br>`uint8` Reserved<br>`uint8` Record State (0:No, 1:Rec, 2:No Card, 3:Loss)<br>`uint8` Motion Mode (0:Lock, 1:Follow, 2:FPV)<br>`uint8` Mount (1:Normal, 2:Inv)<br>`uint8` Video Out Status | Checks recording status and SD card presence. |
| `0x80` | **Soft Reboot** | `uint8` 1: Reboot Camera<br>`uint8` 1: Reboot Gimbal | `uint8` Cam Status<br>`uint8` Gimbal Status | Soft reset device. |

## B. Gimbal Control

| CMD ID | Command Name | Payload (Send) | Response (ACK) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `0x07` | **Gimbal Rotation** | `int8` Yaw Speed (-100~100)<br>`int8` Pitch Speed (-100~100) | `uint8` 1:Success | 0 stops rotation. Positive/Negative values determine direction. |
| `0x08` | **Center** | `uint8` 1: Center | `uint8` 1:Success | Resets gimbal to (0,0). |
| `0x0D` | **Get Attitude** | None | `int16` Yaw (deg*10)<br>`int16` Pitch (deg*10)<br>`int16` Roll (deg*10)<br>`int16` Yaw Speed<br>`int16` Pitch Speed<br>`int16` Roll Speed | Real-time angles. Divide by 10 for degrees. |
| `0x0E` | **Set Attitude** | `int16` Target Yaw (deg*10)<br>`int16` Target Pitch (deg*10) | `int16` Curr Yaw<br>`int16` Curr Pitch<br>`int16` Curr Roll | Move to absolute angle. A8 Mini Pitch Limit: -90° to +25°. |
| `0x19` | **Get Mode** | None | `uint8` Mode | 0: Lock, 1: Follow, 2: FPV. |
| `0x0C` | **Set Mode** | `uint8` Func Type | None | Types:<br>3: Lock Mode<br>4: Follow Mode<br>5: FPV Mode<br>9: Tilt Down 90° |

## C. Camera & Imaging

| CMD ID | Command Name | Payload (Send) | Response (ACK) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `0x0C` | **Function** | `uint8` Func Type | None | Types:<br>0: Take Photo<br>2: Toggle Record<br>8: Disable HDMI/CVBS (Reboot req) |
| `0x04` | **Auto Focus** | `uint8` 1: Trigger<br>`uint16` Touch X<br>`uint16` Touch Y | `uint8` 1:Success | Touch coords based on stream resolution. |
| `0x05` | **Manual Zoom** | `int8` 1:In, 0:Stop, -1:Out | `uint16` Zoom Multiple (x10) | Digital/Optical zoom control. |
| `0x20` | **Get Encode Params** | `uint8` Stream Type (0:Rec, 1:Main) | `uint8` Type, `uint8` Codec (1:H264, 2:H265), `uint16` W, `uint16` H, `uint16` Bitrate, `uint8` FPS | Check resolution/bitrate. |
| `0x21` | **Set Encode Params** | `uint8` Type<br>`uint8` Codec<br>`uint16` W, `uint16` H<br>`uint16` Bitrate (kbps)<br>`uint8` Reserved (0)<br>`uint8` Reserved | `uint8` Type<br>`uint8` Success (1) | Set resolution/bitrate. Rec stream codec is fixed. |
| `0x48` | **Format SD** | `uint8` 1: Start Format | `uint8` 1:Success | Destructive operation. |
| `0x49` | **Get Name Type** | None | `uint8` File Type<br>`uint8` Name Type | Name Type: 1: Index, 2: Timestamp. |
| `0x4A` | **Set Name Type** | `uint8` File Type (0:Pic, 2:Vid)<br>`uint8` Name Type | `uint8` File Type<br>`uint8` Name Type | Set to Timestamp (2) for easier sorting. |

## D. AI Tracking (A8 Mini)

| CMD ID | Command Name | Payload (Send) | Response (ACK) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `0x4D` | **Get AI Status** | None | `uint8` 0:Off, 1:On | Check if AI is active. |
| `0x51` | **Set AI Stream** | `uint8` 1:Enable, 0:Disable | `uint8` 1:Success | Enables the stream of coords (CMD 0x50). |
| `0x50` | **AI Stream Data** | Receiving Only | `uint16` X, `uint16` Y<br>`uint16` W, `uint16` H<br>`uint8` ID<br>`uint8` Status | ID: 0:Human, 1:Car.<br>Status: 0:Tracking, 2:Lost. |
