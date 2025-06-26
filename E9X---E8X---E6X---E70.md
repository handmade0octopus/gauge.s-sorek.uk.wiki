# Options

### NOTE: It's always recommended to use PT-cain in junction box. It gives you few parameters available from CAN bus directly even on oldest cars and cruise control stalk operation of Gauge.S is also available.

On 03/2007+ chassis we have option to connect Gauge.S directly to OBD2 port using CAN HIGH and CAN LOW using CAN connector on Gauge.S. Device will go into sleep when ignition is off despite being connected to 12V supply permanently.


Below table presenting pins to connect to OBD2 (dedicated adapter for OBD2 incoming):
|OBD2 connector| Pin |
| --- | --- |
|Pin 4/5  |   Ground   | 
|Pin 6   |  Can High | 
|Pin 7   |  Kline | 
|Pin 14  |  Can Low |   
|Pin 16  |   12V |            

![OBD2-Connector-Pinout (1)](https://github.com/user-attachments/assets/c8128fe1-0dec-4b73-bfbd-55dadddd932d)

For pre 2007 chassis it's not that easy but there are few options, contact us on [DISCORD](https://discord.gg/HzuASUFV4S) to discuss them. In general you can try connecting to K-line of OBD2 port.

For OBD2 hookup we can only use externally wired button to control the device.

Other option is to connect Gauge.S into junction box of each of the cars, this give us control from cruise control buttons, code to add buttons needs to be added to `config.json`:
```json
        {
            "header": "Can button",
            "canId": "0x194",
            "offset": 2,
            "hidden": true,
            "noLog": true
        },
        {
            "header": "Button press",
            "unit": "b",
            "expr": "buttonPress(0, x == 0x10, x == 0x90, x == 0x04)",
            "x": "Can button", 
            "hidden": false,
            "noLog": false
        },
```

Please note some pre 2007 cars may work well with junction box too, for example some M57TU2 engines - pending testing though.

# E9X / E8X / E70
Junction box A4010a can be found behind glovebox.

![image](https://github.com/user-attachments/assets/5f30c529-2992-4ac4-ae75-1dcb8e7cc16f)


|X14271 blue connector| Pin |
| --- | --- |
|Pin 1   |  Can High | 
|Pin 2  |  Can Low |    

|X14272 black connector| Pin | Note |
| --- | --- | --- |
|Pin 1/3  |  12V | Always live, relies on sleep |
|Pin 6  | Ground |  |
|Pin 50  |  12V ignition | Recommended, uses less power |

# E60
A220 same as above, can be found behind glovebox.

|X13581 connector| Pin |
| --- | --- |
|Pin 26 | 12V ignition |
|Pin 32   |  Can High | 
|Pin 34  |  Can Low | 
|Pin 40  |  12V  | 
|Pin 42  |  Ground  | 

# E60 LCI
A16760

|X16760 connector| Pin |
| --- | --- |
|Pin 29   |  Can High | 
|Pin 30  |  Can Low | 
|Pin 33  |  12V  | 
|Pin 34  |  Ground  | 
