# Bookmark System

The Bookmark System allows you to save and quickly navigate to important positions and GameObjects in your Unity scenes.

![Bookmark System Demo](https://github.com/simple-yet-efficient/scene-compass/blob/main/wiki/images/bookmark_system_demo.png?raw=true)

## Key Features

- Save camera views and GameObject positions
- Create bookmark groups for organization
- Cross-scene bookmarks
- Filtering options
- Quick search functionality
- Keyboard shortcuts for efficient workflow

## Opening the Bookmark Window

- Go to **Window > Scene Compass > Open Bookmarks**
- Or use the keyboard shortcut: **Ctrl+B** (Windows) / **Cmd+B** (Mac)

## Creating Bookmarks

### Creating a Camera View Bookmark

1. Position your scene view camera at the desired angle and position
2. Click the **+** button in the Bookmark window
3. Enter a name for your bookmark
4. Select or create a group (optional)
5. Click **Create**

You can also use the keyboard shortcut **Ctrl+Alt+Shift+B** to quickly create a bookmark of your current view.

### Creating a GameObject Bookmark

1. Select a GameObject in your scene
2. Click the **+** button in the Bookmark window
3. Enter a name for your bookmark (defaults to GameObject name)
4. Select or create a group (optional)
5. Click **Create**

Alternatively, right-click on a GameObject in the Hierarchy and select **Bookmark Object**.

## Managing Bookmarks

### Organizing with Groups

- Create new groups when adding a bookmark
- Right-click on a group to rename or delete it
- Expand/collapse groups to manage your bookmarks more efficiently

### Navigating to Bookmarks

- Click on any bookmark to navigate to it
- Camera view bookmarks will position your scene view camera
- GameObject bookmarks will select the object and frame it in the view

### Editing and Deleting

- Right-click on a bookmark to see options:
  - **Go To Bookmark** - Navigate to the bookmark
  - **Edit** - Change name or group
  - **Delete** - Remove the bookmark

## Filtering and Searching

- Toggle the **Scene Filter** (building icon) to show only bookmarks from the current scene or all scenes
- Use the search bar to quickly find bookmarks by name or group

## Cross-Scene Functionality

When clicking a bookmark from a different scene, you'll be prompted to open that scene if necessary.

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open Bookmarks Window | **Ctrl+B** / **Cmd+B** |
| Create Bookmark | **Ctrl+Alt+Shift+B** | 