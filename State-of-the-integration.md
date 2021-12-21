Implemented
- basic ConfigFlow
- Optionflow
  - Enable virtual channels of HmIP-Devices
  - Enable sensors for own system variables
- Device Trigger (PRESS_XXX Events are selectable in automations)
- Virtual Remotes can be triggered in HA automations
- The Hub (CCU/Homegear) with all system variables
- Services:
  - Put paramset (Call to putParamset in the RPC XML interface)
  - Set device value (Set the value of a node)
  - Set variable value (Set the value of a system variable)
  - ~~Virtual key (Press a virtual key from CCU/Homegear or simulate keypress)~~ Not needed. Replaced by button entities.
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
