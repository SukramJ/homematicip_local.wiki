Implemented
- basic ConfigFlow
- Optionflow
  - Enable virtual channels of HmIP-Devices
- Device Trigger (PRESS_XXX Events are selectable in automations)
- The Hub (CCU/Homegear) with all system variables
- Services:
  - Put paramset (Call to putParamset in the RPC XML interface)
  - Set device value (Set the value of a node)
  - Set install mode (Enable the install mode)
  - Set variable value (Set the value of a system variable)
  - Virtual key (Press a virtual key from CCU/Homegear or simulate keypress)

Missing:
- TLS can be configures, but it is untested, and i doubt it is working!

Entity Support
- Binary_Sensor
- Button (with 2021.12)
- Climate
- Cover
- Light
- Lock
- Sensor
- Number
- Select
- Switch
