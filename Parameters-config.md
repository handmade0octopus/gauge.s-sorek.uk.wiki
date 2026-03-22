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
"forceKwp": false, // lets you chose KWP protocol if your ECU requires it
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
"canSpeed": 500, // default
"ecuparam": [
    {
        "header": "Engine Speed",
        "unit": "RPM",
        "canId": 1520, // can also be "0x5F0"
        "offset": 6,
        "length": 2,
        "max": 7000,
        "dec": 0
    }
]
```

### CAN retransmission

You can set parameter that will retransmit data to a specified CAN id as per setting below:
```json
{
    "header": "Battery Voltage",
    "alias": "Battery",
    "unit": "V",
    "offset": 59,
    "mul": 0.10196078,
    "canFrame": {
      "canId": 129, // must specify canID
      "canPoints": [
        {
          "expr": "x*10000", // conversion for set X, remember any factor after . will be turncated
          "x": "Accel X",    // Specify which param to fit in
          "offset": 3,       // offset to where put data - starts at 0 up to 7 max
          "length": 3,       // length of the frame
          "reverseEndianness": false  // default true
        },
        {
          "expr": "x*100",  // You can skip the X then it will use parents name "Battery Voltage" in this example
          "offset": 0,
          "length": 2
        },
        {
          "offset": 2, // If you skip whole expression it will evaluate to just X
           // This is great example of turncation when 14.17 -> 0x0E which equals to 14 (dec)
          "mul": 100, // It is preferred to to use mul and add for simple stuff for performance reasons
          "add": 0
        }
     ]
    }
}
```

[Video showing above example.](https://streamable.com/gy38mu)

## Predefined parameters

Some parameters are pre defined and can be found and accessed.

Some can be only accessed when specific peripheral is connected, for example ``"gps": true`` needs to be set for GPS external module to be used.

Accelerometer once connected (provided it's I2C ADXL345) will be shown automatically.

| Parameter name | Description |
| ----------- | ----------- |
| Seconds | Get seconds since boot |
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

**NOTE**: From v2.0 version of FW if you do not specify X it will assume to use parameter value (after `mul` and `add`) to do calculations making it easier and saving to create extra parameters to do the job.

```json
{
  "header": "Fuel usage",
  "unit": "l/h",
  "expr": "(x/60)*(y/1000)*(250/16.6667)*3", // Change 328i 250cc/min to 180cc/min for green injectors 320i/323i/325i, 280cc for 330i
  "x": "Engine Speed",
  "y": "Fuel Inj"
}
```

You can use up to three parameters ``"x", "y", "z"`` this way, remember they need to match names on other parameters ``"header"`` name.

From version v2.20 you can use {param name} to get any value inside without having to define `x`, `y`, `z`.

## On screen warnings
Outside of classic screen flashing you can now use warnings that will display what caused the warning. Here is example:
```json
{
    "header": "Battery",
    "unit": "V",
    "expr": "{Input V}",
    "warningString": "VOLTAGE TOO DAMN HIGH!",
    "warningPoint": 15.0
}

[Our friend made great video how you can use them](https://www.instagram.com/p/DGMvYj1pMrg/) <==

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

Use ```"eventsPerSecond": 15``` to set how often to call function. From fw v2.20 you can use floating point to get slower responses than 1.

NOTE: While code for functions is outdated, I decided to leave most of them to show general idea on how you can write your own and submit for me to implement to new versions of firmware.

From version v2.20 onwards you can use `'` instead of `\"` to make functions with strings easier to work.

### clip(x, y)

Clips ``x`` value to the maximum of ``y`` while second parameter defaults to 99 - used with Economy gauge:

```json
{
  "header": "Economy",
  "unit": "l/100km",
  "expr": "clip(100*x/(y+0.1))",
//  "expr": "clip(282.481*y/100*(x+0.1))", // MPG
  "x": "Fuel usage",
  "y": "Speed" // remember to add "mul": 0.621371, to speed calculation!
}
```


### avg(parameter name, x, y)

Feature allowing us to convert l/100km and speed reading into average economy. Resets with min/max trigger.
Example:
```json
{
  "header": "Econ avg 1",
  "unit": "l/100km",
  "expr": "avg(\"Econ avg 1\",x, y)", // We point to store AVG calculations inside same parameter as declared
  "x": "Economy",
  "y": "Speed",
  "avgLen": 20.0 // This sets 20km of last gathered data
}
```


### trip(parameter name, x, y)
Stores trip data, resets with min/max trigger.

Example:
```json
{
  "header": "Trip 1",
  "unit": "km",
  "expr": "trip(\"Trip 1\",x)",
  "x": "Speed"
},
```


### delta(parameter name, x)

Returns change of x per second.

Example:
```json
{
    "header": "RPM Delta",
    "unit": "change/s",
    "expr": "delta(\"RPM Delta\", x)",
    "x": "Engine Speed",
    "eventsPerSecond": 2 // so it's only called once every 0.5 seconds
}
```



### lutTable(parameter name, x)

It takes parameter where ``lutTable`` is stored (usually same parameter) and returns it's ``"lutTable"`` value.

For [Bosch PST-F1](https://www.bosch-motorsport.com/content/downloads/Raceparts/Resources/pdf/Data%20Sheet_70496907_Pressure_Sensor_Combined_PST-F_1.pdf) using 3.3v pullup and 4700 OHM resistor.

Example:
```json
{
    "header": "Oil temperature",
    "unit": "°C",
    "expr": "lutTable(\"Oil temperature\", x)",
    "x": "Analog 4",
    "lutTable": [       // for 4700 OHM pullup                 
        { "x":    0.05306    ,    "y":    140    },
        { "x":    0.06607    ,    "y":    130    },
        { "x":    0.08284    ,    "y":    120    },
        { "x":    0.10493    ,    "y":    110    },
        { "x":    0.13426    ,    "y":    100    },
        { "x":    0.17339    ,    "y":    90    },
        { "x":    0.22594    ,    "y":    80    },
        { "x":    0.29684    ,    "y":    70    },
        { "x":    0.39251    ,    "y":    60    },
        { "x":    0.52052    ,    "y":    50    },
        { "x":    0.69177    ,    "y":    40    },
        { "x":    0.91302    ,    "y":    30    },
        { "x":    1.18953    ,    "y":    20    },
        { "x":    1.51622    ,    "y":    10    },
        { "x":    1.87423    ,    "y":    0    },
        { "x":    2.23196    ,    "y":    -10    },
        { "x":    2.55412    ,    "y":    -20    },
        { "x":    2.81477    ,    "y":    -30    },
        { "x":    3.00526    ,    "y":    -40    }
    ]                    
}
```


### setBrightness(x)

Where x is % from 0-100 of screen brightness.

Example:
```json
{
    "header": "Brightness",
    "expr": "setBrightness(lutTable(\"Brightness\", x))",
    "x": "Analog 1",
    "lutTable": [   // Used with ~6.6k resistor + at least 100uF capacitor (as it's PWM) on Analog 1 input to bring voltage down.       
        { "x": 0.2, "y": 100 }, // Note E36 uses PWM to control brightness so I recommend also using big (eg. 330uF) capacitor
        { "x": 0.3, "y":  10 },
        { "x": 3.3, "y": 100 }
    ]
}
```


### map(x, in minimum, in maximum, out minimum, out maximum)

Used to map X from in(min-max) to out(min-max)

Code:
```cpp
static float mapExpr(float x, float in_min, float in_max, float out_min, float out_max) {
  if(in_max == in_min) in_max += 0.01;
  return ((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min);
}
```

### filter(desired parameter name, y)
Returns filtered last y values from chosen parameter, up to 128. Can't be used from value that already uses avg().

Example:
```json
{
  "header": "Filter Analog",
  "unit": "V",
  "expr": "filter(\"Analog 1\", 100)" // filters last 100 values from Analog 1
}
```

### buttonPress(x)

Where x is true (1) or false (0).

Example to use CAN cruise control on E46/E39.

You can pass up to 4 buttons:
1. Acts as all-in-one button - the same as on-board or EC button.
2. Confirm/select button.
3. Right/next button.
4. Left/previous button.

```json
{
	"header": "Can button", //clutch is disengaged when value is odd (last bit)
	"canId": "0x329",
	"expr": "(x >> 5)",
	"offset": 3,
	"hidden": true,
	"noLog": true
},
{
	"header": "Cruise active",
	"canId": "0x545",
	"expr": "(x & 8)",
	"offset": 0,
	"hidden": true,
	"noLog": true
},
{
	"header": "Button press",
	"unit": "b",
	"expr": "buttonPress(0, (x == 2) && !y, (x == 1) && !y, (x == 3) && !y)", //use all buttons on steering wheel
	"x": "Can button", // if != 0 then button is active
	"y": "Cruise active",
	"hidden": true,
	"noLog": true
},
```
### setPwm(x)
Set PWM on EA pin of the device.

```json
"expr": "setPwm(x)"
```

### setPwms(channel, value, frequency)
Channel 0 is pin EA, channel 1 is pin EE.

```json
"expr": "setPwms(0, x, 1000)" // range from 40 to 4000, although it's best not to change default frequency of 400 Hz
```

### pidControl(input, setpoint, pon, dir, frequency, kp, ki, kd)

Lets you control PWM output with PID controller. Returns actual PWM value.


pon - lets you change proportional or measurement or proportional on error.

dir - set to 1 to change direction of PID to reverse

frequency - best not to change from standard 400 Hz

```json
"expr": "pidControl(x, y, 1, 0, 400, 0.5, 3.0, 0.01)"
```

Use pidControl2 on V5.0 to control second output pin EE.

### delta('name', x)
Calculates delta change over 1s.

### signed(x, bit_type)
Default bit_type is 1, you can convert 2 byte or 1 byte to signed value from first value.

### sleep(bool)
You can put device to sleep manually when it goes true.

If CAN bus is constantly running, you can use wakup code in `settings.json`:
```json
{
 "config": {
    // 0x2600 is bit shift >> by 1 and looks for CAN frame 0x130
    "wakeupCode": "0x2600FFFF", // last two bytes are first and second byte of payload
    "wakeupMask": "0x2600FEFF", // In this example we are looking at single bit to check if car ignition is on
    // This way device will stay in deep sleep as long as there is no communication
    "sleepTime": 30 // default 0 - disabled, after 30s of inactivity (no button, no responses) device will go to sleep
 }
}
```

## fundata.json
### getData(name, index) setData(name, index)
There is additional file that can be sideloaded that lets you define constants and variables - it greatly increases performance and memory usage of the system.

Here is example use, although while it ~~may~~ will probably change in future, you can write your own code. Planned features for this are also printing directly to screen and using separate buttons and menu options to trigger/toggle them.

Example:

```json
// fundata.json
{
 "funData": [
  { // Lets you get 0 to 100 kph time, only updates faster times, resets on reboot
   "name": "0_100kph", 
   "values": [100, 999, 0], //normal floating point values
   "expr": [ // functions that will be done in order
       "{Speed} < 1 ? x2 = {Seconds} : 0", // x0-xN is way to addres values as in  array
       "x = ({Seconds} - x2)", // We can now use {} to address parameters; x, y, z can be used as local temporary variables
       "({Speed} > x0 && x < x1) ? x1 = x : 0" // we can set values in array also
   ]
  }
 ]
}
```

Then in `config.json` you can use this to display best time:

```json
{
  "header": "0 to 100 time",       // Display best 0-100 kph
  "expr": "getData('0_100kph', 1)" // second parameter is index of the array starting from 0
}
```
