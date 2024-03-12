## Engine

### Description
The `Engine` class serves as the core component of the game, managing input, rendering, and game state. It provides methods for initializing the game, processing ticks, managing displayables, handling input, and managing menus.

### Properties
- `IsRunning`: Indicates whether the game is currently running.

### Methods
- `Init()`: Initializes the game engine.
- `Tick()`: Processes a game tick.
- `AddDisplayable(IDisplayable displayable)`: Adds a displayable object to be rendered.
- `ContainsDisplayable(IDisplayable dislpayable)`: Checks if a displayable object is contained within the engine.
- `RemoveDisplayable(IDisplayable displayable)`: Removes a displayable object from rendering.
- `PassInput(IInputListener listener)`: Passes input control to a specified input listener.
- `PopInput()`: Reverts input control to the previous input listener.
- `OpenMenu(ConsoleMenu consoleMenu)`: Opens a menu within the game.
- `CloseMenu()`: Closes the currently active menu.

## MainInputListener

### Description
The `MainInputListener` class implements the `IInputListener` interface and handles main input events such as key presses. It provides functionality for responding to specific key presses, such as opening menus or triggering actions.

### Properties
- `IsActive`: Indicates whether the input listener is active.

### Methods
- `KeyPressed(ConsoleKeyInfo key)`: Handles key press events and triggers corresponding actions.