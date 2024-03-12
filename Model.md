# virtual_pet.Core.Model Namespace

## ShopModel

### Description
The `Shop` class represents a shop in the game. It extends `ConsoleMenu` and provides methods for handling shop interactions.

### Properties
- `availableItems`: List of `ItemBase` representing items available in the shop.
- `owner`: Instance of `LevelBase` representing the owner of the shop.

### Methods
- `menuHandler(object sender, int id)`: Event handler for menu item selection.
- `onItemSelection(object sender, string text)`: Event handler for item selection.
- `SellItem(ItemBase item)`: Sells an item to the player.

## StatModel

### Description
The `StatModel` class represents a statistical model with a value constrained between a minimum and maximum value.

### Properties
- `_value`: Current value of the statistical model.
- `_minValue`: Minimum value of the statistical model.
- `_maxValue`: Maximum value of the statistical model.

### Methods
- `SetRange(double minValue, double maxValue)`: Sets the range of the statistical model.
- Implicit conversion and arithmetic operators for convenience.
