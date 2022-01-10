Implemented
- ConfigFlow
- Optionflow
  - Enable virtual channels of HmIP-Devices
  - Enable sensors for own system variables
- Device Trigger (PRESS_XXX Events are selectable in automations)
- Virtual Remotes can be triggered in HA automations
- The Hub (CCU/Homegear) with all system variables (Option: variables can be displayed as sensors)
- Services:
  - Put paramset (Call to putParamset in the RPC XML interface)
  - Set device value (Set the value of a node)
  - Set variable value (Set the value of a system variable)
  - ~~Virtual key (Press a virtual key from CCU/Homegear or simulate keypress)~~ Not needed. Replaced by button entities.
  - Enable climate away mode by calendar (Dateformat: `2021-12-24 08:00`)
  - Enable climate away mode by duration
  - Disable climate away mode
  - Export device definition (Can be used to support integration of new devices)
  - Delete Device (Deletes a device from HA, but not from CCU)
- Supports TLS to CCU/Homegear for Json and XMLRPC


Entity Support
- Binary_Sensor
- Button
- Climate
- Cover
- Light
- Lock
- Sensor
- Number
- Select
- Switch
