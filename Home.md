Welcome to the Booper wiki!

## Development progress

Development is just starting! Open up an issue on this repo if you'd like to help.

Currently, we are working to reverse engineer the CAN bus protocols on the bike. You'll need a CAN to USB device like this: https://openlightlabs.com/products/canable-pro-1-1-isolated-usb-to-can-adapter

## Prototype Setups

### Prototype 1 - Arduino / MCP2515

Hardware:
* Arduino Uno R3 ([Amazon](https://www.amazon.com/SunFounder-Board-Arduino-ATMEGA328P-ATMEGA16U2/dp/B08353DL5P))
* MCP2515 ([Amazon](https://www.amazon.com/dp/B07J9KZ4L4))

IDE:
* Arduino Web Editor ([link](https://create.arduino.cc/editor))
* Library: [arduino-mcp2515](https://github.com/blopker/candu/blob/main/arduino-mcp2515-master.zip)
* Library: [arduino-canhacker-master_modified](https://github.com/blopker/candu/blob/main/arduino-canhacker-master_modified.zip) (modified to add the library.properties file required by Arduino Web Editor)

Data Capture tool:
* Canhacker (local copy stored [here](https://github.com/blopker/candu/blob/main/Canhacker%20v2.00.01.zip).. it's older but predictable and works with the instructions)


## Protocol notes

Reserved for notes about the CAN protocol on the bike. This will be a table of devices on the bike with their known request and responses.

<table>
  <tr>
    <th>Msg ID</th>
    <th>Bytes</th>
    <th>Per (ms)</th>
    <th>Function</th>
    <th>B1</th>
    <th>B2</th>
    <th>B3</th>
    <th>B4</th>
    <th>B5</th>
    <th>B6</th>
    <th>B7</th>
    <th>B8</th>
  </tr>

  <tr>
    <td>200</td>
    <td>8</td>
    <td></td>
    <td>Range or ODO?</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>201</td>
    <td>5</td>
    <td>100</td>
    <td>Speed, Brake, ...</td>
    <td>Speed LSB</td>
    <td>Speed MSB</td>
    <td></td>
    <td></td>
    <td>Brake (60/64)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>

</table>

## Hardware notes

What hardware should we use? Some options: Arduino with a CAN shield, or a ESP32 using TWAI if feasible.





## Software notes

Programming will likely be in C, or MicroPython if we can get it working.