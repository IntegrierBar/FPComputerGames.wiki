### Core Concept
The menu system uses a stack-based approach, where menus are pushed and popped. Lower elements in the stack are paused, allowing for seamless menu transitions and overlays.

### Key Components
1. **MenuManager**: Handles the menu stack and transitions.
2. **BaseMenu**: A base class for all menu types.
3. **Specific Menu Classes**: Inherit from BaseMenu (e.g., SettingsMenu, MainHub).

### Menu Stack Example
Main Game -> Pause Menu -> Settings Menu

### Adding a New Menu Type
1. Add a new entry to the `MenuType` enum in `MenuManager`.
2. Add the scene path to `MenuScenePaths` in `MenuManager`.
3. Create a new class inheriting from `BaseMenu`.
4. Implement the new menu's functionality in its class.
5. Create a scene file for the menu's UI.

### UI Considerations
- For UI menus, use a CanvasLayer as the root node in the scene file.
- Set up the menu's visual elements in the scene file.

### Menu Navigation
- Use `PushMenu()` to add a new menu to the stack.
- Use `PopMenu()` to remove the top menu from the stack.
- Use `SetRootMenu()` to clear the stack and set a new root menu.