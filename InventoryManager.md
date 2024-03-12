## InventoryManager

### Description
The `InventoryManager` class manages the player's inventory, handling the loading and saving of items. It uses JSON serialization to persist items to a file and provides methods for interacting with the player's inventory.

### Properties
- `filePath`: File path for storing the inventory data.
- `items`: List of `ItemBase` representing the player's inventory.

### Methods
- `SaveItem(ItemBase item)`: Saves an item to the player's inventory, updating the quantity if the item already exists.
- `LoadItem(string name)`: Loads an item from the inventory based on its name.
- `GetItems()`: Retrieves the list of items in the player's inventory.
- `LoadFilePath()`: Loads the file path for storing the inventory data.
- `LoadItems()`: Loads items from the inventory file.
- `SaveItemsToFile()`: Saves the current inventory to the file.