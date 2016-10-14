# Reading Reseult
To request a reading, this command needs to sent.
The results will be sent to the host once the operation has be completed.

## Response

|  Byte   |   Code    |  
|---------|:---------:| 
|   3-0   |     TS    | 
|   4     | **FLAG1** |  
|   5     | **FLAG2** |  
|   6     | reserved  | 
|   7     | reserved  |  
|   9-8   |    pH     | 
|   11-10 |    NH3    |   
|   15-12 |     T     |    
|   31-16 | reserved  |    

### TS
The unix timestamp at the moment of reading. [More info](https://en.wikipedia.org/wiki/Unix_time)

### FLAG1

|  BIT 7    |  BIT 6    |  BIT 5    |  BIT 4    |   BIT 3   |  BIT 2    |   BIT 1   |  BIT 0    |   
|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:| 
|     -     |     -     |     -     | SlideExpired | SlideNotFitted |  InWater  |     -     |     -     |

#### InWater 
The _InWater_ bit indicates if the reading was taken with the SUD summerged

#### SlideNotFitted
The  _SlideNotFitted_ reports to the host whether the slide is not fitted correctly on the back of the SUD. 

#### SlideExpired
The _SlideExpired_ reports to the host whether the 30 days usage for each slide has expired. 
If true NH3 and pH results will not avaliable. 


### FLAG2

|  BIT 7    |  BIT 6    |  BIT 5    |  BIT 4    |   BIT 3   |  BIT 2    |   BIT 1   |  BIT 0    |   
|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:| 
|     -     |     -     |     -     | IsKelvin  |   ERROR   |     -     |     -     |     -     |

#### ERROR 
The flag indicates that SUD is not able to take readings. 
This might be solved by connecting the SUD to a seneye web server (SWS) or a windows computer with the 
Seneye Connect Application (SCA) insalled. This allows the device to synchronise with the servers if needed.

#### IsKelvin 
The IsKelvin bit report if the light fit the Kelvin line on the CIE colorspace. [More info](http://go.seneye.com/bw2BZqF1)

### pH
The value of pH. It's a unsigned short. The value need to be dived by 100. 

### NH3
The value of NH3. It's a unsigned short. The value need to be dived by 1000. 

### T
The value of Temp. It's a signed integer. The value need to be dived by 1000.