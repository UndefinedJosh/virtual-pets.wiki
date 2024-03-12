# virtual_pet.Core.Entity.Common

## ItemBase

### Description
The `ItemBase` class serves as a base class for all items in the game. It provides properties and methods common to all items, such as name, description, count, and usage.

### Properties
- `Name`: Abstract property representing the name of the item.
- `Description`: Abstract property representing the description of the item.
- `Count`: Property representing the quantity of the item.
  
### Methods
- `AddItem(int amount)`: Increases the count of the item by the specified amount.
- `RemoveItem(int amount)`: Decreases the count of the item by the specified amount.
- `UseItem(PetBase targetPet)`: Abstract method to use the item on a pet.
- `DisplayItemInfo()`: Abstract method to display information about the item.
- `ApplyEffect(PetBase targetPet)`: Abstract method to apply the item's effect on a pet.

## PetBase

### Description
The `PetBase` class represents a base class for all pets in the game. It provides properties and methods common to all pets, such as name, type, stats (health, energy, attack, defense, hunger, thirst, experience, level), and actions (healing, sleeping, eating, drinking, gaining experience, taking damage, checking for life, initializing stats, filling basic needs, game tick, checking for level up, getting pet type, using ability).

### Properties
- `Name`: Property representing the name of the pet.
- `Type`: Property representing the type of the pet.
- `Health`: Property representing the health of the pet.
- `Energy`: Property representing the energy of the pet.
- `Attack`: Property representing the attack power of the pet.
- `Defense`: Property representing the defense power of the pet.
- `Hunger`: Property representing the hunger level of the pet.
- `Thirst`: Property representing the thirst level of the pet.
- `Experience`: Property representing the experience points of the pet.
- `Level`: Property representing the level of the pet.

### Methods
- `Heal(double amount)`: Increases the health of the pet by the specified amount.
- `Sleep(double amount)`: Increases the energy of the pet by the specified amount.
- `Drink(double amount)`: Increases the thirst level of the pet by the specified amount.
- `Eat(double amount)`: Increases the hunger level of the pet by the specified amount.
- `AddExp(double amount)`: Increases the experience points of the pet by the specified amount.
- `TakeDamage(double amount)`: Decreases the health of the pet by the specified amount.
- `IsAlive()`: Checks if the pet is alive.
- `InitPetBaseStats()`: Initializes the stats of the pet.
- `FillBasicNeeds()`: Fills the basic needs of the pet.
- `GainExperience()`: Increases the experience points of the pet and handles level up.
- `GameTick()`: Simulates a game tick, decrementing stats over time.
- `CheckLevelUp()`: Checks if the pet has gained enough experience to level up.
- `GetPetType()`: Abstract method to get the type of the pet.
- `UseAbility()`: Abstract method to use the pet's ability.
