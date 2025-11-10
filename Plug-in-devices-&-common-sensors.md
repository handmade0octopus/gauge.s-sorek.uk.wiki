Gauge.S is natively configured with few plug-in devices and sensors.

# Devices

All predefined devices supported by Gauge.S are [listed there](Parameters-config#predefined-parameters).

## Accelerometer
If [ADXL345 3-axis accelerometer is used](https://learn.adafruit.com/adxl345-digital-accelerometer), only need to connect I2C version SDA, SCL(clock), 3.3V and GND pins to the device. Note that v4.0 of the boards have this one included!

## GPS
Need to connect SCL to RX and EB to TX of [pretty much any GPS module](https://shop.sorek.uk/products/gps-module). Also 3.3v and GND pins to power it up. Use I2C header plug.

On V.KEL TTL module connect wires:
```
G -> GND (orange - Pin 5)
R -> SCL (red - Pin 2)
T -> EB  (yellow - Pin 4)
V -> 3v3 (white - Pin 3)
```

Set ``"gps": true`` in main config to enable it.

It can be used along ADXL345 accelerometer.

# Sensors

You can use any sensor of course, but I present here list of tested ones with ready to go commands.

## Bosch PST-F1
[Bosch PST-F1](https://webshop.swindonpowertrain.com/image/catalog/datasheets/Pressure_Sensor_Combined_PST-F_1_Datasheet_51_en_23446188555.pdf) is combined oil pressure and oil temperature sensor. It needs 5V to power the internals of pressure sensor so I used single 7805 to run it.

Also used 4.7k pullup resistor on Analog 4 to 3.3V level. Unfortunately order than v4.0 versions of Gauge.S requires removing of voltage divider resistors used on the input.

[Lut table](Parameters-config#luttableparameter-name-x) below:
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
        { "x":    0.17339    ,    "y":     90    },
        { "x":    0.22594    ,    "y":     80    },
        { "x":    0.29684    ,    "y":     70    },
        { "x":    0.39251    ,    "y":     60    },
        { "x":    0.52052    ,    "y":     50    },
        { "x":    0.69177    ,    "y":     40    },
        { "x":    0.91302    ,    "y":     30    },
        { "x":    1.18953    ,    "y":     20    },
        { "x":    1.51622    ,    "y":     10    },
        { "x":    1.87423    ,    "y":      0    },
        { "x":    2.23196    ,    "y":    -10    },
        { "x":    2.55412    ,    "y":    -20    },
        { "x":    2.81477    ,    "y":    -30    },
        { "x":    3.00526    ,    "y":    -40    }
    ]                    
},
```

Here is for 1k pullup (v4.3+):
```json
{
	"header": "Oil temp",
	"unit": "°C",
	"expr": "-6.2402*x^5 + 54.332*x^4 - 184.54*x^3 + 307.91*x^2 - 291.92*x + 190.48",
	"dec": 0,
	"x": "Analog 4",
	"flashPoint": 115
},
```

Here is oil pressure:
```json
{
        "header": "Oil pressure",
        "unit": "kPa",
        "dec": 1,
        "expr": "250*(filter(\"Analog 1\", 10)-0.5)"
//      "expr": "2.5*(filter(\"Analog 1\", 10)-0.5)" // for bar
},
```

### For V5.5+ PCB
For those PCB versions I changed pullup from EA to EE pin (12V 510 Ohm pullup) so we can use single connector to get power to and signals from Bosch sensor. For previous ones you can use same trick but you need to get EA pin from main connector. I tested it for couple of hours and sensor seems to be alright with this configuration as it uses minimal amount of current.

The right definitions are now in `3-Sensors` folder and you can [use loader](https://github.com/handmade0octopus/gauge.s-sorek.uk/wiki/Main-config#loader) to select it - everything is preconfigured.

Before you attach Bosch sensor to those pins it is recommended to first turn dip switches ON one with numbers: `2, 5 and 6`
<img width="823" height="472" alt="dipswitches" src="https://github.com/user-attachments/assets/e2743e70-52f5-45d0-9cb5-e4ce2bb480d2" />

The rest should be switched OFF (except Dip 1 as this one should be switched depending on your configuration).

Then you need to connect it according to the table to the extra connector (ANALOG2):
| Gauge.S Pin | Gauge.S Default wire colour | Pin name | Bosch Pin |
| ---         | ---    | --- | ---   |
| Pin 2       | Red    | A6  | Pin 5 |
| Pin 3       | White  | A7  | Pin 2 |
| Pin 4       | Yellow | EE  | Pin 3 |
| Pin 5       | Orange | GND | Pin 4 |