
| Endpoint | Method | Description | Input/Output |
| --- | --- |--- | --- |
| /api/plugin/fpp-AdvancedThermalManagement/command | POST | Used to issue commands to the updater. See table below for additional details. | Input <table>    <tr> <td><code>{"initDevice": { "bus": "1", "address": "0x4c" }}</code></td></tr></table> Output <table> <tr> <td><code>{"Response": {"OriginalRequest":{"initDevice": {"bus": "1", "address": "0x4c"}}}, "CommandResponse":{"Success": "Initialized 1_0x4c: EMC2101 (part=22.93, rev=1)"}}</code></td></tr></table>|

## Command API commands
| Command | Description | Request | Response |
| --- | --- |--- | --- |
| detectI2CDevices | Detects all devices of known types on given I2C bus | `{"detectI2CDevices": "1"}` | `{"Response": {"OriginalRequest":{"detectI2CDevices": "1"}}, "CommandResponse":{"0x4c": "EMC2101"}}` |
| initDevice | initializes the given device address on the given bus | `{"initDevice": { "bus": "1", "address": "0x4c" }}` | `{"Response": {"OriginalRequest":{"initDevice": {"bus": "1", "address": "0x4c"}}}, "CommandResponse":{"Success": "Initialized 1_0x4c: EMC2101 (part=22.93, rev=1)"}}`|
| getTemp | Gets the current device temperature(s) in C | `{"getTemp": "1_0x4c"}` | `{"Response": {"OriginalRequest":{"getTemp": "1_0x4c"}}, "CommandResponse":{"1_0x4c": {"internal": 24, "external": 24.875}}}` |
| getFanSpeed | Gets the current fan speed in RPM | `{"getFanSpeed": "1_0x4c"}` | `{"Response": {"OriginalRequest":{"getFanSpeed": "1_0x4c"}}, "CommandResponse":{"1_0x4c": {"fan_speed": 82.4}}}` |
| setManualFanSpeed | Sets the manual fan speed in duty cycle | `{"setManualFanSpeed": {"device": "1_0x4c","duty": 50}}` | `{"Response": {"OriginalRequest":{"setManualFanSpeed": {"device": "1_0x4c", "duty": 50}}}, "CommandResponse":{"1_0x4c": {"manual_fan_speed": 50}}}` |