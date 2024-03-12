# LevelBase

The `LevelBase` class represents the base level to build levels on.

## Properties
- `Name`: The name of the level.
- `Biome`: Biome of the current level.
- `HasCity`, `HasShop`: Bools to determine if a level contains a city or shop.

## Methods
- `StartLevel()`: Initialize a level run.
- `HandleEvent()`: Handle incoming level events.

## Abstract Methods
- `StartFight()`: Method to start a fight with abstract logic.
- `VisitShop()`: Abstract method for shop interactions.