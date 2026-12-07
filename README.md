# CRSF-ESP32

`CRSF-ESP32` is an Arduino library for ESP32 microcontrollers that receives and sends Crossfire (CRSF) frames. It supports RC channel decoding, telemetry, device information, CRSF parameter menus, and selected MultiSwitch commands.

> This document describes version 0.5.0. The API names below match the source code exactly.

## Requirements and wiring

- ESP32 family board supported by Arduino-ESP32, including ESP32, C3, S2, and S3.
- A CRSF-capable receiver (for example ExpressLRS or TBS Crossfire) with an available UART.
- CRSF uses **420000 baud, 8N1**. The library configures this automatically.
- Connect receiver **TX -> ESP32 RX**, receiver **RX -> ESP32 TX**, and connect **GND -> GND**.
- Use only compatible logic levels. Do not connect a 5 V UART output directly to an ESP32 GPIO.

Choose pins that are usable as UART pins on the particular board. On ESP32-C3 boards, GPIO 20 and 21 are common choices; they are examples, not a universal pin assignment.

## Installation

### PlatformIO

```ini
lib_deps =
    https://github.com/Ziege-One/CRSF_ESP32.git
```

### Arduino IDE

Download the repository as a ZIP archive, then choose **Sketch -> Include Library -> Add .ZIP Library...**.

## Quick start: receive RC channels

```cpp
#include <Arduino.h>
#include "crsf_esp32.h"

CRSF crsf;

void setup() {
  Serial.begin(115200);
  crsf.init_crsf(&Serial1, 20, 21); // ESP32 RX, ESP32 TX
}

void loop() {
  crsf.read_packets(0); // Call frequently; 0 disables debug output.

  if (crsf.consumePacketReceived()) {
    // Channel indices are zero-based: 0 through 15.
    uint16_t throttle = crsf.get_crfs_channels(2);
    Serial.printf("Throttle: %u\\n", throttle);
  }
}
```

`get_crfs_channels()` returns the raw 11-bit CRSF value (0 to 2047). Applications must perform their own scaling, dead-band handling, and failsafe/timeout logic. This version does not expose an `isLinkUp()` API.

## API overview

### Initialisation and reception

| Method | Description |
| --- | --- |
| `init_crsf(HardwareSerial *serialPort, uint8_t rxPin, uint8_t txPin)` | Configures the CRSF UART at 420000 baud. Pass `&Serial1` and the ESP32 RX/TX pin numbers. |
| `read_packets(uint8_t debug)` | Reads available UART data, validates each frame CRC, and updates internal state. Call frequently from `loop()` or a dedicated task. `debug != 0` prints received frames. |
| `consumePacketReceived()` | Returns `true` once after a valid frame was received, then resets the flag. |
| `get_crfs_channels(uint8_t channel)` | Returns one decoded RC channel; valid indices are 0-15. |
| `get_crfs_buffer(uint8_t index)` | Returns a raw byte from the most recently accepted CRSF frame. Use only when the frame type and byte layout are known. |
| `set_crsf_channel(uint8_t channel, uint16_t value)` | Sets one of the 16 stored channel values for use with `send_rc_channels_packed()`. |

Invalid CRC frames are discarded. A serial connection alone is not proof of an active radio link; track the time of valid frames in your application if link-loss detection is required.

### Telemetry

All telemetry methods transmit a CRSF frame immediately. Send at a sensible interval rather than in every loop iteration.

| Method | Values and units |
| --- | --- |
| `send_tele_GPS(lat, lon, speed, heading, altitude, satellites)` | Latitude/longitude: degrees x 10,000,000; ground speed: km/h x 10; heading: degrees x 100; altitude: metres; satellite count: count. |
| `send_tele_Battery_Sensor(voltage, current, capacity, remaining)` | Voltage: V x 10; current: A x 10; consumed capacity: mAh; remaining: percent. |
| `send_tele_Vario(speed)` | Vertical speed: m/s x 100. |
| `send_tele_Baro_Altitude(altitude_dm, vertical_speed_cm_s)` | Altitude: decimetres; vertical speed: cm/s. |
| `send_tele_Airspeed(speed)` | Airspeed: km/h x 10. |
| `send_tele_RPM(source, {values...})` | Source ID and one to 19 RPM values. |
| `send_tele_Temp(source, {values...})` | Source ID and one to 19 temperature values in degrees C x 10. |
| `send_tele_Voltages(source, {values...})` | Source ID and one to 19 cell/sensor voltages in mV. |
| `send_tele_Attitude(pitch, roll, yaw)` | Radians x 10,000 for each axis. |

Example:

```cpp
crsf.send_tele_Battery_Sensor(120, 35, 850, 72); // 12.0 V, 3.5 A, 850 mAh, 72 %
```

### Device information and CRSF parameters

The receiver sets pending flags as it receives CRSF device and parameter requests. Check the appropriate flag, send the response, and reset write/command flags after handling them.

| Request flag | Typical response |
| --- | --- |
| `getDeviceInfoReplyPending()` | `send_device_info(name, parameterCount)` |
| `getDeviceReadReplyPending()` | Read parameter ID/chunk from buffer positions 5/6 and call a `send_param_response_CRSF_*` method. |
| `getDeviceWriteReplyPending()` | Read parameter ID/value from positions 5/6, store the new value, then call `setDeviceWriteReplyPending(false)`. |
| `getDeviceCommandReplyPending()` | Read the command frame and call `setDeviceCommandReplyPending(false)` once handled. |

Supported responses are `send_param_response_CRSF_UINT8`, `_FLOAT`, `_TEXT_SELECTION`, `_STRING`, `_FOLDER`, and `_INFO`. See `examples/FC_Menu_Parameter` for a complete working menu.

### Commands and MultiSwitch

`send_command()` sends a generic command frame. The helpers `send_command_MWSET`, `send_command_MWSET4`, `send_command_MWSET4M`, and `send_command_MWPROP` create the supported MultiSwitch command variants. `examples/Read_Comand_Set4_WM` shows how to inspect an incoming command frame.

## Examples

| Example | Purpose |
| --- | --- |
| `Read_Channels` | Decode and print all 16 RC channels. |
| `Send_Telemetry` | Send GPS and other telemetry frame types. |
| `FC_Menu_Parameter` | Provide a CRSF device and a parameter menu. |
| `Read_Comand_Set4_WM` | Read a MultiSwitch command frame. |

## Versioning and compatibility

The library version is declared in `library.properties`. Pin availability and UART routing differ by ESP32 board, so verify the chosen pins against the board documentation. The examples are written for the Arduino-ESP32 framework.

## License

This project is licensed under the [GPL-3.0 License](LICENSE).

## Contributing

Bug reports and pull requests are welcome. Please include the ESP32 board, Arduino-ESP32 version, receiver/firmware, wiring, and a minimal sketch when reporting a CRSF issue.
