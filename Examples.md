
# No screen for autopilot
No screen for autopilot. It's nice to have a second hand to hold a weal :P It' really nice if all is ok. But in Caribbean not so many options to start your autopilot in this case x501 without a remote screen, mdf, ..... Remote control unit is not working. Rest is fina.
It would be nice to have on/off button.
Yes

### Hardware
TODO -- add link to photo of hardware
 
### Bom list
- arduino nano, 
- usb phone charger
- 3 x resistor (100 kohm or less then 1mohm) 
- 1 x npn transistor ( I used recycled :)
- 2 x resistor ~6 ohm
- button 
- led (small red)

### Connections
- This is a seatalk to ttl
![](https://github.com/yOyOeK1/ykpilot/blob/ToqttUpdate/hardware/Schematic_Seatalk%20to%20TTL_2021-10-25.png)
- from TTL converter 
on arduino pins: SEATALK_RX: 8, SEATALK_TX: 9, BUTTON0: 2, LED0: 3

### Operation
After start making hand shake,
If button press, it send auto command to seatalk
If button press and pilot was engaged it sands stand by command 
Led on arduino indicate button status to debug, led on pin 3 is showing pilon assunt status.

On usb terminal help available:
if( msg == "?"){
-------- help ---------
? - for help
-------- develop ---------
stq - ask all devices in seatalk to identyfy theme selfs 
2st:x,y,....., - send to seatalk
    examp: 2st:a4,2,0,0,0, - query for identyfy devices in network
    examp: 2st:20,1,85,0, - speed ower water 13.3 kts
echo:x - x is what to print on serial
lamp:x - x[0...3] is what to print on serial
echoC:x - x is what to print on serial with check sum    
ping - make ping pong on uart
led:x - [1|0] led on arduino
wait - wait 5 sec with led on    
t1 - send some water temp
d1 - send some depth



so there is some play with.
Heats down for brilliant work of Thomas_Knauf in publishing pdf about seatalk communication and some information about signal processing.
2st: command is a treat :)

### source code
https://github.com/yOyOeK1/ykpilot/blob/ToqttUpdate/arduino/arduinoNanoStGateRaw1/arduinoNanoStGateRaw1.ino
ver1: f6b6812887d6e2ff9259d958deb579d63ee5fdd3

good luck Monti !

