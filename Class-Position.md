Position class describing user's position.

Referenced from: [[PositionListener|Class-PositionListener]].

## Public methods

### Function getPoint
```java
public GlobalPoint getPoint()
```

Function returns position in WGS84 coordinates.

### Function getAccuracy
```java
public double getAccuracy()
```

Function returns position accuracy in meters.

### Function getHeading
```java
public Double getHeading()
```

Function returns angle of rotation about the -Z axis (in radians).
This value represents the angle between the device's Y
axis and the magnetic north pole. When facing north, this
angle is 0, when facing south, this angle is pi.
Likewise, when facing east, this angle is pi/2, and
when facing west, this angle is -pi/2. The range of
values is [-pi, pi].

### Function getLocationPoint
```java
public LocationPoint getLocationPoint()
```

Function returns position in metrics coordinates at calculated location and sublocation.

### Function getLocationHeading
```java
public Double getLocationHeading()
```

Function returns value similiar to `heading` but with respect to `sublocation north` (top of the image)
