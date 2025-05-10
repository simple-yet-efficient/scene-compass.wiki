# Measure Tool

The Measure Tool allows you to quickly measure distances in your Unity scenes without breaking your workflow.

![Measure Tool Demo](https://github.com/simple-yet-efficient/scene-compass/blob/main/wiki/images/measure_tool_demo.png?raw=true)

## Key Features

* Instant distance measurements
* Connected path measurements
* Real-time distance feedback
* Non-intrusive UI
* Object snapping

## How to Use

### Basic Measurement

1. Hold down the **M** key in the scene view
2. Click to place the first measurement point
3. Move your mouse to see the distance to the current mouse position
4. Click again to place another measurement point
5. Release the **M** key to exit measurement mode

All measurements are displayed with distance labels in the scene view.

### Path Measurement

1. Hold down **Shift+M** in the scene view
2. Click to place the first point of your path
3. Click to place additional points along the path
4. Each segment will be measured, and the total path length will be displayed
5. Release the keys to exit measurement mode

### Modifiers

While measuring, you can use these additional modifiers:

* **Ctrl/Cmd** (while measuring): Snap to object centers
* **Right-click** (while measuring): Clear all current measurement points

## Tips

* Measurements are temporary and will disappear when you exit measurement mode
* Use path measurements to calculate complex distances around obstacles
* Combine with orbit and pan controls to measure in 3D space
* For precise measurements of small objects, zoom in close before measuring

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Activate Measure Tool | Hold **M** |
| Path Measurement Mode | Hold **Shift+M** |
| Snap to Object Centers | Hold **Ctrl/Cmd** while measuring |
| Clear Measurement Points | **Right-click** while measuring |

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