# ──────  Grid System  ──────


This page documents the modular grid system used in the project. It manages grid-based positioning, world-space conversion, unit tracking, and visual debugging.

---

## GridPosition

A value-type struct representing a position on the grid using `x` and `z` coordinates.

```csharp
GridPosition pos = new GridPosition(2, 3);
```

### Key Members

```csharp
public int x;
public int z;

public GridPosition(int x, int z);
public override string ToString();
public static bool operator ==(GridPosition a, GridPosition b);
public static GridPosition operator +(GridPosition a, GridPosition b);
```

---

## GridSystem

Handles the logic and data structure for the grid itself.

### Constructor

```csharp
GridSystem(int width, int height, float cellSize)
```

Initializes the grid system with the given width, height, and cell size, creating one `GridObject` per cell.

### Responsibilities

* Stores a 2D array of `GridObject`s.
* Converts between world and grid positions.
* Validates grid bounds.
* Generates debug objects (visual grid).

### Key Methods

```csharp
Vector3 GetWorldPosition(GridPosition gridPosition)
```

_Returns the world space position of a given grid cell._

--
```csharp
GridPosition GetGridPosition(Vector3 worldPosition)
```

_Returns the grid coordinates corresponding to a given world space position._ 

--
```csharp
GridObject GetGridObject(GridPosition gridPosition)
```

_Returns the `GridObject` at a specific grid coordinate._

--
```csharp
bool isValidGridPosition(GridPosition gridPosition)
```

_Checks if a given position is within grid bounds._

--
```csharp
int GetWidth()
int GetHeight()
```

_Returns the size of the grid in each dimension._

--
```csharp
void CreateDebugObjects(Transform prefab)
```

_Instantiates visual debug objects at each grid cell using the provided prefab._

---

## GridObject

Represents the contents of a single grid cell.

### Responsibilities

* Stores its `GridPosition` and parent `GridSystem`.
* Maintains a list of units.
* Can report if it contains any unit.

### Key Methods

```csharp
GridPosition GetGridPosition()
```

_Returns the position of this object on the grid._

--
```csharp
void AddUnit(Unit unit)
void RemoveUnit(Unit unit)
List<Unit> GetUnitList()
bool HasAnyUnit()
```

_Manages the list of units contained in the grid cell._

--
```csharp
override string ToString()
```

_Returns a string representing the grid position and unit list._

---

## GridDebugObject

MonoBehaviour used for debug visualization in the scene.

### Responsibilities

* Displays the string representation of its linked `GridObject`.
* Uses a `TMP_Text` to update its label every frame.

### Key Methods

```csharp
void SetGridObject(GridObject gridObject)
```

_Assigns the grid object to track._

--
```csharp
void Update()
```

_Updates the displayed debug text each frame._

---

## GridSystemVisual

Singleton MonoBehaviour managing the display of the grid using a prefab (`GridSystemVisualSingle`).

### Responsibilities

* Creates and holds visual cells.
* Shows/hides visuals depending on gameplay state.

### Key Methods

```csharp
void HideAllGridPosition()
```

_Hides all grid visuals._

--
```csharp
void ShowGridPositionList(List<GridPosition> gridPositionList)
```

_Shows visuals only at the provided list of positions._

---

## GridSystemVisualSingle

Simple MonoBehaviour on each visual cell prefab.

### Responsibilities

* Toggles mesh renderer to show/hide the grid cell.

### Key Methods

```csharp
void Show()
void Hide()
```

_Enables or disables the visual._

---

## LevelGrid

Singleton MonoBehaviour used as the main entry point for grid logic.

### Responsibilities

* Instantiates `GridSystem` at runtime.
* Exposes grid helper methods.
* Initializes debug visuals.

### Key Methods

```csharp
GridPosition GetGridPosition(Vector3 worldPosition)
```

_Converts world coordinates to grid coordinates._

--
```csharp
Vector3 GetWorldPosition(GridPosition gridPosition)
```

_Converts grid coordinates to world space._

--
```csharp
bool IsValidGridPosition(GridPosition gridPosition)
```

_Checks if a position is inside the bounds of the grid._

--
```csharp
int GetWidth()
int GetHeight()
```

_Returns the width and height of the grid._

--
```csharp
void AddUnitAtGridPosition(GridPosition gridPosition, Unit unit)
void RemoveUnitAtGridPosition(GridPosition gridPosition, Unit unit)
List<Unit> GetUnitListAtGridPosition(GridPosition gridPosition)
bool HasAnyUnitOnGridPosition(GridPosition gridPosition)
```

_Provides access to the unit list stored in `GridObject`s._

--
```csharp
void UnitMovedGridPosition(GridPosition from, GridPosition to, Unit unit)
```

_Moves a unit from one cell to another._

---

## Notes

* The visual debug system is optional and modular.
* All core logic is abstracted from Unity and easy to test.
* GridPosition can be extended with 3D or hex-based coordinates if needed.
