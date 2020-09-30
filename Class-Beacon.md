Beacon class is used for storing beacons ([[iBeacons|https://en.wikipedia.org/wiki/IBeacon]]).

Referenced from: [[Sublocation|Class-Sublocation]].

## Public methods

### Function getLocationId
```java
public int getLocationId()
```

Function returns the beacon's location identifier.

### Function getSubLocationId
```java
public int getSubLocationId()
```

Function returns the beacon's sublocation identifier.

### Function getMajor
```java
public int getMajor()
```

Function returns the beacon's major value.

### Function getMinor
```java
public int getMinor()
```

Function returns the beacon's minor value.

### Function getUuid
```java
public String getUuid()
```

Function returns the beacon's uuid.

### Function getName
```java
public String getName()
```

Function returns the beacon's name.

### Function getPoint
```java
public Point getPoint()
```

Function returns the beacon's X and Y coordinates in meters as Point (within the sublocation).

### Function getPower
```java
public int getPower()
```

Function returns the beacon's power.