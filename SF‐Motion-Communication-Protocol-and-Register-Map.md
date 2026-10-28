# SF-Motion Communication Protocol and Register Map

This page describes the USB serial and CAN frame layouts and the register addresses.

## USB Serial Data

A USB serial frame starts with a fixed header, followed by a length byte and the communication payload. The length is the number of bytes after the length byte; it counts frame type, node ID, address, and data.

| Field | Size | Description |
|---|---:|---|
| Header | 2 bytes | Fixed value `A5 A5` (`0xA5A5`). Marks the start of a frame. |
| Total length | 1 byte | Payload length in bytes. Equals `3 + data length` (frame type + node ID + address + data); does not include the header or length byte. |
| Frame type | 1 byte | Explained below |
| Node ID | 1 byte | Identifies the motor/controller node addressed by the request or sending the response. |
| Address | 1 byte | Register address. |
| Data | 0–7 bytes | Register value or response status, depending on frame type. Read request and streaming-control request data are empty. |

USB frame order: `Header` → `Total length` → `Frame type` → `Node ID` → `Address` → `Data`.

## CAN Standard ID and CAN Message

CAN runs at **500 kbit/s** and uses an 11-bit standard ID. The standard ID contains the frame type and node ID. The CAN message data contains the register address and optional value or status bytes.

| Field | Size | Description |
|---|---:|---|
| **CAN Standard ID** | **11 bits** | Identifier composed of the frame type and node ID. Formed as `(frame_type << 8) | node_id`. |
| Frame type | 3 bits | Explained below |
| Node ID | 8 bits | Identifies the motor/controller node addressed by the request or sending the response. These occupy bits 7–0 of the standard ID. |

| Field | Size | Description |
|---|---:|---|
| **CAN Message** | **1–8 bytes** | CAN data field. DLC indicates the number of bytes in this field. |
| Address | 1 byte | First byte of the CAN message; identifies the register. |
| Data | 0–7 bytes | Register value or response status, depending on frame type. Read requests and streaming-control requests have no data bytes. |

## Frame types

| Value | Name | Purpose |
|---:|---|---|
| `0x00` | `RESPONSE` | Device reply to a read, write, or streaming-control request. |
| `0x01` | `READ` | Host requests a register value; request data is empty. |
| `0x02` | `WRITE` | Host writes a register value or triggers a command. |
| `0x03` | `ENABLE_STREAMING` | Host enables streaming for an address; request data is empty. |
| `0x04` | `DISABLE_STREAMING` | Host disables streaming for an address; request data is empty. |
| `0x05` | `STREAMING` | Device sends a streamed value without a preceding read request. |

## Request and response behavior

- **Read:** send `READ` with node ID and address. A successful `RESPONSE` carries the value in the register data type. A failed read returns a signed 1-byte nonzero status.
- **Write:** send `WRITE` with node ID, address, and value bytes. A command register has no value data. The `RESPONSE` contains a signed 1-byte status: `0` means success; nonzero means an error.
- **Streaming control:** send `ENABLE_STREAMING` or `DISABLE_STREAMING` with no data. The response contains a signed 1-byte status.
- **Streamed value:** a `STREAMING` frame carries the node ID, address, and a 4-byte `float`. The register must be marked `Yes` in the table to support streaming.

For USB serial, the frame type and node ID are payload bytes. For CAN, those same fields are encoded in the 11-bit standard identifier. In both transports, the register address precedes the data bytes.

### USB example: read `kv`

For node ID `0x01`, address `0x10` (`kv`), the USB request is `A5 A5 03 01 01 10`: header `A5 A5`, length `03`, type `READ` (`01`), node `01`, address `10`.

A successful response for `kv = 1.0` is `A5 A5 07 00 01 10 00 00 80 3F`, where `00 00 80 3F` is the little-endian 4-byte float.

### CAN example: read `kv`

For node ID `0x01`, the 11-bit standard ID is `(0x01 << 8) | 0x01` = `0x101` (type `READ`, node `01`). The CAN data field is `10` (address `kv`), and DLC is 1.

A successful response uses standard ID `0x001` (type `RESPONSE`, node `01`) and data `10 00 00 80 3F`: address `10` followed by the little-endian float `1.0`; DLC is 5.

## Register table

Addresses are shown in decimal and hexadecimal. `R` = readable; `W` = writable; `R/W` = both. Successful reads return the listed C data type; failed reads return a signed 1-byte status. Writes return a signed 1-byte status (`0` = success, nonzero = error). Command registers have no write data.

| Address (dec) | Address (hex) | Register | Data type | Access | Read response | Write request | Write response | Streaming |
|---:|---:|---|---|:---:|---|---|---|:---:|
| 2 | 0x02 | `device_id` | `uint8_t` | R/W | `uint8_t` | `uint8_t` | int8_t status | No |
| 6 | 0x06 | `system_reset` | Command | W | — | No data | int8_t status | No |
| 7 | 0x07 | `default_config` | Command | W | — | No data | int8_t status | No |
| 8 | 0x08 | `save_config` | Command | W | — | No data | int8_t status | No |
| 9 | 0x09 | `start_measure_resistance` | Command | W | — | No data | int8_t status | No |
| 10 | 0x0A | `start_measure_ld` | Command | W | — | No data | int8_t status | No |
| 11 | 0x0B | `start_measure_lq` | Command | W | — | No data | int8_t status | No |
| 12 | 0x0C | `start_calibrate_abs_encoder` | Command | W | — | No data | int8_t status | No |
| 13 | 0x0D | `foc_mode` | `uint8_t` | R/W | `uint8_t` | `uint8_t` | int8_t status | No |
| 14 | 0x0E | `motor_mode` | `uint8_t` | R/W | `uint8_t` | `uint8_t` | int8_t status | No |
| 15 | 0x0F | `pole_pairs` | `uint8_t` | R/W | `uint8_t` | `uint8_t` | int8_t status | No |
| 16 | 0x10 | `kv` | `float` | R/W | `float` | `float` | int8_t status | No |
| 17 | 0x11 | `rs` | `float` | R/W | `float` | `float` | int8_t status | No |
| 18 | 0x12 | `ld` | `float` | R/W | `float` | `float` | int8_t status | No |
| 19 | 0x13 | `lq` | `float` | R/W | `float` | `float` | int8_t status | No |
| 20 | 0x14 | `flux_linkage` | `float` | R/W | `float` | `float` | int8_t status | No |
| 21 | 0x15 | `pwm_freq` | `uint32_t` | R/W | `uint32_t` | `uint32_t` | int8_t status | No |
| 22 | 0x16 | `gear_ratio` | `float` | R/W | `float` | `float` | int8_t status | No |
| 23 | 0x17 | `limit_current` | `float` | R/W | `float` | `float` | int8_t status | No |
| 24 | 0x18 | `id_kp` | `float` | R/W | `float` | `float` | int8_t status | No |
| 25 | 0x19 | `id_ki` | `float` | R/W | `float` | `float` | int8_t status | No |
| 26 | 0x1A | `id_deadband` | `float` | R/W | `float` | `float` | int8_t status | No |
| 27 | 0x1B | `iq_kp` | `float` | R/W | `float` | `float` | int8_t status | No |
| 28 | 0x1C | `iq_ki` | `float` | R/W | `float` | `float` | int8_t status | No |
| 29 | 0x1D | `iq_deadband` | `float` | R/W | `float` | `float` | int8_t status | No |
| 30 | 0x1E | `speed_kp` | `float` | R/W | `float` | `float` | int8_t status | No |
| 31 | 0x1F | `speed_ki` | `float` | R/W | `float` | `float` | int8_t status | No |
| 32 | 0x20 | `speed_out_max` | `float` | R/W | `float` | `float` | int8_t status | No |
| 33 | 0x21 | `speed_deadband` | `float` | R/W | `float` | `float` | int8_t status | No |
| 34 | 0x22 | `position_kp` | `float` | R/W | `float` | `float` | int8_t status | No |
| 35 | 0x23 | `position_ki` | `float` | R/W | `float` | `float` | int8_t status | No |
| 36 | 0x24 | `position_kd` | `float` | R/W | `float` | `float` | int8_t status | No |
| 37 | 0x25 | `position_out_max` | `float` | R/W | `float` | `float` | int8_t status | No |
| 38 | 0x26 | `position_deadband` | `float` | R/W | `float` | `float` | int8_t status | No |
| 39 | 0x27 | `position_d_filter_fc` | `float` | R/W | `float` | `float` | int8_t status | No |
| 40 | 0x28 | `impedance_stiffness` | `float` | R/W | `float` | `float` | int8_t status | No |
| 41 | 0x29 | `impedance_damping` | `float` | R/W | `float` | `float` | int8_t status | No |
| 42 | 0x2A | `cff_ref` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 43 | 0x2B | `fw_kp` | `float` | R/W | `float` | `float` | int8_t status | No |
| 44 | 0x2C | `fw_ki` | `float` | R/W | `float` | `float` | int8_t status | No |
| 45 | 0x2D | `fw_out_min` | `float` | R/W | `float` | `float` | int8_t status | No |
| 46 | 0x2E | `fw_enable` | `uint8_t` | R/W | `uint8_t` | `uint8_t` | int8_t status | No |
| 47 | 0x2F | `mtpa_enable` | `uint8_t` | R/W | `uint8_t` | `uint8_t` | int8_t status | No |
| 48 | 0x30 | `cur_sense_scale` | `float` | R/W | `float` | `float` | int8_t status | No |
| 49 | 0x31 | `cur_sense_ia_offset` | `float` | R/W | `float` | `float` | int8_t status | No |
| 50 | 0x32 | `cur_sense_ib_offset` | `float` | R/W | `float` | `float` | int8_t status | No |
| 51 | 0x33 | `cur_sense_ic_offset` | `float` | R/W | `float` | `float` | int8_t status | No |
| 52 | 0x34 | `vbus_sense_scale` | `float` | R/W | `float` | `float` | int8_t status | No |
| 53 | 0x35 | `vbus_sense_offset` | `float` | R/W | `float` | `float` | int8_t status | No |
| 54 | 0x36 | `current_set_point` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 55 | 0x37 | `speed_set_point` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 56 | 0x38 | `position_set_point` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 57 | 0x39 | `ia` | `float` | R | `float` | — | — | Yes |
| 58 | 0x3A | `ib` | `float` | R | `float` | — | — | Yes |
| 59 | 0x3B | `ic` | `float` | R | `float` | — | — | Yes |
| 60 | 0x3C | `i_alpha` | `float` | R | `float` | — | — | Yes |
| 61 | 0x3D | `i_beta` | `float` | R | `float` | — | — | Yes |
| 62 | 0x3E | `id` | `float` | R | `float` | — | — | Yes |
| 63 | 0x3F | `iq` | `float` | R | `float` | — | — | Yes |
| 64 | 0x40 | `va` | `float` | R | `float` | — | — | Yes |
| 65 | 0x41 | `vb` | `float` | R | `float` | — | — | Yes |
| 66 | 0x42 | `vc` | `float` | R | `float` | — | — | Yes |
| 67 | 0x43 | `v_alpha` | `float` | R | `float` | — | — | Yes |
| 68 | 0x44 | `v_beta` | `float` | R | `float` | — | — | Yes |
| 69 | 0x45 | `vd` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 70 | 0x46 | `vq` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 71 | 0x47 | `e_rad` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 72 | 0x48 | `actual_rpm` | `float` | R | `float` | — | — | Yes |
| 73 | 0x49 | `actual_angle` | `float` | R | `float` | — | — | Yes |
| 74 | 0x4A | `is_ref` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 75 | 0x4B | `rpm_ref` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 76 | 0x4C | `pos_ref` | `float` | R/W | `float` | `float` | int8_t status | Yes |
| 77 | 0x4D | `m_angle_rad` | `float` | R | `float` | — | — | Yes |
| 78 | 0x4E | `m_angle_rad_comp` | `float` | R | `float` | — | — | Yes |
| 79 | 0x4F | `v_bus` | `float` | R | `float` | — | — | Yes |
| 80 | 0x50 | `trajectory_v_max` | `float` | R/W | `float` | `float` | int8_t status | No |
| 81 | 0x51 | `trajectory_a_max` | `float` | R/W | `float` | `float` | int8_t status | No |
| 82 | 0x52 | `trajectory_j_max` | `float` | R/W | `float` | `float` | int8_t status | No |
| 83 | 0x53 | `trajectory_target_pos` | `float` | W | — | `float` | int8_t status | No |
| 84 | 0x54 | `start_calc_pole_pairs` | Command | W | — | No data | int8_t status | No |

> Register definitions are sourced from `communication/SFMotionRegisters.json`.



