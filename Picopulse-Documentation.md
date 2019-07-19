# Picopulse Documentation

Based on our implementation of new g-code command R to handle Picopulse settings and the official [Picotouch Documentation](http://www.nordson.com/-/media/Files/Nordson/efd/Products/Manuals/Jetting-Systems/Nordson_EFD_PICO_Touch_Operating_Manual.pdf?la=en).

### R1 Px
**command:** drv1

**Description:** Sets the valve mode (MODE)

**Command Format:** x=1–5 Where x equals:
* 1drv1 Sets MODE to Timed
* 2drv1 Sets MODE to Purge
* 3drv1 Sets MODE to Continuous
* 5drv1 Reads the current mode

***
### R2 Pxxxxx
**command:** dcn1

**Description:** Sets the valve dispense count (COUNT)

**Command Format:** xxxxxdcn1 where x = > 00001–65535 counts (DCNT)

***
### R3 Pxxxx.xx
**command:** ont1

**Description:** Sets the valve ON time (PULSE)

**Command Format:** xxxx.xxont1 Where xxxx.xx = ON time in ms **NOTE:** Time is entered as an ON / OFF time where ON = PULSE and Cycle = ON + OFF. ON and OFF times should be adjusted together to preserve the Cycle time setting.

***
### R4 xxxx.xx
**command:** oft1

**Description:** Sets the valve OFF time (CYCLE) (Where OFF time + ON Time = CYCLE)

**Command Format:** xxxx.xxoft1 Where xxxx.xx = OFF time in ms. **NOTE:** Time is entered as an ON / OFF time where ON = PULSE and Cycle = ON + OFF. ON and OFF times should be adjusted together to preserve the Cycle time setting.

***
### R5
**command:** rdr1

**Description:** Returns the valve status

**Command Format:** rdr1

***
### R6 Px
**command:** cycl

**Description:** Cycles the valve (mimics the CYCLE icon on the touchscreen)

**Command Format:**
* 0cycl Cycle OFF 
* 1cycl Cycle ON
* **NOTE:** Each Cycle ON command must be followed by a Cycle OFF command.

***
### R7 Px
**command:** dpwr

**Description:** Sets the valve power control

**Command Format:** 
* 0dpwr Valve power OFF
* 1dpwr Valve power ON

***
### R8 Pxxx
**command:** plok

**Description:** Sets the duration of the PULSE OK TIME I/O pin output

**Command Format:** xxxplok, Where xxx = PULSE OK TIME in ms

***
### R9 
**command:** drvo

**Description:** Sets the driver configuration at power up to ON

**Command Format:** drvo

***
### R10
**command:** drvf

**Description:** Sets the driver configuration at power up to OFF (default)

**Command Format:** drvf

***
### R11 Oxxxx.xx Cyyyy.yy Pzzzzz
**command:** sdr1

**Description:** Sets OPEN, CLOSE, and COUNT in one command

**Command Format:** xxxx.xx,yyyy.yy,zzzzzsdr1 Where xxxx.xx is the OPEN time (in ms) Where yyyy.yy is the CLOSE time (in ms) Where zzzzz is COUNT

**Note:** currently not implemented!

***
### R12 Px
**command:** chtr

**Description:** Sets the heater mode

**Command Format:** xchtr Where x equals:
* 0chtr Disables the corresponding channel
* 1chtr Enables the corresponding channel
* 2chtr Reads back the status (enabled / disabled) of the corresponding channel
* 3chtr Sets the heater mode to remote

***
### R13 Pxxx.x
**command:** stmp

**Description:** Sets the heater temperature setpoint

**Command Format:** xxx.xstmp Where xxx.x = temperature setting in degrees C **NOTE:** Temperature must be entered in °C.

***
### R14
**command:** rhtr

**Description:** Returns the heater status

**Command Format:** rhtr

***
### R15 Pxx.x
**command:** trng

**Description:** Sets the adjustable temperature range limit for I/O 1 pin 5 (Status of Temperature)

**Command Format:** xx.xtrnge Where xx.x = temperature range limit for pin 5 (0.5–12.0° C) **NOTES:**
* Default is 6° C.
* Temperature must be entered in °C.

***
### R16
**command:** rrng

**Description:** Reads the adjustable temperature range limit for I/O 1 pin 5 (Status of Temperature)

**Command Format:** rrng

***
### R17 Px
**command:** rzpr

**Description:** Sets the close (rise) profile of the valve

**Command Format:** Xrzpr Where X = selections 1–6

***
### R18 Px
**command:** flpr

**Description:** Sets the open (fall) profile of the valve

**Command Format:** Xflpr Where X = selections 1–6

***
### R19 Pxxx
**command:** strk

**Description:** Sets the stroke of the valve

**Command Format:** xstrk Where xxx = stroke adjustment in volts **NOTE:**
* Only valid in Ramp mode.
* have to use 3 values for stroke
* value set as percentage




**command:** 

**Description:** 

**Command Format:** 