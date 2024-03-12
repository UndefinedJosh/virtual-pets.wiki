# virtual_pet.Core.Level.Common

## LevelBase

### Description
The `LevelBase` class serves as a base class for different game levels. It provides common functionality for managing pets, combat, shops, and events within a level.

### Properties
- `petManager`: Instance of `PetManager` for managing pets.
- `combatManager`: Instance of `CombatManager` for managing combat.
- `pets`: List of `PetBase` representing pets in the level.
- `Name`: Abstract property representing the name of the level.
- `HasCity`: Abstract property indicating whether the level has a city.
- `HasShop`: Abstract property indicating whether the level has a shop.
- `OpenedShop`: Instance of `Shop` representing the currently opened shop.
- `IsShopOpen`: Boolean indicating whether a shop is currently open.

### Methods
- `StartLevel()`: Starts the level, initiating events and displaying information.
- `Display(GameEngine.Render.Buffer buffer)`: Displays the level, including any open shops.
- `OpenShop(Shop s)`: Opens the specified shop.
- `CloseShop()`: Closes the currently opened shop.
- `HandleEvent(LevelEvent e)`: Handles the specified level event.
- `StartFight()`: Abstract method to start a fight in the level.
- `VisitShop()`: Abstract method to visit a shop in the level.

# virtual_pet.Core.Level.Generator

## EventGenerator

### Description
The `EventGenerator` class generates random events for game levels. It provides a method to generate a random event from a predefined set of events.

### Properties
- `random`: Static instance of `Random` for generating random numbers.

### Methods
- `GenerateRandomEvent()`: Generates a random event from the available event types.

# virtual_pet.Core.Level.Enums

## BiomeType

### Description
The `BiomeType` enum represents different types of biomes that can be associated with a game level.

### Values
- `ForestPath`: Indicates a forest path biome.
- `City`: Indicates a city biome.

## LevelEvent

### Description
The `LevelEvent` enum represents different types of events that can occur within a game level.

### Values
- `WildPetAttack`: Indicates a wild pet attack event.
- `ShopVisit`: Indicates a shop visit event.
- `DefaultEvent`: Indicates a default event.
