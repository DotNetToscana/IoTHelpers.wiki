In this example, we'll see how to connect a push button to the Raspberry Pi 2 and use it to turn on a led with the **IoTHelpers** library.

## Hardware setup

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

Then, take the Multicolor Led:

![](https://marcominerva.blob.core.windows.net/photos/MulticolorLed.png)

| Module   | Raspberry Pi |
|----------|--------------|
| GND      | GND          |
| RED      | GPIO         |
| GREEN    | GPIO         |
| BLU      | GPIO         |

So, the connections to the module should be like the following:

![](https://marcominerva.blob.core.windows.net/photos/MulticolorLed_Connection.png)

And, on the breadboard connect RED pin to GPIO18, GREEN pin to GPIO23 and BLUE pin to GPIO24:

![](https://marcominerva.blob.core.windows.net/photos/MulticolorLed_Breadboard.png)

The Multicolor Led is based on the the [[SwitchGpioModule|The SwitchGpioModule class]] class.

## Software setup

Let's create a new blank Universal Windows Application with Visual Studio 2015 RC and add a reference to the **Windows 10 IoT Extension SDK**:

![](https://marcominerva.blob.core.windows.net/photos/Windows10IoTExtension.png)

The, add the **IoTHelpers** library using NuGet:

![](https://marcominerva.blob.core.windows.net/photos/IoTHelpers_NuGet.png)

Now we can finally write the code to interact with the modules. As the **IoTHelpers** library manages all the low-level details of the implementation, we just need to use the classes it provides:

`private MulticolorLed led;`

`private PushButton button;`

For each of them, we need to specify the pins at which they are connected. So, let's write the following code in the _MainPage.xaml.cs_ constructor: 

`led = new MulticolorLed(redPinNumber: 18, greenPinNumber: 23, bluePinNumber: 24);`

`button = new PushButton(pinNumber: 27, type: ButtonType.PullDown);`

The library provides an high-level way to interact with modules. For example, to turn on the red pin of the **MulticolorLed**, we can simply use the following command:

`led.Red = true;`

Similarly, the **PushButton** class exposes a **Click** event that is raised when the user press the button. So, to alternately turn on or off the red led, we need to add the following line of code after the initialization of the **PushButton**:

`button.Click += (s, e) => led.Red = !led.Red;`

And that's all. We are ready to deploy the app to the Rapsberry Pi 2. Be sure that:

* The **Target Platform** is set to _ARM_;
* The **Target device** is _Remote Machine_;
* The **Remote machine** matches the Raspberry Pi 2 IP address;
* The **Use authentication** checkbox is deselected.

![](https://marcominerva.blob.core.windows.net/photos/Windows10IoT_Deploy.png)