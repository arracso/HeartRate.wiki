This page contains all the services, characteristics and descriptors of the Mi Band 1S.

All UUIDs use a common pattern on BLE devices: `0000XXXX-0000-1000-8000-00805f9b34fb`

***
# MILI service
 - **UUID:** FEE0
 - **Protocol:** [Link](https://github.com/arracso/HeartRate/wiki/MILI-Service-PROTOCOL)
 - **Characteristics:**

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

 - **Descriptors**

Characteristic | Handle | UUID
---------------|:------:|:----:
NOTIFICATION   | 0x0017 | 2902
REALTIME_STEPS | 0x001e | 2902
ACTIVITY_DATA  | 0x0021 | 2902
LE_PARAMS      | 0x0026 | 2902 
BATTERY        | 0x002d | 2902
SENSOR_DATA    | 0x0032 | 2902
UNKNOWN1       | 0x0037 | 2902

*** 
# VIBRATION service
 - **UUID:** 1802
 - **Protocol:** [Link](https://github.com/arracso/HeartRate/wiki/Vibration-Service-PROTOCOL)
 - **Characteristics:**

Name           | Handle | UUID | Properties
---------------|:------:|:----:|---------------
VIBRATION      | 0x0051 | 2A06 | WRITE WITHOUT RESPONSE
      
*** 
# HEART RATE service
 - **UUID:** 180D
 - **Protocol:** [Link](https://github.com/arracso/HeartRate/wiki/Heart-Rate-Service-PROTOCOL)
 - **Characteristics:**

Name           | Handle | UUID | Properties
---------------|:------:|:----:|---------------
NOTIFICATION   | 0x004b | 2A37 | NOTIFY
CONTROL_POINT  | 0x004e | 2A39 | READ & WRITE

 - **Descriptors**

Characteristic | Handle | UUID
---------------|:------:|:----:
NOTIFICATION   | 0x004c | 2902

***
# UNKNOWN1 service
 - **UUID:** 1800
 - **Characteristics:**

Name           | Handle | UUID | Properties
---------------|:------:|:----:|---------------
UNKNOWN1       | 0x0003 | 2A00 | READ
UNKNOWN2       | 0x0005 | 2A01 | READ
UNKNOWN3       | 0x0007 | 2A02 | READ & WRITE
UNKNOWN4       | 0x0009 | 2A04 | READ

***
# UNKNOWN2 service
 - **UUID:** 1801
 - **Characteristics:**

Name           | Handle | UUID | Properties
---------------|:------:|:----:|---------------
UNKNOWN1       | 0x000e | 2A05 | READ & INDICATE

 - **Descriptors**

Characteristic | Handle | UUID
---------------|:------:|:----:
UNKNOWN1       | 0x000f | 2902

***
# UNKNOWN3 service
 - **UUID:** FEE1
 - **Characteristics:**

Name           | Handle | UUID | Properties
---------------|:------:|:----:|---------------
UNKNOWN1       | 0x003c | FEDD | WRITE
UNKNOWN2       | 0x003e | FEDE | READ
UNKNOWN3       | 0x0040 | FEDF | READ
UNKNOWN4       | 0x0042 | FED0 | WRITE
UNKNOWN5       | 0x0044 | FED1 | WRITE
UNKNOWN6       | 0x0046 | FED2 | READ
UNKNOWN7       | 0x0048 | FED3 | WRITE
