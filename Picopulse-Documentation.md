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



**command:** 

**Description:** 

**Command Format:** 