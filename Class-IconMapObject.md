IconMapObject class is used for showing icon objects on the map.

Referenced from: [[LocationView|Class-LocationView]].

## Public methods

### Functions setPosition / setPositionAnimated
```java
public boolean setPosition(LocationPoint point)
```

Function sets the position of icon object on the map.

##### Parameters
 * `point` — location point in metric coordinates.

##### Return value
* `true` if success `false` if smth was wrong

```java
public boolean setPositionAnimated(LocationPoint point, float duration, AnimationType type)
```

Function sets the position of icon object on the map with animation

##### Parameters
 * `point` — location point in metric coordinates.
 * `duration` — animation duration in sec
 * `type` — [[AnimationType|AnimationType]] type of animation

##### Return value
* `true` if success `false` if smth was wrong


### Function setSize
```java
public boolean setSize(float width, float height);
```

Function sets the size of icon object in pixels.

##### Parameters
 * `width` — width of the icon object in pixels
 * `height` — height of the icon object in pixels

### Function setVisible
```java
public void setVisible(boolean visible)
```
Function is used for setting the visibility of circle object on the map.

### Function setBitmap
```java
public void setBitmap(android.graphics.Bitmap bitmap)
```

Function is used for setting bitmap of map object.

##### Parameters
 * `bitmap` — android.graphics.Bitmap raster object 
