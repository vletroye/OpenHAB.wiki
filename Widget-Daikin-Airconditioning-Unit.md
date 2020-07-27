# Introduction
This Widget for OpenHAB's HABPanel is designed to control Daikin Air Conditioning Units via the module [BRP069B41](https://www.daikin.co.uk/en_gb/products/BRP069B41.html) but should also support BRP072A42, BRP072C42 or BRP15B61.

![Daikin Wifi Module And Online Controller](https://i.imgur.com/HPYDQSa.png?1)

The Daikin Wifi Module can be discovered by OpenHAB through the [Daikin Binding](https://www.openhab.org/addons/bindings/daikin/).

# Installation

* Copy the folder Html\vletroye into your OpenHAB's folder "html"
  * if openHAB is installed on a Synology [as I did](https://www.beatificabytes.be/install-openhab-2-on-synology): under \\SmartHome\openHAB\conf\html\vletroye\...
  * if openHAB is installed on a RPI [as I did](https://www.beatificabytes.be/install-java-8-sdk-and-openhab-2-on-raspberry-pi-desktop-for-rpi-4): under /etc/openhab2/html/vletroye/... or \\openHAB2-conf\conf\html\vletroye\...
* Import the json file Widgets\Daikin Airco\Daikin Airco.widget.json into your HabPanel's Custom Widgets

# Channels

The Widget controls the Daikin Thing via its various channels (See the Paper UI screenshot below) :
* the "power" channel (named **Power** and linked to a Switch item) to switch it on and off.
* the "settemp" channel (named **Set Point** and linked to a Number:Temperature item) to set/get the target temperature.
* the "indoortemp" channel (named **Indoor Temperature** and linked to a Number:Temperature item) to get the indoor temperature measured by the internal unit.
* the "outdoortemp" channel (named **Outdoor Temperature** and linked to a Number:Temperature item) to get the outdoor temperature measured by the external unit.
* the "humidity" channel (named **Indoor Humidity** and linked to a Number:Dimensionless item) - does not work with my device
* the "mode" channel (named **Mode** and linked to a String item) to set the mode Auto, Cooling, Heating, Fan or Dehumidification.
* the "homekitmode" channel (named **Homekit Mode** and linked to a String item) - not yet tested (with Alexa, google Home or HomeKit).
* the "fanspeed" channel (named **Fan** and linked to a String item) to get/set the fan speed (Auto, Silence or speed 1 to 5).
* the "fandir" channel (named **Fan Swing** and linked to a String item) to set the direction of the blades (stopped, vertical, horizontal or both)
* the "specialmode" channel (named **Special Mode** and linked to a String item) to get/set a special mode or a combination of special mode (off, air purifier, eco or powerful).
* the "specialmode-powerful" channel (named **Powerfull Mode** and linked to a Switch item) to set the special mode powerful.

![Daikin in Paper UI](https://i.imgur.com/hhtKdis.png)

# How to configure it

## Link with items

![Daikin Configuration](https://i.imgur.com/Ktst3uH.png)

Basically, you must configure the Widget to link each channel mentioned above with a matching item. 

But you can also link only the "power" channel (via the parameter "**Power Switch**") with a Switch item if you use the following naming convention (assuming that the Switch item is named "DaikinUnit") :

* a Number item named "**DaikinUnit**__SetPoint_" for the "settemp" channel.
* a Number item named "**DaikinUnit**__Mode_" for the "mode" channel.
* a Switch item named "**DaikinUnit**__HomeKitMode_" for the "homekitmode" channel.
* a Number item named "**DaikinUnit**__Fan_" for the "fanspeed" channel.
* a Number item named "**DaikinUnit**__Fan_Movement_" for the "fandir" channel.
* a Number item named "**DaikinUnit**__Humidity_" for the "humidity" channel.
* a Number item named "**DaikinUnit**__TemperatureIn_" for the "indoortemp" channel.
* a Number item named "**DaikinUnit**__TemperatureOut_" for the "outdoortemp" channel.
* a Number item named "**DaikinUnit**__PowerFulMode_" for the "specialmode_powerful" channel.
* a Number item named "**DaikinUnit**__SpecialMode_" for the "specialmode" channel.

Concretely, in your items files, you would have:

```
Switch 			DaikinOffice 			"Daikin Office Power"			<switch>
Number:Temperature 	DaikinOffice_SetPoint		"Daikin Office SetPoint"		<number>
String 			DaikinOffice_Mode		"Daikin Office Mode"			<text>
String 			DaikinOffice_HomekitMode	"Daikin Office Homekit Mode"		<text>
String 			DaikinOffice_Fan		"Daikin Office Fan"			<text>
String 			DaikinOffice_Fan_Movement	"Daikin Office Fan Movement"		<text>
Number:Dimensionless 	DaikinOffice_Humidity		"Daikin Office Humidity [%.1f]"		<number>
Number:Temperature 	DaikinOffice_TemperatureIn	"Daikin Office Indoor Temp [%.1f °C]"	<temperature>
Number:Temperature 	DaikinOffice_TemperatureOut	"Daikin Office Outdoor Temp [%.1f °C]"	<temperature>
Switch 			DaikinOffice_PowerFulMode	"Daikin Office Powerful Mode"		<switch>
String			DaikinOffice_SpecialMode	"Daikin Office Special Mode"		<text>
```

To rely on the naming convention described above, tick the option "**Use other items based on naming**". Doing so, you don't have to select items for each channel.

## Display of Widget's name vs Switch's label

![Daikin Configuration](https://i.imgur.com/K0ETWNL.png)

By default, the Widget will use its own name. To use the label of the 'Power Switch' item instead of its own name, you can tick the option "**Use Daikin Air Conditioning Unit's label**".

By default, the name determined by the parameter here above will not be displayed on the Widget, except if you tick the option "**Display the name on the Widget**". Notice that finding the label of the Switch item can take time. In the meantime, "..." will be displayed if the option here above is not unticked.

If you want to see the value of the various items displayed on the Widget, you can tick the option "Debug Info".

# Appearance

![Daikin Widget Fan Mode](https://i.imgur.com/uoPc37T.png) ![Daikin Widget Auto Mode](https://i.imgur.com/4qzDawh.png)

* The Top-Left button switch on/off the Daikin Air Conditioning Unit.
* The Knob displays the current mode and target temperature.
  * Auto is from 18°C to 30° C
  * Cooling is from 18°C to 32° C
  * Heating is from 10°C to 32° C
  * No target temperature is displayed with the standard mode Fan and Dehumidification as they are not concerned.
* The house icon and the tree icon are used to display respectively the indoor and outdoor temperatures
* The first row of 5 icons are respectively to choose the mode Auto, Cooling, Heating, Dehumidification and Fan
* The second row of icons is to set the fan speed from 1 to 5, on Silence or on Auto
* The third row of icons is to set the special mode on eco, powerful or air purification.
  * eco and air purification can be combined
  * powerful and air purification can be combined
  * eco is disabled when the standard mode Fan is selected
  * powerful will disable the second row of icons as it overwrite all speed modes.
* The last row of icons is to set the direction of the blades
