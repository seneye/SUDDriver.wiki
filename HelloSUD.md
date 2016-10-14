To initialize the device, this command needs to be sent. 

- The front LEDs will be turned off on the SUD
- Offline data stored in the SUD is NOT sent
- If the device is a seneye Reef light meter output will begin transmitting
- A reading is NOT sent automatically

## Request

Report 0x00

|  Byte   |   Code    |   HEX     |
|---------|:---------:|:---------:|
|   0     |     H     |   0x48    |
|   1     |     E     |   0x45    |
|   2     |     L     |   0x4C    |
|   3     |     L     |   0x4C    |
|   4     |     O     |   0x4F    |
|   5     |     S     |   0x53    |
|   6     |     U     |   0x55    |
|   7     |     D     |   0x54    |
|   8-63  |    ...       |   0x00    |


## Response

|  Byte   |   Code    |  Description |
|---------|:---------:|-----:|
|   0     |           | 0x88 |
|   1     | **CMD**   | 0x01 |
|   2     | **ACK**   | bool |
|   3     | DEVICETYPE| 1-3  |
|   4-5   | VERSION   | short|
|   6-63  | ...       | 0x00 |

#### ACK
- **True**:
    Initiated correctly (You are talking to the SUD)
- **False**:
    The device need to connected to a Seneye SCA or a SWS to operate correctly   

#### DEVICE TYPE
 - 0 : Home
 - 1 : Pond
 - 3 : Reef

#### VERSION
Mayor :  Version / 10000
Minor :  (Version / 100) % 100)
Revision:  (this.Version % 100)


