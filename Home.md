# Moar EncounterBots  
Working Proof-of-Concept for a bot that checks any encounter that requires resetting the game.

See the branch [here](https://github.com/Lusamine/SysBot.NET/tree/moarencounterbots).

Everything on the official SysBot.NET wiki about [Encounter Bot](https://github.com/kwsch/SysBot.NET/wiki/Encounter-Bot) applies.

### Common Routines  
- **Gift**: Any encounter where an NPC gives you a Pokémon or trades you a Pokémon. This checks for Box 1, Slot 1 to change, so if you are trading, put the Pokémon you want to trade in that slot. You must have a full party.
- **Reset**: Presses A until a wild encounter. Use this for any Regi not named Regigigas, tree encounters, "strong spawns" (look up how to despawn and date skip), or that Impidimp in Glimwood Tangle.
- **Regigigas**: Reset mode but for Regigigas only.
- **Eternatus**: Same as on the official wiki.

### Unusual Routines
- **MotostokeGym**: For the three scripted encounters in the Motostoke Gym challenge. Presses UP, then checks the encounter. Obviously, you need to save below the Pokémon.
- **Eldegoss**: For the Route 5 Eldegoss encounter. Walks right and then waits for Eldegoss to float into you.
![2021043000505101-B8FAEF4816CAC2B76D11869B05CA7601 mp4_snapshot_00 00 827](https://user-images.githubusercontent.com/30205550/117310474-ec48bb80-ae48-11eb-8c79-b9ceb3f9bbd1.jpg)  
Best location to stand is just to the left of the 3rd post from the right while on the bike.  
