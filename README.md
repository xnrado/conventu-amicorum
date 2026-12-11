<p align="center">
  <img src="https://i.imgur.com/fPT9tvI.png" alt="Conventu Amicorum" width="50%">
</p>

# Conventu Amicorum

Overhaul mod for Europa Universalis IV (version 1.34.5), designed mainly for multiplayer role-play games. It combines content from several community mods with its own balance changes, decisions and modifiers that change the usual multiplayer meta.

The full list of changes is in the [changelog](CHANGELOG.md).

## Features

- Foundation from [Expanded Mod Family](https://steamcommunity.com/workshop/filedetails/?id=1626860092): expanded missions, subjects, advisors and Holy Roman Empire mechanics
- Map and government capacity penalties from [Road to 1836](https://steamcommunity.com/sharedfiles/filedetails/?id=2895913903)
- Balance changes:
  - lower force limits and a higher cost of exceeding them
  - lower government capacity from government ranks
  - a smaller Reichstürkenhilfe payment for the Emperor
- New triggered modifiers for alliances, for example penalties for an Emperor allied to France, the Ottomans or holders of imperial land outside the HRE
- A decision to establish a Colonial Bureau for an extra colonist
- Changes that make multiplayer setup simpler: default choices for startup events and fewer informational decisions and bookmarks

## Installation

### Steam Workshop

Subscribe to the mod on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2906624612) and enable it in the Europa Universalis IV launcher.

### Manual

1. Copy the repository into the game's mod folder as `conventu-amicorum`:
   - Windows: `Documents\Paradox Interactive\Europa Universalis IV\mod\`
   - Linux: `~/.local/share/Paradox Interactive/Europa Universalis IV/mod/`
2. In the same `mod` folder, create `conventu-amicorum.mod` with the contents of `descriptor.mod` and add this line:

   ```
   path="mod/conventu-amicorum"
   ```

3. Enable the mod in the launcher.

The mod changes gameplay, so Ironman mode is unavailable while it's enabled.

## Recommended graphics

[Grim Europa](https://github.com/xnrado/grim-europa) is a map and colour mod made to go with Conventu Amicorum.

## Credits

Most of the content comes from these mods. Thank you to their authors:

- [Road to 1836](https://steamcommunity.com/sharedfiles/filedetails/?id=2895913903): inspiration, ideas and the map
- [Expanded Mod Family](https://steamcommunity.com/workshop/filedetails/?id=1626860092): the foundation and most of the code
- [Disaster: Eclipse of Empires](https://steamcommunity.com/sharedfiles/filedetails/?id=2805088800): the disaster for great powers
- [Colony Merging](https://steamcommunity.com/sharedfiles/filedetails/?id=1562888561): colonial quality of life

Anyone may use and modify the mod; credit is optional.
