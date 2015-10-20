#Cleanflight SmartPort UART interface
I have a Frsky Receiver X4R with smart port telemetry protocol.
I found that telemetry implementation on cleanflight described here https://github.com/frank26080115/cleanflight/wiki/Using-Smart-Port requires a modification on my receiver.
Since I don't want to do that mod, I considered building an external interface between my flight controller and the receiver.
I look at this one (http://www.multiwii.com/forum/viewtopic.php?f=8&t=4507), but instead of dealing with discrete components and a small board, I build my own circuit with one IC. I used the 74HC240.

Here is the schematic:
![Schematic](https://github.com/sguarin/sguarin/blob/master/mysmartport/smart2uart.png)

The 1 wire bus is pulled down with a resistors divider on the XR series receivers. So only high levels should be written on the bus.

I added this configuration statement to get the UART configured to work with the interface.

```
set telemetry_smart_port_2wire  = 1
```

