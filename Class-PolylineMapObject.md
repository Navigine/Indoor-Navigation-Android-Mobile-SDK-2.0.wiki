PolylineMapObject class is used for showing polyline objects on the map.

Referenced from: [[LocationView|Class-LocationView]].

## Public methods

### Function setPolyLine
```java
public boolean setPolyLine(LocationPolyline polyline)
```

Function sets the positions of polyline object on the map.

##### Parameters
 * `polyline` — location polyline in metric coordinates.

##### Return value
* `true` if success `false` if smth was wrong

### Function setWidth
```java
public void setWidth(float width)
```

Function sets the width of polyline map object.

##### Parameters
 * `width` — width of the polyline object in meters

### Function setVisible
```java
public void setVisible(boolean visible)
```
Function is used for setting the visibility of polyline object on the map.

### Function setColor
```java
public void setColor(float red, float green, float blue, float alpha)
```

Function is used for setting the color of map object.

##### Parameters
 * `red` — red color in range 0..1.
 * `green` — green color in range 0..1.
 * `blue` — blue color in range 0..1.
 * `alpha` — alpha color in range 0..1.
