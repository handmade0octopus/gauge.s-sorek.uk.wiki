Each parameter can be configured in few ways, I will focus on what every parameter can be configured to and then explain various configuration options and examples.

Always refer to [basic configurations](https://github.com/handmade0octopus/gauge.s-sorek.uk/tree/master/definitions) provided with Gauge.S.

## Basics
Let's first take a look at some basic things, each parameter is enclosed in ``{}`` brackets and separated, this is what is displayed on the screen and each "header" needs to be unique.

```json
{
	"header": "Coolant Temp", // needs to be unique name!
	"alias": "Coolant", // you can name it anyway you want, this is short name that will be displayed
	"unit": "°C", // unit of the parameter
	"dec": 1, // how many decimal numbers you want to see displayed/logged on each parameter, default is 2
	"max": 110, // min and max are used to set constant scale of graph used to display the data, if not defined, Gauge.S will adjust this scaling dynamically
	"min": -10,
	"hidden": false, // you can hide your parameter from being displayed but it sill will be logged
	"noLog": false, // you can make parameter to not be loggable,
	"resetTime": 0, // you can set how often min/max values displayed are resetted, to make them reset only manually you just need to put in value 0, default is 5s
	"flashPoint": 120, // you can set your device to flash if value reported is exceeded in this case when its over 120, you can set it for RPM as shift lights or just warn you on some parameters
	"autoLogPoint": 80, // log will automatically start after value is exceeded (in this case when car warms up above 80°C)
},
```

These are basics things you can configure your parameters with, in it's basic form each parameter just needs only one thing to be displayed and that is ``"header"``.

But where do we get data to display from?

## Data acquisition

### K-line parameters
K-line parameters are most commonly used with stock ECUs, usually they use default DS2 protocol or KWP (in case for example ME7.2).

First you need to set proper ``"address"`` in main config - this will be the address that is repeatedly sent as quick as possible (depending on ECU from 8 Hz to even 25 Hz), then you set ``"offset"`` and byte ``"length"`` you will get right byte from the response, then you can use simple ``MUL*x + ADD`` formula with usage of ``"mul"`` and ``"add"`` where ``x`` is the byte we extract from the response.

```json
"address": ["0x12", "0x05", "0x0B", "0xB0", "0xAC"],
"ecuparam": [
		{
			"header": "Coolant Temp",
			"unit": "°C",
			"offset": 16, // as you see byte we are after is at position 16
"length": 1, // parameter is 1 byte wide
			"mul": 0.75, // in this example 
			"add": -48
		},
]
```

### Telegram
Telegram is special DS2 mode found and made available to the public by great tuner [ba114](https://github.com/ba114)

In telegram mode you repeat the same query to get telegram back but you need to set up parameter address, rest is handled by Gauge.S firmware.

```json
{
	"header": "Coolant Temp",
	"unit": "°C",
	"address": "0x000000DA5A" // here is address parameter, you can find more parameters in RomRaider or TunerPro definitions
	"mul": 0.747,
	"add": -48
},
```
As you see we skipped ``"offset"`` and ``"length"`` because it's calculated automatically from ``"address"``

### CAN
CAN bus is available and is very easy to use. Most of same rules apply to CAN as to the others, instead of ``"address"`` in parameter or main config you need to specify ``"canSpeed"`` and ``"canId"`` frame - note, you can use normal decimal number without ``""`` or with them to input HEX number eg. ``canId: "0x1FF"``.


Here is example how to get RPM data from KData/Megasquirt ECU.
```json
{
	"header": "Engine Speed",
	"unit": "RPM",
	"canId": 1520,
	"offset": 6,
	"length": 2,
	"max": 7000,
	"dec": 0
},
```

## Predefined parameters

Some parameters are pre defined and can be found and accessed.

Some can be only accessed when specific peripheral is connected, for example ``"gps": true`` needs to be set for GPS external module to be used.

Accelerometer once connected (provided it's I2C ADXL345) will be shown automatically.

| Parameter name | Description |
| ----------- | ----------- |
| Accel X | Acceleration in G |
| Accel Y | Acceleration in G |
| Accel Z | Acceleration in G |
| GPS Speed | Rerutns KPH; needs ``"gps": on`` |
| GPS North | Returns degrees to north; needs ``"gps": on`` |
| GPS Altitude | Meters over sea level; needs ``"gps": on`` |
| GPS Latitude | Latitude 6 decimals XX.XXXXXX; needs ``"gps": on`` |
| GPS Longitude | Longitude 6 decimals XX.XXXXXX; needs ``"gps": on`` |

Acceleration is reset to 0 offset at the beginning of Gauge.S starts.

# Expressions
Expressions are special math functions that let you calculate data in more complicated way.

Example below shows how to calculate fuel usage in litres per hour based off Engine Speed and Fuel Injector time in milliseconds.

```json
{
	"header": "Fuel usage",
	"unit": "l/h",
	"expr": "(x/60)*(y/1000)*(250/16.6667)*3", // Change 328i 250cc/min to 180cc/min for green injectors 320i/323i/325i, 280cc for 330i
	"x": "Engine Speed",
	"y": "Fuel Inj"
},```

You can use up to three parameters ``"x", "y", "z"`` this way, remember they need to match names on other parameters ``"header"`` name.


### Boolean & bitwise logic
You can use boolean operators such as ``||, &&, ==, >, >=, <, <=`` o bitwise logic operators ``|, &, >>, <<, ^`` to get parameters to act in certain way. For example the one below will flash screen with warning when we exceed 3000 RPM when engine is colder than 80°C.

```json
{
  "header": "Is car cold",
  "unit": "bool",
  "expr": "((x>3000)&&(y<80))",
  "x": "Engine Speed",
  "y": "Coolant Temp",
  "hidden": true,
  "noLog": true,
  "flashPoint": 1
}
```


## Functions
We can use ``functions()`` with different names inside expressions which allows us to basically program our device on higher level. This is basics of functional programming and more and more functions will be added in future.

### 