# Documentation


## KiezboxCore Hardware description

Different sensors for monitoring and data acquisition are connected to the Heltec Wireless Stick Lite V.3 to monitor the Kiezbox Core on the one hand and to collect useful data on the other.

The KiezboxCore contains:

- A victron smartsolar mppt 75/15
- One LifeP04 12V, 100Ah battery
- A 130 W monocrystalline solar module
- A Banana Pi BPI-R3 router
- A Heltec Wireless Stick Lite V.3
- Board with socket for the microcontroller and as interfaces with sensors (DHT22, DS18B20, RTC DS3231, Victron)


### Monitoring
As the Kiezbox Core is located outdoors, it is important to monitor the temperature and relative humidity inside the Kiezbox Core. This is realized with the AM3202 / DHT22 sensor. The outdoor temperature is also monitored with the DS18B20. As the Kiezbox Core is intended to work autonomously, it is also important to know the battery status. For this purpose, the Victron MPPT 75/15 is used to monitor the power of the solar module, the battery status, etc., and read out via the serial interface.

### Sensors
You can find out how the sensors are connected to the ESP32 and whether resistors or similar additional equipment may be required at [here](https://github.com/technologiestiftung/kiezbox2-PCB)

#### AM2302 / DHT22
The AM2302 is used here to monitor the temperature and humidity in the Kiezbox Core.

The following Arduino libraries are required:
- DHT sensor library
- Adafruit Unified Sensor Lib

#### DS18B20
The DS19820 has the task of measuring the outside temperature

The following Arduino libraries are required:
- OneWire
- DallasTemperature

#### Victron MPPT 75/15
The Victron charge controller is responsible for ensuring that the solar panel's power matches the battery. In addition, various parameters such as battery voltage, consumption of the connected loads, etc. are transmitted via the serial interface

The following Arduino libraries are required:
- HardwareSerial

#### RTC DS3231
The real-time clock is useful to provide the local data with a time. It is cheap and you can use it with a battery so that even if the ESP32 has lost power, the time is not lost.

Just so you know, the RTC used here is intended for use with a LIR2032 battery. If you want to use a CR2032 battery, as in our case, then a resistor must be removed. This is the resistor next to the diode above the SCL pin. The SCL pin, where there are only the following four pins, SCL, SDA, VCC, and GND. These are intended for connecting further components.

The following Arduino libraries are required:
- RTClib
- Adafruit BusIO

### Other functions:

#### Bananapi_switch
As the BananaPi is only in operation in the event of a crisis, it can be controlled on and off by the ESP32 via a MOSFET. This is done very simply with a GPIO on and off.


## Kiezbox Sensormodul Hardware description

Different sensors for data acquisition are connected to the Heltec Wireless Stick Lite V.3 to collect data.

The Kiezbox Sensormodul contains:

- A Solar Power Management Modul für 6V~24V Solar Panel
- One LiPo 10000 mAh battery
- A 10 W, 12 V monocrystalline solar module
- A Heltec Wireless Stick Lite V.3
- Board with a socket for the microcontroller and as interfaces with sensors (BME680, SDS011, RTC DS3231, Mems microphone IM72D128V01)


### Sensors
You can find out how the sensors are connected to the ESP32 and whether resistors or similar additional equipment may be required at [here](https://github.com/technologiestiftung/kiezbox2-PCB)

#### Solar Power Management Modul 
The AM2302 is used here to monitor the temperature and humidity in the Kiezbox Core.

The following Arduino libraries are required:
- DHT sensor library
- Adafruit Unified Sensor Lib

#### BME680
The DS19820 has the task of measuring the outside temperature

The following Arduino libraries are required:
- OneWire
- DallasTemperature

####  SDS011
The DS19820 has the task of measuring the outside temperature

The following Arduino libraries are required:
- OneWire
- DallasTemperature

#### RTC DS3231
see above Kiezbox Core

#### Mems microphone
The DS19820 has the task of measuring the outside temperature


