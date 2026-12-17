[![Download Latest Release](https://img.shields.io/badge/Download-Latest_Release-orange?style=for-the-badge&logo=github)](https://github.com/rittermod/FS25_ManureForAll/releases/latest/download/FS25_ManureForAll.zip)

# Manure For All

Manure For All lets chickens, sheep, goats and pastured animals turn straw bedding into collectable manure, just like cows, pigs and horses.

Manure For All adds the base game's straw-to-manure production to chicken coops, sheep and goat barns, open pastures, and the buildings of animals that maps and mods add. It replaces no building and edits no map, so it works with existing savegames.

## Features

- Straw bedding and collectable manure for animal buildings that lack them, whatever the animal
- Tip loose straw at the food point of a building that has no straw tip point; food still feeds the animals
- Each building gets its own straw storage, sized to its food capacity
- Produced manure goes to a manure heap you place near the building
- Straw use and manure output follow each animal's food needs, also for animals that maps and mods add
- An on-screen warning when you place an animal building with no manure heap in range, or remove its last heap
- Switch manure production off for single animal buildings in the game settings; a switched-off building uses no straw, makes no manure and loses no productivity for lack of straw
- Animals that already make manure (cows, pigs, horses) and mods that set their own straw and manure rates (for example Realistic Livestock) keep their own rates
- Multiplayer support: the host or an admin switches buildings off

## Notes

- Without a manure heap in range, the building's manure is lost every hour
- Straw at the food point must be loose: the food point takes no bales
- Animals without straw are a little less productive, as in the base game's cow, pig and horse barns
- In multiplayer only the host sees the no-heap warning; a dedicated server writes it to its log
- An animal building whose storage cannot hold straw separately is left as it is, and the game log names it

## Changelog

See [CHANGELOG.md](CHANGELOG.md)

## Support

Found a bug or have a feature request? [Open an issue](https://github.com/rittermod/FS25_ManureForAll/issues)
