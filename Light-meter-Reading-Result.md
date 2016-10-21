
The light meter results are sent by the SUD as soon as the SUD is given the ["HELLOSUD"](HelloSUD) command. 
The SUD must be a seneye Reef Version. 


## Response

|  Byte   |   Code    |  
|:-------:|:---------:| 
|   0     | IsAKelvin | 
| 1 - 11  | Reserved  | 
| 12 - 15 | Kelvin    | 
| 16 - 19 |    X      |   
| 20 - 23 |    Y      |    
| 24 - 27 |   PAR     |   
| 28 - 31 |   LUX     |   
| 32      |   PUR     |
| 33 - 63 |   0       |      

#### IsAKelvin 

- 1 : Is a Kelvin
- 0 : Not a Kelvin

If it is "Not a Kelvin" then the color of the light does not fit to the Kelvin line on the [CIE colourspace](http://answers.seneye.com/en/Seneye_Products/seneye_USB_device/seneye_reef_light_meter_functions/no_kelvin_on_light_readings)

#### Kelvin

Integer; Actual numeric value of the colour temperature in Kelvin. Shows as 0 if the colour if "IsAKelvin" is 0

#### X & Y

Integers divided by 10000 to plot the X&Y position of the colour on the [CIE colourspace](http://answers.seneye.com/en/Seneye_Products/seneye_USB_device/seneye_reef_light_meter_functions/no_kelvin_on_light_readings) that shows the approximate colour of the light. This is limited to colours that are are near an actual Kelvin.

#### PAR

Direct integer value of the PAR output

#### LUX

Direct integer value of the LUX output

#### PUR

Direct percentage value of the PUR 