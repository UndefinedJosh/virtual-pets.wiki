## Buffer

### Description
The `Buffer` class represents a buffer for rendering text-based content in a console-like environment. It provides functionality for managing text content, including writing text, setting colors, clearing, and filling the buffer. Additionally, it supports hierarchical structuring through parent-child relationships.

### Properties
- `X`: The X-coordinate position of the buffer.
- `Y`: The Y-coordinate position of the buffer.
- `Width`: The width of the buffer.
- `Height`: The height of the buffer.
- `BackgroundColor`: The background color of the buffer.
- `ForegroundColor`: The foreground color of the buffer.

### Methods
- `Derive(int x, int y, int width, int height)`: Creates a new buffer based on this instance and becomes its child.
- `SetLocation(int x, int y)`: Sets the location of the buffer.
- `Fill()`: Fills the buffer with content from its child buffers.
- `SetSize(int width, int height)`: Sets the size of the buffer.
- `Clear()`: Clears the buffer content.
- `Write(string str)`: Writes a string to the buffer.
- `Write(string str, ConsoleColor back, ConsoleColor fore, bool keepColorChange = false)`: Writes a string to the buffer with specified colors.
- `WriteLine(string str)`: Writes a string followed by a new line to the buffer.
- `ResetColor()`: Resets the background and foreground colors to default.
- `WriteLine(string str, ConsoleColor back, ConsoleColor fore, bool keepColorChange = false)`: Writes a string with specified colors followed by a new line.
- `WriteLine()`: Writes a new line to the buffer.
- `Dispose()`: Disposes the buffer and removes it from its parent's children.
- Indexer `this[int x, int y]`: Provides access to individual pixels in the buffer.