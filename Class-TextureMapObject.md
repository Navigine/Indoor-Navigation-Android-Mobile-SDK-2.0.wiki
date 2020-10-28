TextureMapObject class is used for showing texture objects on the map.

Referenced from: [[LocationView|Class-LocationView]].

## Public methods

### Function setPosition
```java
public void setPosition(Point point)
```

Function sets the position of texture object on the map.

##### Parameters
 * `point` — x and y metric coordinates.

### Function getPosition
```java
public Point getPosition()
```

Function returns the position of texture object on the map.

##### Return value
X and y metric coordinates of texture object.

### Function setSize
```java
public void setSize(float width, float height)
```

Function sets the size of texture object on the map.

##### Parameters
 * `width` — width of texture object in metric coordinates. (You should know the size of base location view image, for fitting the screen)
 * `height` — height of texture object in metric coordinates. (You should know the size of base location view image, for fitting the screen)

### Function getWidth
```java
public float getWidth()
```

Function returns the width of texture map object.

##### Return value
Width of texture in metric coordinates.

### Function getHeight
```java
public float getHeight()
```

Function returns the height of texture map object.

##### Return value
Height of texture in metric coordinates.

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

Function is used for setting the visibility of texture object on the map.

##### Parameters
 * `visibility` — visibility of texture map object on screen.

### Function setTexture
```java
public void setTexture(byte[] data, int imageWidth, int imageHeight)
```

Function is used for setting the texture data and its width and height into texture map object.

##### Parameters
 * `data` — byte array of image data.
 * `imageWidth` — width of image which should be shown in texture map object.
 * `imageHeight` — height of image which should be shown in texture map object.
