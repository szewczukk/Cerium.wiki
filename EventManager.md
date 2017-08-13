## EventManager
EventManager is the table wich contains the methods to checking state of mouse, keys and window
```lua

-- Checking is 'A' key pressed
-- Returning true if key was pressed or false if it isn't
eventManager.isKeyPressed(KEY_A)

-- Checking is the window was closed
-- Returning true when the window was closed
eventManager.isWindowClosed()

-- Checking is the mouse key was pressed
-- Returning true when the key was pressed or false when it isn't
eventManager.isMouseButtonClicked(MKEY_LEFT)

-- Closing the window
eventManager.closeWindow()

-- Getting able to store mouse position in vec2
mousePosition = eventManager.getMousePosition()

```
