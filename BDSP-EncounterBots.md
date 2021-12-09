Everything on the official SysBot.NET wiki about [Encounter Bot](https://github.com/kwsch/SysBot.NET/wiki/Encounter-Bot) applies.

## TID RNG Bot  
This bot checks the game's main RNG for a desired TID and then advances for it. You will need to have no save data and start it on the language selection screen when you first launch the game.

Once a match is found, the bot will advance until it is within 100 frames of the target TID, then minimize the game by clicking HOME.

### Settings  
- **Encounter > BSTIDAdvances**: Set how far you want the bot to search for a TID. It takes about 8 hours to advance 22000 frames.
- **StopConditions > TargetTIDBS**: List of TIDs to look for separated by commas. Use the full 6-digit TID, e.g. `010101, 000666, 987354`.