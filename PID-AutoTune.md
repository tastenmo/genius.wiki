# Sequence

Read EPROM

`M503`

Set fan to 50%

`M106 S128`

Start PID autotune for Hotend with temperature 220°C  
U1 means save to RAM

`M303 E0 S220 U1`

Start PID autotune for Bed with temperature 80°C

`M303 E-1 S80 U1`

Verify result and save to EPROM

`M500`



