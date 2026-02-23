Eventual hub for a number of programs for searching outbreaks, distortions, landmarks, and single spawners (for legendaries).

## CopySeed Bot (EncBotCopySeedLA)  
Like the other CopySeed programs, clicking Start copies the global RNG state to clipboard and outputs it in the log.

Attaching controllers clicks A, so if your game is minimized, hover over a different game to avoid resuming.

- 128-bit output is directly from RAM.
- 64-bit output is in the order s0, s1. It is directly read from RAM.
- 64-bit PokeFinder is for BDSP PokeFinder. Don't use it here.
- 32-bit output is in the order s0, s1, s2, s3, same as usual CaptureSight output.

### Settings  
- **EncounterLA > DisplaySeedMode**: Changes the output to be one 128-bit value, two 64-bit values, or four 32-bit values.

## RNG Monitor Bot (EncBotRNGMonitorLA)  
Watches the global RNG state and reports it in the format specified.

### Features  
- Displays total advances since the bot was started and number of advances since previous reported RNG state.
- Copies the initial RNG state to clipboard when the bot is started.
- Optionally pauses the game by clicking HOME if `MaxTotalAdvances` is exceeded.

If you want to pause the game's RNG advancements to look at the log, minimize it with the HOME button.

### Settings  
- **EncounterLA > DisplaySeedMode**: Changes the output to be one 128-bit value, two 64-bit values, or four 32-bit values. Does not use the PokeFinder format.
- **EncounterLA > ResetRNGMonitorAdvances**: Resets the counter for advances to 0 when the bot is restarted.
- **EncounterLA > MonitorRefreshRate**: Interval in milliseconds to check the global RNG state. This can be set as low as 0 for approximately 50 ms refresh rate.
- **EncounterLA > MaxTotalAdvances**: Maximum total advances allowed before the bot clicks HOME to pause the game.


## Overworld Legendary Seedcheck Bot (EncBotOWLCheckRNGLA)  
Scans the area spawner seeds for the overworld legendaries to match certain StopConditions.

### Features  
- Handles the overworld legendaries: Uxie, Mesprit, Azelf, Heatran, Cresselia, Phione, Manaphy, Darkrai, Shaymin, Tornadus, Thundurus, Landorus, Enamorus.
- Checks up to a certain depth to limit number of advances, and handles both roaming and cave legendaries.
- Pauses the game by clicking HOME if a match is found for cave legendaries that may be aggressive.
- Handles Phione, which has 12 different spawners depending on whether Manaphy has been caught and whether 0, 1, or 2 Phione have been caught. A match for spawners that require at least 1 Phione to be caught will notify how many Phione must be caught to activate that spawner.

### Settings  
- **EncounterLA > OWLegendary**: Select the species to target.
  - Overworld legendaries need to start the game saved in front of the guard at the exit to Jubilife Village.
  - Cave legendaries need to start the game saved outside of the target cave. Make sure you have not entered it after arriving in the area this time.
- **EncounterLA > SearchDepth**: Number of advances to search for each spawner. If you change this number, the bot must be restarted for it to take effect.
- **EncounterLA > CheckAllPhioneLayers**:
  - For each state of Manaphy (caught/uncaught), 6 distinct spawners handle Phione.
    - If 0 Phione have been caught, 3 of them are active.
    - If 1 Phione have been caught, 2 other spawners are active.
    - If 2 Phione have been caught, 1 other spawner is active.
  - Enabling this setting allows the bot to search all 6 spawners.
  - Disabling this feature tells the bot to only search the top level spawners rather than expecting the user to catch additional Phione.
- **StopConditions**: This will only check **TargetMinIVs**, **TargetMaxIVs**, **Nature**, and **HeightTarget**.