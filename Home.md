# Moar EncounterBots  
This is a fork for extra EncounterBots that may be useful but too niche to add to the main SysBot.NET repository. Everything on the main [Wiki](https://github.com/kwsch/SysBot.NET/wiki) still applies; this assumes you are familiar with using SysBot.NET.

See the branch [here](https://github.com/Lusamine/SysBot.NET/tree/moarencounterbots).

You'll need to compile the program yourself. Since it's open source, it's also free for you to make changes. The main Wiki has a guide for [Building the .slnx](https://github.com/kwsch/SysBot.NET/wiki/Building-the-.slnx).

If you are using Visual Studio, you can change the branch by going to `Git > Manage Branches`.  
<img width="210" height="295" alt="image" src="https://github.com/user-attachments/assets/8b0647af-73b4-4832-b95c-9ac0f5313268" />

Refer to the official SysBot.NET wiki to [change the Mode](https://github.com/kwsch/SysBot.NET/wiki/Bot-Startup-Details#mode) for the game you are automating. Some of the games not supported on the main program have custom values that you can find on their Wiki page here.

## New Features  
A notable change in this fork is that RNG and monitoring bots (CopySeed, RNG Monitor, ZoneID) can be added to the same IP address to run on the same Switch. You may have one encounter bot or trade bot and any number of unique RNG/monitoring bots. Conflicts may still arise with some bot combinations; this is left to the user to manage.

![image](https://user-images.githubusercontent.com/30205550/146756040-87cd150d-7eb2-4c7f-be63-fe46959e23bb.png)

## New Settings  
- **StopConditions > ItemOnly**: Stops if the wild Pokémon is holding an item.
- **StopConditions > MatchShinyAndItem**: If set to "False," a match will either match the shiny settings or hold an item. If set to "True," a match will be forced to match both the shiny settings and hold an item.

Every millisecond counts. If you find a way to make any of these routines faster without breaking everything else, feel free to let me know.

This is a fork, so support is _not_ provided on the official server, PKHeX Development Projects. Even if I maintain SysBot.NET for the public, nobody there should be expected to provide support for my personal code that is hidden on a branch on a fork. The programs here were made for myself and my friends and are provided as-is; if they help you, a stranger, great!

**Do not ask for help on PKHeX Development Projects; you will be warned.**

I do not provide support for this program in private either. Do not contact me to ask for help. If anything does not work for you, you have the source code so you can edit it yourself for your use case.