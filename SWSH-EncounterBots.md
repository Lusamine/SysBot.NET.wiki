Working Proof-of-Concept for extra bots that shiny hunt or mark hunt for specific encounters in game.

Everything on the official SysBot.NET wiki about [Encounter Bot](https://github.com/kwsch/SysBot.NET/wiki/Encounter-Bot) applies.

If you are using any bot that goes into battle/camp and your party Pokémon have high friendship, your lead Pokémon is shiny with a loud ability, or you have animations on for some godforsaken reason, you are going to be slow and the bot will probably fumble and fail. **This is called a self-inflicted wound.** Handle these issues before trying to run the bot.

## Reset Bot (EncBotReset)  
These are all routines that rely on resetting the game. Since the game is closed and reopened, you will need the latest version of ldn_mitm.

### Routines  
- **Gift**, **Reset**, **Regigigas**, **Eternatus**, and **MotostokeGym** are now on the official Wiki.
- **Eldegoss**: For the Route 5 Eldegoss encounter. Walks right and then waits for Eldegoss to float into you.
![eldegossposition](https://user-images.githubusercontent.com/30205550/117444804-9256fd00-aeff-11eb-8f94-61f15ff15657.png)    
Best location to stand is just to the left of the 3rd post from the right below the line in the road while on the bike.  


## Camping Bot (EncBotCamp)  
This is for the Swords of Justice (not Keldeo), Spiritomb, and the Galarian birds (Moltres/Articuno) which respawn upon entering and leaving camp. Galarian Birds are not guaranteed respawn, so if you fail to enter battle, the bot will reset the game. See this [demonstration video](https://twitter.com/Sibuna_Switch/status/1320743068832833536) for this method. You'll also need ldn_mitm for this if you give it any chance to reboot your game.

### General Setup
- You need to despawn the Pokémon of interest and save on top of the spawn.
    - Ideal camping spot for Galarian Articuno is [here](https://twitter.com/Sibuna_Switch/status/1375973653582639106).
    - Ideal camping spot for Galarian Moltres is [here](https://twitter.com/Sibuna_Switch/status/1326256818050502661). You don't need to be on top of the spawn in this case.
    - Some people have camped Galarian Zapdos very, very carefully. [This](https://twitter.com/Sibuna_Switch/status/1360444834046218245) might work, but it's very finicky.
- Move the Camp button to the first button in your X menu. Buttons can be swapped by pressing Y.

## Tea Smasher (EncBotTeaSmash)  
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

## Max Lair IV Reset Bot (EncBotLairStatReset)  
This program resets the Max Lair until the legendary Pokémon's IVs match the IVs and Nature specified in StopConditions. It cannot check for shiny -- this isn't determined until the summary screen when the captured Pokémon are offered for the player to select.

The program will reset the ore penalty for quitting the game, so no ore is required.

### General Setup  
- Ensure that the current path is winnable as a solo player. The bot only resets while offline.
- Stand in front of the Scientist to start a Dynamax Adventure.

### Settings  
- **BotEncounter > EncounterSWSH > MaxLairNoteToPick**: Can be set from 1-4. Bot will scroll through the notes to start that particular adventure.
- **BotEncounter > EncounterSWSH > MaxLairRentalToPick**: Can be set from 1-3. Upon matching, the bot will select that rental and minimize the game.
- **Operation > Timings > ExtraTimeOpenRaid**: Will wait for the lobby to fully load after clicking "Don't Invite Others". Add extra time in milliseconds if you are getting RNG states that start with multiple `0`'s.

## Fishing Bot (EncBotFish)  
Fishes for a Pokémon at any ripple in the water. All you need to do is stand within range. Detection may be inaccurate in some locations, so please report if you encounter issues!

It would be trivial to convert this into a chain fishing bot that KO's every Pokémon, but I guarantee you the results are not worth it.

## CopySeed Bot (EncBotCopySeed)  
Tool for the lazy. Clicking Start copies the global RNG state to clipboard and outputs it in the log.

Attaching controllers clicks A, so if your game is minimized, hover over a different game to avoid resuming.

- 128-bit output is directly from RAM.
- 64-bit output is in the order s0, s1. It is directly read from RAM.
- 64-bit PokeFinder is in the order s0-s1, s2-s3 using the CaptureSight seeds. It is used specifically by PokeFinder.
- 32-bit output is in the order s0, s1, s2, s3, same as CaptureSight output.

### Settings  
- **Encounter > DisplaySeedMode**: Changes the output to be one 128-bit value, two 64-bit values, or four 32-bit values.

## RNG Monitor Bot (EncBotRNGMonitor)  
Watches the global RNG state and reports it in the format specified.

### Features  
- Displays total advances since the bot was started and number of advances since previous reported RNG state.
- Copies the initial RNG state to clipboard when the bot is started.
- Optionally pauses the game by clicking X if `MaxTotalAdvances` is exceeded.

If you want to pause the game's RNG advancements to look at the log, minimize it with the HOME button.

![image](https://user-images.githubusercontent.com/30205550/146487805-5a28b96c-c4ea-4093-a555-32d8cd81c0c3.png)

### Settings  
- **Encounter > DisplaySeedMode**: Changes the output to be one 128-bit value, two 64-bit values, or four 32-bit values. Does not use the PokeFinder format.
- **Encounter > MonitorRefreshRate**: Interval in milliseconds to check the global RNG state. This can be set as low as 0 for approximately 50 ms refresh rate.
- **Encounter > MaxTotalAdvances**: Maximum total advances allowed before the bot clicks HOME to pause the game.