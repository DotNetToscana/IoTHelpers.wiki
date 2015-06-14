In this example, we'll see how to connect a push button to the Raspberry Pi 2 and use it to turn on a led with the **IoTHelpers** library.

The Push Button module from the [SunFounder 37 modules Sensor Kit](http://www.amazon.it/gp/product/B00P66XRNK?psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00) needs the following connections:

![](https://marcominerva.blob.core.windows.net/photos/PushButton.png)

| Module   | Raspberry Pi |
|----------|--------------|
| GND      | GND          |
| +5V      | 3.3V         |
| Signal   | GPIO         |

First of all, connect three jumper wires (male to female) to the module:

![](https://marcominerva.blob.core.windows.net/photos/PushButton_Connection.png)

Then, connect the corresponding pins on the breadboard. In particular, note that the yellow wire (signal) is connected to the GPIO 27 of the Rapsberry Pi 2:

![](https://marcominerva.blob.core.windows.net/photos/PushButton_Breadboard.png)

Then, take the Multicolor LED:

![](https://marcominerva.blob.core.windows.net/photos/MulticolorLed.png)

| Module   | Raspberry Pi |
|----------|--------------|
| GND      | GND          |
| RED      | GPIO         |
| GREEN    | GPIO         |
| BLU      | GPIO         |

So, the connections to the module should be like the following:

![](https://marcominerva.blob.core.windows.net/photos/MulticolorLed_Connection.png)
