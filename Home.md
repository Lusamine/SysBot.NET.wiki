# Moar EncounterBots  
Working Proof-of-Concept for extra bots that shiny hunt or mark hunt for specific encounters in game.

See the branch [here](https://github.com/Lusamine/SysBot.NET/tree/moarencounterbots).

Everything on the official SysBot.NET wiki about [Encounter Bot](https://github.com/kwsch/SysBot.NET/wiki/Encounter-Bot) applies.

Every millisecond counts. If you find a way to make any of these routines faster without breaking everything else, feel free to let me know.

If you are using any bot that goes into battle/camp and your party Pokémon have high friendship, your lead Pokémon is shiny with a loud ability, or you have animations on for some godforsaken reason, you are going to be slow and the bot will probably fumble and fail. **This is called a self-inflicted wound.** Handle these issues before trying to run the bot.

## Reset Bot  
These are all routines that rely on resetting the game. Since the game is closed and reopened, you will need the latest version of ldn_mitm.

### Common Routines  
- **Gift**: Any encounter where an NPC gives you a Pokémon or trades you a Pokémon. This checks for Box 1, Slot 1 to change, so if you are trading, put the Pokémon you want to trade in that slot, and if you are receiving a gift, leave it empty. You must have a full party and settings configured to automatically send Pokémon to box.
- **Reset**: Presses A until a wild encounter. Use this for any Regi not named Regigigas, tree encounters, "strong spawns" (look up how to despawn and date skip), or that Impidimp in Glimwood Tangle.
- **Regigigas**: Reset mode but for Regigigas only.
- **Eternatus**: Same as on the official wiki.

### Unusual Routines
- **MotostokeGym**: For the three scripted encounters in the Motostoke Gym challenge. Presses UP, then checks the encounter. Obviously, you need to save below the Pokémon.
- **Eldegoss**: For the Route 5 Eldegoss encounter. Walks right and then waits for Eldegoss to float into you.
![eldegossposition](https://user-images.githubusercontent.com/30205550/117444804-9256fd00-aeff-11eb-8f94-61f15ff15657.png)    
Best location to stand is just to the left of the 3rd post from the right below the line in the road while on the bike.  


## Camping Bot  
This is for the Swords of Justice (not Keldeo), Spiritomb, and the Galarian birds (Moltres/Articuno) which respawn upon entering and leaving camp. Galarian Birds are not guaranteed respawn, so if you fail to enter battle, the bot will reset the game. See this [demonstration video](https://twitter.com/Sibuna_Switch/status/1320743068832833536) for this method. You'll also need ldn_mitm for this if you give it any chance to reboot your game.

### General Setup
- You need to despawn the Pokémon of interest and save on top of the spawn.
    - Ideal camping spot for Galarian Articuno is [here](https://twitter.com/Sibuna_Switch/status/1375973653582639106).
    - Ideal camping spot for Galarian Moltres is [here](https://twitter.com/Sibuna_Switch/status/1326256818050502661). You don't need to be on top of the spawn in this case.
    - Some people have camped Galarian Zapdos very, very carefully. [This](https://twitter.com/Sibuna_Switch/status/1360444834046218245) might work, but it's very finicky.
- Move the Camp button to the first button in your X menu. Buttons can be swapped by pressing Y.

## Tea Smasher  
Based on the mechanic where [SWSH stores the species/form of the last KO'd Pokémon](https://twitter.com/Sibuna_Switch/status/1409672887028490240) and has an increased rate of spawning a new one on the next spawn. Refer to [this post](https://twitter.com/Sibuna_Switch/status/1409688997790507011) about the hunting method we are using. This bot will continue to KO Sinistea-1 until something else spawns, which triggers a game reset. This means you need ldn_mitm.

### General Setup  
- You must find an Authentic Sinistea and save beside it. This bot is configured for this location specifically:  
![image](https://user-images.githubusercontent.com/30205550/123964768-6abd6780-d979-11eb-95c8-6d5c7b1e6b94.png)
- Each loop should look like [this video](https://imgur.com/lGLHihi). Reposition until you get this motion each time.
- Your first Pokémon's first move should be strong enough to KO Sinistea. Don't forget that Sinistea knows Memento here.
- Don't walk around with your Pokémon in the Crown Tundra. This disrupts last spawn detection.
- Spraying a Max Repel can eliminate hidden Pokémon interference. This method doesn't work on hidden Pokémon, but one of them spawning can use up the stored bonus regardless.
- If you get attacked by Nidoran, it's worth despawning them and letting something more docile spawn.
- If Sinistea is reported as the Pokémon that is found when a streak breaks, it is phony. Note that the code checks both species and form.

## Fishing Bot  
Fishes for a Pokémon at any ripple in the water. All you need to do is stand within range. Detection may be inaccurate in some locations, so please report if you encounter issues!

It would be trivial to convert this into a chain fishing bot that KO's every Pokémon, but I guarantee you the results are not worth it.


# Additional Features
Some bonus features not in the official bot include:
- **Unwanted Marks**: You can specify marks to ignore under Stop Conditions. This should be a case-sensitive list of Mark names separated by commas like `Fishing Mark, Uncommon Mark, Dawn Mark`. Restart the program after adding your settings.
- **Report Marks**: Encounter reporting has been slightly modified to output the Mark a Pokémon has.