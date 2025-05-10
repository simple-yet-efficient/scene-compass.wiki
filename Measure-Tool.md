# Measure Tool

The Measure Tool allows you to quickly measure distances in your Unity scene. It's designed to be lightweight and intuitive, activating only when you need it without interrupting your workflow.

![Measure Tool Demo](images/measure_tool_demo.png)

## How to Use

### Basic Measurements

1. **Hold the `M` key** anywhere in the Scene view
2. **Click once** to place your first point
3. **Click again** to place your second point and see the measurement
4. Release the `M` key to continue normal scene navigation

The tool displays:
- Total distance between points
- Breakdown of the X, Y, and Z components

### Path Measurements (Multiple Points)

1. **Hold `Shift+M`** in the Scene view
2. **Click** to place your first point
3. **Continue clicking** to add more points to your path
4. The tool will show segment distances and total path length

### Clearing Measurements

- **Right-click** while holding `M` to clear all current measurements

### Precision Tips

- Hold `Ctrl` while clicking to snap measurements to object centers
- For more precise measurements on surfaces, zoom in closer to your objects

## Example Use Cases

- Measuring distances between game objects
- Planning level layouts with specific spacing requirements
- Checking collision boundaries
- Verifying character jump distances
- Measuring path lengths for navigation systems

## Technical Details

- Measurements are shown in Unity units
- The tool uses raycasting against colliders for point placement
- When no collider is hit, points are placed on a horizontal plane

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Activate measuring | Hold `M` |
| Path mode | Hold `Shift+M` |
| Clear measurements | Right-click while holding `M` |
| Snap to object centers | Hold `Ctrl` while clicking | 