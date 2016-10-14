# Reading Request
To request a reading, this command needs to sent.
The results will be sent to the host once the operation has be completed.

## Request

Report 0x00
|  Byte   |   Code    |   HEX     |
|---------|:---------:|:---------:|
|   0     |     R     |   0x72    |
|   1     |     E     |   0x65    |
|   2     |     A     |   0x61    |
|   3     |     D     |   0x64    |
|   4     |     I     |   0x69    |
|   5     |     N     |   0x6E    |
|   6     |     G     |   0x67    |
|   7-63  |           |   0x00    |


## Response

|  Byte   |   Code    |  Description |
|---------|:---------:|-----:|
|   0     |           | 0x88 |
|   1     | **CMD**   | 0x02 |
|   2     | **ACK**   | bool |
|   3-63  | ...       | 0x00 |

#### ACK
- **True**:
    Reading request successfully added to queue
- **False**:
    The device is busy, retry  



