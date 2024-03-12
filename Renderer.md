## Renderer

### Description
The `Renderer` class handles rendering text-based content to the console. It manages multiple buffers for different sections of the screen and provides methods for rendering, filling, and clearing the buffers.

### Properties
- `MainBuffer`: The main buffer for rendering content.
- `PlayBuffer`: A buffer for rendering gameplay content.
- `MenuBuffer`: A buffer for rendering menu content.
- `OptionStripBuffer`: A buffer for rendering option strip content.
- `PlayBufferHeightPct`: The percentage height of the play buffer relative to the screen height.
- `MenuBufferHeightPct`: The percentage height of the menu buffer relative to the screen height.
- `OptionStripBufferHeightPct`: The percentage height of the option strip buffer relative to the screen height.

### Methods
- `SetSize(int width, int height)`: Sets the size of the buffers.
- `Init()`: Initializes the renderer.
- `FitToScreen()`: Adjusts buffer sizes to fit the console screen.
- `FillBuffer(Buffer buffer)`: Fills the main buffer with content from a specified buffer.
- `FillBuffers()`: Fills all buffers with their respective content.
- `ClearBuffers()`: Clears all buffers.
- `Render()`: Renders the content of the buffers to the console.