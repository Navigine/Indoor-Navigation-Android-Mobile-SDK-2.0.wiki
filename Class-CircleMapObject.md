CircleMapObject class is used for showing circle objects on the map.

Referenced from: [[LocationView|Class-LocationView]].

## Public methods

### Functions setPosition / setPositionAnimated
```java
public boolean setPosition(LocationPoint point)
```

Function sets the position of circle object on the map.

##### Parameters
 * `point` — location point in metric coordinates.

##### Return value
* `true` if success `false` if smth was wrong

```java
public void setPositionAnimated(LocationPoint point, float duration, AnimationType type)
```

Function sets the position of circle object on the map with animation

##### Parameters
 * `point` — location point in metric coordinates.
 * `duration` — animation duration in sec
 * `type` — [[AnimationType|AnimationType]] type of animation

##### Return value
* `true` if success `false` if smth was wrong



### Function getPosition
```java
public Point getPosition()
```

Function returns the position of circle object on the map.

##### Return value
X and y metric coordinates of circle object.

### Function setRadius
```java
public void setRadius(float radius)
```

Function sets the radius of circle object.

##### Parameters
 * `radius` — radius of the circle object on map, should be evaluated considering the fact that location view's width is from -1 to 1.

### Function getRadius
```java
public float getRadius()
```

Function returns the radius of circle object.

##### Return value
Radius of the circle map object.

### Function setData
```java
public void setData(byte[] data)
```

Function sets the data for circle map object which could be used for distinguishing different objects on map.

##### Parameters
 * `data` — byte array of data.

### Function getData
```java
public byte[] getData()
```

Function returns the data attached to the circle object.

##### Return value
Byte array of data.

### Function setEnabled
```java
public void setEnabled(boolean visibility)
```

Function is used for setting the visibility of circle object on the map.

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
