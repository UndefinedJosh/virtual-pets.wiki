## ShopManager

### Description
The `ShopManager` class facilitates interactions with the in-game shop. It allows the player to create a shop with a list of available items and purchase items, which are then added to the player's inventory.

### Properties
- `inventoryManager`: Instance of `InventoryManager` for managing the player's inventory.

### Methods
- `CreateShop(List<ItemBase> items)`: Creates a new shop with the specified list of items.
- `Purchase(ItemBase item)`: Allows the player to purchase an item from the shop and adds it to their inventory.