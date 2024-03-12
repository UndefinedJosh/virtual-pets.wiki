## ItemBase

### Description
The `ItemBase` class is an abstract base class for all in-game items. It defines common properties and methods that derived item classes must implement. Items have a name, description, count, and functionality to add, remove, use, display information, and apply effects.

### Properties
- `Name`: Abstract property representing the name of the item.
- `Description`: Abstract property representing the description of the item.
- `Count`: Property representing the quantity of the item.

### Methods
- `AddItem(int amount)`: Increases the item count by the specified amount.
- `RemoveItem(int amount)`: Decreases the item count by the specified amount.
- `UseItem(PetBase targetPet)`: Abstract method to define the usage of the item on a pet.
- `DisplayItemInfo()`: Abstract method to display information about the item.
- `ApplyEffect(PetBase targetPet)`: Abstract method to define the effect of the item on a pet.