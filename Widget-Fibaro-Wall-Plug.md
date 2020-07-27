# Introduction
This Widget for OpenHAB's HABPanel is designed to control a [Fibaro Wall Plug](https://www.fibaro.com/en/products/wall-plug/) Thing.

![Fibaro Wall Plugs](https://i.imgur.com/veR19KQ.png)

The Fibaro Wall Plugs being Z-Wave devices, they can be discovered by OpenHAB through the [Z-Wave Bridge](https://www.openhab.org/addons/bindings/zwave). 

See [details](https://www.openhab.org/v2.3/addons/bindings/zwave/thing.html?manufacturer=fibaro&file=fgwpb121_0_0.html) here for the FGWPB-121. I didn't test this model but use the information to test my FGWP-102.

# Installation

* Copy the folder Html\vletroye into your OpenHAB's folder "html"
  * if openHAB is installed on a Synology [as I did](https://www.beatificabytes.be/install-openhab-2-on-synology): under \\SmartHome\openHAB\conf\html\vletroye\...
  * if openHAB is installed on a RPI [as I did](https://www.beatificabytes.be/install-java-8-sdk-and-openhab-2-on-raspberry-pi-desktop-for-rpi-4): under /etc/openhab2/html/vletroye/... or \\openHAB2-conf\conf\html\vletroye\...
* Import the json file Widgets\Fibaro Wall Plug\Fibaro Wall Plug.widget.json into your HabPanel's Custom Widgets

# Channels

The Widget controls the Fibaro Wall Plug Thing via its various channels (See the Paper UI screenshot below) :
* the "switch_binary" channel (named **Switch** and linked to a Switch item) to switch it on and off.
* the "sensor_power" channel (named **Sensor (power)** and linked to a Number item) to get the total power consumption.
* the "meter_kwh" channel (named **Electric meter (kWh)** and linked to a Number item) to get the current power consumption.
* the "meter_reset" channel (named **Reset the total power consumption** and linked to a Switch item) to reset the total power consumption.
* the "config_decimal_param41" channel (named **LED ring colour when device is on** and linked to a Number item) to set the color of the ring when it is switched on.
* the "config_decimal_param42" channel (named **LED ring colour when device is off** and linked to a Number item) to set the color of the ring when it is switched off.

So far, the channels "alarm_power" (**Alarm (power)**) and "meter_watts" (**Electric meter (watts)**) are not used.

![Fibaro Wall Plug in Paper UI](https://i.imgur.com/8aitmUO.png)

# How to configure it

![Fibaro Configuration](https://i.imgur.com/9fopiO5.png)

## Link with items

Basically, you must configure the Widget to link each channel mentioned above with a matching item. 

But you can also link only a Switch item with the "switch_binary" channel (via the parameter "**Fibaro Wall Plug Item**") if you use the following naming convention (assuming that the Switch item is named "WallPlug_Switch") :

* a Number item named "**WallPlug_Switch**__power_" for the "sensor_power" channel.
* a Number item named "**WallPlug_Switch**__kwh_" for the "meter_kwh" channel.
* a Switch item named "**WallPlug_Switch**__reset_" for the "meter_reset" channel.
* a Number item named "**WallPlug_Switch**__Color_On_" for the "config_decimal_param41" channel.
* a Number item named "**WallPlug_Switch**__Color_Off_" for the "config_decimal_param42" channel.

Concretely, in your items files, you would have:

```
Switch	WallPlug_Switch			"Fibaro Wall Plug"
Number	WallPlug_Switch_power		"Fibaro Wall Plug total consumption [%.1f W]"
Number	WallPlug_Switch_kwh		"Fibaro Wall Plug current consumption [%.2f Kwh]"
Switch	WallPlug_Switch_reset		"Fibaro Wall Plug Reset"
Number	WallPlug_Switch_Color_On	"Fibaro Wall Plug Color Ring On"
Number	WallPlug_Switch_Color_Off	"Fibaro Wall Plug Color Ring Off"
```
To rely on the naming convention described above, tick the option "**Use other items based on naming**". Doing so, you don't have to select items for each channel.

## Display of Widget's name vs Switch's label

By default, the Widget will use the label of the Switch item instead of its own name in its various display. To use nevertheless its name, you can untick the option "**Use Fibaro Wall Plug's label**".

By default, a name (determined by the parameter above) will be displayed on the Widget, except if you untick the option "**Display the name on the Widget**". Notice that finding the label of the Switch item can take time. In the meantime, "..." will be displayed if the option here above is not unticked.

## Confirmation when switching on/off

If you want to be prompted for a confirmation when you switch on the wall plug, tick the option "**Confirm ON**".

If you want to be prompted for a confirmation when you switch off the wall plug, tick the option "**Confirm OFF**".

## Icons

You can select which **Icon** will be displayed as a button to switch on/off the Fibaro Wall Plug and which "**Confirmation Icon**" will be used as a button to confirm you request to switch on/off if you tick the corresponding option presented above.

# Appearance

When loading, as mentioned previously, if the label of the Switch must be displayed, it could appear as "..." as long as the item has not be found. This is because the "OHService" can take time to respond to the controller of the Widget.

![Fibaro Widget Loading](https://i.imgur.com/s8rbQ91.png)

Similarly, it can take times for the controller to find the items linked to the power consumption and to the LED rings. As soon as all items are found, the Widget display an additional color circle.

![Fibaro Loaded](https://i.imgur.com/sdmdPCc.png)

* The central icon is the button to be clicked to switch on/off the Fibaro Wall Plug.
* The ring around the icon has the color of the LED Ring. It can also be black, dark grey or light grey as described later.
* The status ON/OFF of the Fibaro Wall Plug is displayed under the ring.
* The label of the switch (or the name of the Widget) is displayed above the ring.
* The top-right value is the total consumption (kwh). It is made clickable as soon as the controller as found the item to reset this value.
* The top-left value is the current consumption (w).
* The bottom-left color circle is a button which opens a popup window to interact with the LED Rings, as described later.
* The bottom-right shield is red when clicking on the central icon will prompt your for confirmation. It is black otherwise. You can click on the shield to disable/enable it, as described later.

Notice: if you didn't linked properly the Widget with a Fibaro Wall Plug, the color circle and the power consumptions won't appear.

# Behavior

## Reset the total power consumption

If and only if you properly configured the Widget with an item linked to the reset channel of the Fibaro Wall Plug, clicking on the top-right value will reset its total power consumption. This is temporarily switching on the item (it comes back to off automatically after a few seconds).

To be sure you didn't click on the top-right value by accident, the Widget will prompt you to confirm that you really want to reset the total consumption:

![Confirm a reset](https://i.imgur.com/x81ZABm.png)

## Switch the power On/Off

If you click on the central icon, the power will be switched on or off depending on the current status of the Fibaro Wall Plug.

To be sure you don't switch the power on/off by accident, if you ticked the options "Confirm ON" and/or "Confirm OFF" when configuring the Widget, you will be prompted to confirm your action:

![Confirm On/Off](https://i.imgur.com/e9kklaO.png)

## Enable/Disable the confirmations

If you click on the bottom-right shield, you can enable/disable the need to confirm when you click on the central icon.

If the shield is red (meaning that you will be prompted for a confirmation), it will become black (meaning that you won't be prompted for a confirmation anymore). This can be done for both state of the Fibaro Power Plug: On and Off.

Notice that this is not a permanent change. These options will be reset to the value that you configured if you close and reopen the HABPanel (or refresh the page).

## Play with the colors

If you click on the bottom-left color circle, you will get a modal window presenting two knobs.
They can be used to change the color displayed on the LED ring of the Fibaro Wall Plug respectively when the plug is On and Off. The values 0, 1 and 2 are used to configure to LED ring respectively to be off, to follow smoothly or by-step the power consumption. With 0, 1 and 2, the ring on the Widget will be respectively black, dark grey or light grey.

![Color Pane](https://i.imgur.com/iyS6lDS.png)

![Example with Red](https://i.imgur.com/vA5b9P5.png)

If you click on the top-left color circle in this modal window, the widget will trigger a color loop (from the color 3 to 9) on the Fibaro Wall Plug. This is useful to visually localize the plug. Pay attention to the loop by clicking once more on the color circle or by closing the modal window with the top-right "cross" button! Closing the window by clicking outside will not stop the color loop. Worst, re-opening the modal window and clicking again on the to-left color circle will trigger a second color loop in addition of the first one...