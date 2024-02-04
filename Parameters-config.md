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

Use ```"eventsPerSecond": 15``` to set how often to call function.

### clip(x)

Clips ``x`` value to the maximum of 99 - used with Economy gauge:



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

Code:
```cpp
static float clip(float x) {    
  return x > 99 ? 99.0 : x;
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

Code:
```cpp
static float avg(const char* fun, float x, float y) {
  // Search for named parameter to store AVG data in
  DataEntry* dat = processor.getDataCstr(fun);
  if(!dat->name.equals(fun)) return 0;
  if(y == 0) return dat->average;
  
  float distance = y/(3600*dat->eventsPerSecond);
  // Using min/max reset we can trigger reset on this AVG calculations too!
  if(dat->resetAvg < dat->avgLimit-1) dat->resetAvg += distance;
  if(dat->resetAvg == 0) dat->resetAvg = 0.001;
  dat->average = (dat->average*(dat->resetAvg - distance) + distance*x)/dat->resetAvg;

  return dat->average;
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

Code:
```cpp
static float trip(const char* fun, float x) {
  DataEntry* dat = processor.getDataCstr(fun);
  if(dat == nullptr || !dat->name.equals(fun)) return 0;
  if(dat->resetAvg == 0) {
    dat->average = 0;
    dat->resetAvg += 1;
  }
  if(x != 0) {
    float distance = x/(3600*dat->eventsPerSecond);
    dat->average += distance;
  }
  return dat->average;
}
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

Code:
```cpp
static float delta(const char* fun, float x) {
  DataEntry* dat = processor.getDataCstr(fun);
  if(dat == nullptr || !dat->name.equals(fun)) return 0;
  uint32_t nowMillis = millis();
  float timeDifference = ((nowMillis - dat->resetAvg)/1000);
  float xDifference = x - dat->average;
  if(xDifference != 0 && timeDifference != 0) {
    dat->avgLimit = xDifference/timeDifference; 
    dat->average = x;
    dat->resetAvg = nowMillis;
  }
  return dat->avgLimit;
}
```


### getMillis()

Will be changed for sure, but you can get current milliseconds since first calling this parameter.

Code:
```cpp
static float getMillis() {
  static uint32_t startTime = millis();
  return millis() - startTime;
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

Code:
```cpp
static float lutTableExpr(const char* fun, float x) {
  DataEntry* dat = processor.getDataCstr(fun);
  if(dat == nullptr || !dat->name.equals(fun) || dat->lutTableSize == 0 || dat->lutTable == nullptr) return 0;

  float x1 = 0;
  float y1 = 0;
  float x2 = 0;
  float y2 = 0;
  float val = 0;
  if(x <= dat->lutTable[0]) return dat->lutTable[dat->index(0, 1)];
  else if(x >= dat->lutTable[dat->lutTableSize-1]) return dat->lutTable[dat->index(dat->lutTableSize-1, 1)];
  for(uint8_t i = 0; i < dat->lutTableSize-1; i++) {
    val = dat->lutTable[i];
    if(x > val) {
      x1 = dat->lutTable[i];
      y1 = dat->lutTable[dat->index(i, 1)];
      x2 = dat->lutTable[i+1];
      y2 = dat->lutTable[dat->index(i+1, 1)];
    }
  }

  if(x1 == x2) return y1;

  val = y1 + ((x-x1)/(x2-x1))*(y2-y1);
  return val;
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
    "lutTable": [   // Used with ~6.6k resistor on Analog 1 input to bring voltage down.       
        { "x": 0.2, "y": 100 }, // Note E36 uses PWM to control brightness so I recommend also using big (eg. 330uF) capacitor
        { "x": 0.3, "y":  10 },
        { "x": 3.3, "y": 100 }
    ]
}
```

Code:
```cpp
static float brightnessExpr(float x) {
  if(x >= 98) fadeBrightness = 255;
  else if( x <= 20) fadeBrightness = 50;
  else fadeBrightness = x*255/100;
  return x;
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
```
{
  "header": "Filter Analog",
  "unit": "V",
  "expr": "filter(\"Analog 1\", 100)" // filters last 100 values from Analog 1
}
```

Code:
```cpp
static float filter(const char* fun, float y) {    
  DataEntry* dat = processor.getDataCstr(fun);
  if(!dat->name.equals(fun) || y <= 1) return 0;
  uint8_t len = y;
  if(len >= GRAPH_LENGTH) len = GRAPH_LENGTH-1; // GRAPH_LENGTH = 128
  float avg = 0;
  for(int16_t i = 1; i < len+1; i++) {
    float val = dat->getGraphPoint(-i); // used to get previous graph points
    avg += val;
  //  log_e("Val %5.3f i %3d", val, i);
  }
  return avg/len;
}
```

## Experimental functions
### buttonPress(x)

Where x is true (1) or false (0).

Example to use CAN cruise control on E46/E39:
```json
{
      "header": "Can button",
      "canId": "0x329",
      "offset": 3
},
{
      "header": "Cruise active",
      "canId": "0x545",
      "offset": 0
},
{
      "header": "Button press",
      "unit": "b",
      "expr": "buttonPress((x & 96) && !(y & 4))",
      "x": "Can button", // if != 0 then button is active
      "y": "Cruise active"
},
```
Code:
```cpp
static float buttonPressExpr(float x) {
  uint8_t b = x < 1 && x > -1 ? 0 : 1;
  button = (button & ~BUTTON_EXPR) | ((b) & BUTTON_EXPR);
  return x;
}
```
### setPwm(x)
Set PWM on EA pin of the device.

```cpp
static float setPwm(float input) {
	static uint16_t currentPwm = 0;
	uint16_t pwm = (uint16_t) input;
	if(pwm > 250 || pwm < 10) {
		ledcDetachPin(ENC_A);
		currentPwm = 0;
		if(pwm < 10) digitalWrite(ENC_A, LOW);
		else {
			digitalWrite(ENC_A, HIGH);
			currentPwm = 255;
		}
	} else {
		if(currentPwm == 0 || currentPwm == 255) ledcAttachPin(ENC_A, PID_PWM_CHAN);
		currentPwm = pwm;
		ledcWrite(PID_PWM_CHAN, currentPwm);
	}
	return currentPwm;
}
```

### pidControl(x, setpoint, kp, ki, kd, dir)

pidControlE is alternative using P_ON_E instead P_ON_M - proportional on measurment, read [author blog to learn more](http://brettbeauregard.com/blog/2017/06/introducing-proportional-on-measurement/) <==

It sets PWM on EA chip using `setPwm` function.

Code:
```cpp
static float pidExpression(float input, float setpoint, float kp, float ki, float kd, float dir) {
	return pidExpr(input, setpoint, kp, ki, kd, dir, P_ON_M);
}

static float pidExpressionE(float input, float setpoint, float kp, float ki, float kd, float dir) {
	return pidExpr(input, setpoint, kp, ki, kd, dir, P_ON_E);
}

static float pidExpr(float input, float setpoint, float kp, float ki, float kd, float dir, int32_t pon) {
	static uint8_t pidSet = 0;
	uint32_t currentTime = millis();
	static uint32_t lastTime = currentTime;
	if(setpoint < 0.1) {
		pidOutput = 0;
	} else {
		if(true || pidSet == 0) {
			myPID.SetTunings(kp, ki, kd, pon);
			pidSet = 1;
			myPID.SetControllerDirection(dir >= 0 ? 0 : 1);
		}
		pidInput = input;
		pidSetpoint = setpoint;
		myPID.SetSampleTime(currentTime-lastTime);
		lastTime = currentTime;
		myPID.Compute();
		#if DEBUG > 6
		log_e("Input %5.2f, Setpoint %5.2f, Output %5.2f", pidInput, pidSetpoint, pidOutput);
		#endif
	}
	setPwm(pidOutput);
	return pidOutput;
}
```