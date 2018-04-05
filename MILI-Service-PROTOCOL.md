This page give a short explanation of the MILI service protocol.

You can see a list of all characteristics and descriptors of the service [here](https://github.com/arracso/HeartRate/wiki/Mi-Band-1S#mili-service).

# CHARACTERISTICS

Name           | Handle | UUID | Properties
---------------|:------:|:----:|---------------
DEVICE_INFO    | 0x0012 | FF01 | READ
DEVICE_NAME    | 0x0014 | FF02 | READ & WRITE
NOTIFICATION   | 0x0016 | FF03 | READ & NOTIFY
USER_INFO      | 0x0019 | FF04 | READ & WRITE
CONTROL_POINT  | 0x001b | FF05 | WRITE
REALTIME_STEPS | 0x001d | FF06 | READ & NOTIFY
ACTIVITY_DATA  | 0x0020 | FF07 | READ & NOTIFY
FIRMWARE_DATA  | 0x0023 | FF08 | WRITE WITHOUT RESPONSE
LE_PARAMS      | 0x0025 | FF09 | READ, WRITE & NOTIFY
DATE_TIME      | 0x0028 | FF0A | READ & WRITE
STATISTICS     | 0x002a | FF0B | READ & WRITE
BATTERY        | 0x002c | FF0C | READ & NOTIFY
TEST           | 0x002f | FF0D | READ & WRITE
SENSOR_DATA    | 0x0031 | FF0E | READ, WRITE & NOTIFY
PAIR           | 0x0034 | FF0F | READ & WRITE
UNKNOWN1       | 0x0036 | FF10 | NOTIFY
UNKNOWN2       | 0x0039 | FEC9 | READ

# PROTOCOL
## DEVICE_INFO





