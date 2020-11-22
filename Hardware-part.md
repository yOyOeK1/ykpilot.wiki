So plan is to take over control off all screens :)
For that hardware hardware hardware. Easy thing is to by phone, tablet, laptop. So screen is there, ups in phones and tablets gps and IMU.
To drive boat you need to move tiler if there is any speed to take over control. 
I have tiler and Windvane. Windvane have actuator instead of a wind in air. 

PHONE

  ( WIFI )

nodeMCU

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
TODO - use others pins on nodeMCU and adc. [ battery voltage, rpm's, ruder sensor, yy nmea reader, stalk, .... ]

Windvane and tiler
so it's my setup but. Wile rotating thenge black or grey autohelm or raymarine any thing what can spean steering wheal. Other contraptions ...
Hydraulic setups
TODO - feedback for tiler position and yy power consumption, end stops (simple)


