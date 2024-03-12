# virtual_pet.Core.Manager Namespace

## CombatManager

### Description
The `CombatManager` class manages combat logic in the game. It handles fights between pets, player turns, and enemy turns.

### Properties
- `petManager`: Instance of `PetManager` for managing pets.
- `inventoryManager`: Instance of `InventoryManager` for managing inventory.
- `items`: List of `ItemBase` representing items in inventory.
- `random`: Random number generator for generating random events in combat.

### Methods
- `HandleFight(List<PetBase> pets)`: Initiates a fight between the player's pet and an enemy pet.
- `PlayerTurn(PetBase playerPet, PetBase enemyPet)`: Handles player's turn during combat.
- `EnemyTurn(PetBase playerPet, PetBase enemyPet)`: Handles enemy's turn during combat.
- `GetPlayerChoice(int minValue, int maxValue)`: Gets the player's choice within a specified range.
- `CalculateDamage(PetBase attacker, PetBase defender)`: Calculates the damage inflicted by an attacker on a defender.
- `CreateEntity()`: Creates a new entity (enemy pet) for combat.

## InventoryManager

### Description
The `InventoryManager` class manages the player's inventory. It handles loading and saving of items using JSON serialization.

### Properties
- `filePath`: File path for storing the inventory data.
- `items`: List of `ItemBase` representing the player's inventory.
- `NumberOfRetries`: Number of retries for file operations.
- `DelayOnRetry`: Delay in milliseconds between retries.

### Methods
- `SaveItem(ItemBase item)`: Saves an item to the player's inventory.
- `LoadItem(string name)`: Loads an item from the inventory based on its name.
- `GetItems()`: Retrieves the list of items in the player's inventory.
- `LoadFilePath()`: Loads the file path for storing the inventory data.
- `LoadItems()`: Loads items from the inventory file.
- `SaveItemsToFile()`: Saves the current inventory to the file.

## PetManager

### Description
The `PetManager` class manages pets in the game. It handles loading and saving of pet data, as well as game tick updates.

### Properties
- `filePath`: File path for storing the pet data.
- `timer`: Timer for game tick updates.
- `interval`: Interval for game tick updates.
- `pets`: List of `PetBase` representing pets in the game.
- `NumberOfRetries`: Number of retries for file operations.
- `DelayOnRetry`: Delay in milliseconds between retries.

### Methods
- `SavePet(PetBase pet)`: Saves a pet's data.
- `UpdateExistingPet(PetBase existingPet, PetBase newPet)`: Updates an existing pet's data.
- `LoadPet(string name)`: Loads a pet from the pet data file.
- `GetPets()`: Retrieves the list of pets.
- `CreateNewPetInstance(string name, string petType)`: Creates a new instance of a pet.
- `GetPetTypes()`: Retrieves available pet types.
- `LoadFilePath()`: Loads the file path for storing the pet data.
- `LoadPets()`: Loads pets from the pet data file.
- `SavePetsToFile()`: Saves the current pets to the file.
- `SetGameTickTimer()`: Sets up the game tick timer.
- `OnTimedEvent(object source, ElapsedEventArgs e)`: Event handler for game tick updates.
