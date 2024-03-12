## PetManager

### Description
The `PetManager` class is responsible for managing pet-related operations, including loading and saving pets, creating new pet instances, and updating pets during a game tick. It uses a timer to simulate game ticks and updates pet stats accordingly.

### Properties
- `filePath`: File path for storing pet data.
- `timer`: Timer for simulating game ticks.
- `interval`: Time interval for game ticks.
- `pets`: List of `PetBase` representing the player's pets.

### Methods
- `SavePet(PetBase pet)`: Saves a pet to the player's list of pets.
- `UpdateExistingPet(PetBase existingPet, PetBase newPet)`: Updates the stats of an existing pet with the stats of a new pet.
- `LoadPet(string name)`: Loads a pet from the player's list of pets based on its name.
- `GetPets()`: Retrieves the list of the player's pets.
- `CreateNewPetInstance(string name, string petType)`: Creates a new instance of a pet based on its name and type.
- `GetPetTypes()`: Retrieves the list of available pet types.
- `LoadFilePath()`: Loads the file path for storing pet data.
- `LoadPets()`: Loads pets from the pet file.
- `SavePetsToFile()`: Saves the current list of pets to the file.
- `SetGameTickTimer()`: Sets up the timer for game ticks.
- `OnTimedEvent(Object source, ElapsedEventArgs e)`: Event handler for the game tick timer.