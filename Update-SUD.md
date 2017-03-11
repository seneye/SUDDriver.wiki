To update the device, this command needs to be sent. 

## Request

Report 0x00

|  Byte   |   Code    |   HEX     |
|---------|:---------:|:---------:|
|   0     |     U     |   0x55    |
|   1     |     P     |   0x50    |
|   2     |     D     |   0x44    |
|   3-63  |    token  |   0xxx    |


## Response

|  Byte   |   Code    |  Description |
|---------|:---------:|-----:|
|   0     |           | 0x88 |
|   1     | **CMD**   | 0x04 |
|   2     | **ACK**   | bool |
|   3-63  | ...       | 0x00 |


