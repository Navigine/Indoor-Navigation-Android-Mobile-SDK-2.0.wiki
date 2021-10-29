LocationVieController class is used to interact and control the LocationView

## Public methods

### Function setSublocationId
```java
public void setSublocationId(int id)
```

Function downloads and selects the specified sublocation.

### Function getTouchInput
```java
public TouchInput getTouchInput()
```

Function is used for getting [[TouchInput class|class-TouchInput]] element for working with gestures and touches.


### Function setDefaultBackgroundColor
```java
public void setDefaultBackgroundColor(float red, float green, float blue, float alpha)
```

Function is used for setting the background color of screen.

##### Parameters
 * `red` — red color in range 0..1.
 * `green` — green color in range 0..1.
 * `blue` — blue color in range 0..1.
 * `alpha` — alpha color in range 0..1.
##### Return value
[[TouchInput class|class-TouchInput]] element.

### Functions addCircleMapObject / removeCircleMapObject
```java
public CircleMapObject addCircleMapObject()
```

Function is used for creating circle map object on location view and getting it.

##### Return value
[[CircleMapObject class|class-CircleMapObject]] element.

```java
public boolean removeCircleMapObject(CircleMapObject circleMapObject)
```

Function is used for removing circle map object from location view

##### Parameters
 * `circleMapObject` — [[CircleMapObject class|class-CircleMapObject]] element.

##### Return value
* `true` - if deletion was successful
* `false` - if smth was wrong