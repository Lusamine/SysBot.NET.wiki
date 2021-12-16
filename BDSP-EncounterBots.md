Random encountering is silly when RNG abuse exists, so these bots will be tools to facilitate that. I don't write the guides for RNG abuse and what I'm doing is probably not The Official Method, so I leave that up to you to figure out.

## TID RNG Bot (EncBotTIDBS)  
This bot resets the game and checks the game's main RNG for a desired TID, then advances for it. You should have no save data and start it on the language selection screen when you first launch the game.

Once a match is found, the bot will advance until it is within 15 frames of the target TID, then minimize the game by clicking HOME. You can then perform the remaining advances and select your character to complete the TID RNG yourself.

It assumes that you want the first language on the screen. If this isn't true, edit the keypresses before compiling.

![image](https://user-images.githubusercontent.com/30205550/146030529-43dda781-f926-4fe2-9dce-a239c158524c.png)

### Settings  
- **EncounterRNGBS > MaxTIDAdvances**: Set how far you want the bot to search for a TID. It takes about 2.5 hours for 10000 advances.
- **StopConditions > TargetTIDBS**: List of TIDs to look for separated by commas. Use the full 6-digit TID, e.g. `010101, 000666, 987354`.

## CopySeed Bot (EncBotCopySeedBS)  
Tool for the lazy. Clicking Start copies the global RNG state to clipboard and outputs it in the log.

Attaching controllers clicks A, so if your game is minimized, hover over a different game to avoid resuming.

- 128-bit output is directly from RAM.
- 64-bit output is in the order s0, s1. It is directly read from RAM.
- 64-bit PokeFinder is in the order s0-s1, s2-s3 using the CaptureSight seeds. It is used specifically by PokeFinder.
- 32-bit output is in the order s0, s1, s2, s3, same as CaptureSight output.

### Settings  
- **EncounterRNGBS > CopySeedMode**: Changes the output to be one 128-bit value, two 64-bit values, or four 32-bit values.

## ZoneID Printer Bot (EncBotZoneIDBS)  
Used for research. Prints the character's current zoneID continuously.