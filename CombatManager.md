## CombatManager

### Description
The `CombatManager` class is responsible for managing combat scenarios between pets. It handles player input during fights, executes player and enemy turns, calculates damage, and updates pet stats based on the outcome of the battle.

### Properties
- `petManager`: Instance of `PetManager` for managing pet-related operations.
- `inventoryManager`: Instance of `InventoryManager` for managing the player's inventory.
- `items`: List of `ItemBase` representing the available items in the game.
- `random`: Instance of `Random` for generating random numbers.

### Methods
- `HandleFight(List<PetBase> pets)`: Initiates a fight between the player's pet and a randomly generated enemy pet.
- `PlayerTurn(PetBase playerPet, PetBase enemyPet)`: Handles the player's turn during a battle, providing options to attack, use items, or run.
- `EnemyTurn(PetBase playerPet, PetBase enemyPet)`: Executes the enemy's turn during a battle, dealing damage to the player's pet.
- `GetPlayerChoice(int minValue, int maxValue)`: Retrieves and validates the player's input during combat.
- `CalculateDamage(PetBase attacker, PetBase defender)`: Calculates the damage dealt during an attack.
- `CreateEntity()`: Generates a random enemy pet for the player to face.