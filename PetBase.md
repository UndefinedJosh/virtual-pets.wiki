# PetBase Class

The `PetBase` class represents the base entity for virtual pets.

## Properties
- `Name`: The name of the pet.
- `Type`: The type or breed of the pet.
- `Health`, `Energy`, `Attack`, `Defense`: Stat models for various attributes.
- `Hunger`, `Thirst`: Stat models for basic needs.
- `Experience`, `Level`: Stat models for leveling.

## Methods
- `InitPetBaseStats()`: Initialize default stats for a pet.
- `FillBasicNeeds()`: Fill up basic needs like health, energy, etc.
- `Tick()`: Simulate the passage of time, decrementing stats.
- `GainExperience()`: Award experience points to the pet.
- `CheckLevelUp()`: Check and handle level up events.
- `IsAlive()`: Check if the pet is alive.

## Abstract Methods
- `GetPetType()`: Get the type or breed of the pet.
- `UseAbility()`: Abstract method for pet-specific abilities.

