This section of the wiki documents the changes needed in Marlin to use a secondary serial connection to communicate with Picopulse and the rationale behind them.

### parser.h

The default marlin g-code parser only allows interpreting the parameters from g-code commands as numbers. However, the original string is still accessible and parsed into a string array that can be accessed through the internal *value_ptr. As a **dirty hack** this variable was made public so we can freely pass the parameters from g-code to Picopulse.

### parser.cpp

The default parser rejects all command letters except G, M, and T. The limit case was adjusted to allow usage of R as a valid g-code command.

### HardwareSerial0.cpp

A copy of the same file from the core Arduino library. In order to use SerialX, X=[1,3] we need to include the core library HardwareSerial.h. However, Marlin is handling serial communication over the 0 port in its own way and the library would interfere. For that reason, we copy the file into Marlin (so it takes precedence at build time) and comment out all ifdefs containing ISR reference. Now the core library will not interfere with Marlins communication.

### Marlin_main.cpp

This is the main edited file we did the following changes:
* included HardwareSerial.h
* modified gcode_M42 to be able to set even for printing heads
* added new function to handle communication with Picopulse
* added new g-code commands R1-R32 to implement Picopulse communication protocol, for more details please see the [documentation](https://github.com/misop/Marlin/wiki/Picopulse-Documentation)