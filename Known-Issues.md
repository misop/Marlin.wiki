* the Picopusle control parameters are processed before the printing in continuous mode is finished. This can lead to a premature change in parameters. _should look into Marlin to see why_
* Sometimes double dotting in dot mode
* only in Pronterface UI the new commands have to be prefixed with an @ otherwise they are blocked by a child safety feature
* Arduino compiler does not like iterating through a char* string until NULL, likely can be fixed by recasting to unsigned byte.