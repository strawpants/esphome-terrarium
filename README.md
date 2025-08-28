# Cookie mansion (Ball Python Terrarium) ESPHOME project 
Roelof Rietbroek - August 2025
Contains ESPHOME configuration for thermal regulation of a terrarium for a Ball Python snake (aka Cookie). To work together with Home Assistant for monitoring and control.

## License:
Attribution-NonCommercial-ShareAlike 4.0 International


## Hardware
- Xiao ESP32C3 board
- Grove Shield for XIAO ESP32C3
- AHT20 temperature and humidity sensor (I2C)
- Seeed Multi-channel Relay (5V) (4x channel, I2C)
- 2 x DS18B20 temperature sensors (1 meter probes)
- 50w basking spot heat lamp
- 50 w thermal lamp
- 18w heat mat, is placed under a Pizzastone. The terrarium is OSB wood, so I didn't place the heatmap under the terrarium itself, because I guess that wouldn't be very efficient.


## Notes
- The AHT20 sensor is used to monitor the ambient temperature and humidity inside the terrarium.
- One DS18B20 sensor is used to monitor the temperature of the heating pad at the bottom of the terrarium, the other one sits at the cooler side of the terrarium in the substrate.
- The relay board is used to control the heating pad, thermal and ambient light
- The basking light switches on/off using sunrise/sunset at a Python's natural habitat location ( in this case I used Waza national park, Cameroon)
- A dedicated thermostat is used to control the heatmap (aims for 36 degrees Celsius)
- The overall ambient target temperature follows a configurable diurnal sine wave
- The overall thermostat is using the diurnal temperature target when the preset mode is 'diurnal' otherwise, it uses  a constant temperature.
- The overall thermostat switches on the heat mat thermostat and the thermal lamps as a supplementary heating action


## Struggles/Lesson's learned
* The one_wire protocol didn't recognize the DS18B20 sensors on GPIO 0,1 or 2. I now used GPIO10, I also changed the pull-up resistor to 2.2k ohm instead of the default 4.7k ohm.
* I gratefully used the code from https://github.com/KoenBreeman/ESPHome_doc_fork/tree/Seeed_Relay to get the multi relay board working. A pull request to esphome is outstanding, but for the time being I've copied the component as an external component in this repository.
* The multi-channel relay is supposed to work with 5V, but the Xiao uses 3v3 logic. Using 3v3 may work, but also potentially don't close the relay's tight enough. Therefore, I've spoiced the Xiao power supply cable to bypass the 5V/GND to the VCC/GND pin of the relay board. The SCL and SDA pins are connected to the I2C pins of the Xiao, through the Grove shield. This setup seems to works fine, I assume that the logic uses 3v3 as the relay acts as a slave device.




