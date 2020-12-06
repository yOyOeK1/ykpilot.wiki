So plan is to take over control off all screens :)
For that hardware hardware hardware. Easy thing is to by phone, tablet, laptop. So screen is there, ups in phones and tablets gps and IMU.
To drive boat you need to move tiler if there is any speed to take over control. 
I have tiler and Windvane. Windvane have actuator instead of a wind in air. 

PHONE

  ( WIFI )

nodeMCU   ( wire software 115200 uart ) ardiuno uno 8x adc, 2 8 bit i/o 

  ( wire )

RELAYS

  ( wire )

ACTUATOR

  ( metal pin )

WINDVANE

  ( lines )

TILER

As you can see it's a lot of links but ! Actuator is on holiday drivind windvane low electric energy consumtion.
Phone is a brain it have a magnetic field sensor and sometimes gyroscope. GOT!
Relays it's a ready board for arduino optically isolated GOT but on a fly side it's a relay set of minimum 2 or 4 to use at the end 3 for (+) (-) (clutch). They will stop work. But standard relay is rayted for 5M cycles is low loads. It's ~ 4 days of constant saylind. yyy 
TODO - Instead of relays controller with revers capability (PWM?)

For nodeMCU
there is a small thing :)
It's running python interpreter so the code for it is in python.
Pathing a mod on top of micropython firmware for esp8266 it's now working with software serial. C implementation with clock
it's running at 115200 baud :) nice !
bin file is in esp8266/firmware_modSoftUart  
Used path for firmware came from https://github.com/ashareye/softuart

good commands:
esptool.py --port /dev/ttyUSB0 erase_flash
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 ../firmware.bin
mpfshell -o ttyUSB0 -c "put boot.py"
picocom /dev/ttyUSB0 -b115200


This setup is giving as a nice power !! ardiuno uno 8x adc, 2 8 bit i/o
for now I have a plan to connect ardiuno to seatalk to get data from my depth sounder.
esp8266 will by a router arduino converter seatalk 9bit to software uart to esp. 

ardiuno is taking over off adc. [ battery voltage, oil pressure, water temperature, ruder sensor, ...]
i/o [ bilgpump sensor, nmea, seatalk ( 200kOhm, 72kOhm ), .... ]

Windvane and tiler
so it's my setup but. Wile rotating thenge black or grey autohelm or raymarine any thing what can spean steering wheal. Other contraptions ...
Hydraulic setups
TODO - feedback for tiler position and yy power consumption, end stops (simple)


## Story:
![](https://github.com/yOyOeK1/ykpilot/blob/KivyMD/hardware/01%20-%20esp8266%20gets%20software%20uart%20message.png)
![](https://github.com/yOyOeK1/ykpilot/blob/KivyMD/hardware/02%20-%20arduino%20gets%20softuart%20message.png)
![](https://github.com/yOyOeK1/ykpilot/blob/KivyMD/hardware/03%20-%20current%20connection%20settup.jpg)
