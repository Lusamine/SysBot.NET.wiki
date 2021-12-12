## TID RNG Bot (EncBotTIDBS)  
This bot resets the game and checks the game's main RNG for a desired TID, then advances for it. You will need to have no save data and start it on the language selection screen when you first launch the game.

Once a match is found, the bot will advance until it is within 100 frames of the target TID, then minimize the game by clicking HOME.

It assumes that you want the first language on the screen. If this isn't true, edit the keypresses before compiling.

### Settings  
- **Encounter > TIDAdvancesBS**: Set how far you want the bot to search for a TID. It takes about 8 hours to advance 22000 frames.
- **StopConditions > TargetTIDBS**: List of TIDs to look for separated by commas. Use the full 6-digit TID, e.g. `010101, 000666, 987354`.