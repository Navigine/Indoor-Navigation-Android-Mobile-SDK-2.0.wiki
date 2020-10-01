Sublocation class is used for storing sublocation parameters: identifier, name,
width, heigth, etc. The list of sublocations for the current location
can be obtained from Location class using public method [[Location.getSublocations|Class-Location#function-getsublocations]].

Referenced from: [[Location|Class-Location]].

## Public methods

### Function getId
```java
public int getId()
```

Function returns the sublocation's identifier.

### Function getLocation
```java
public int getLocation()
```

Function returns the location's identifier.

### Function getName
```java
public String getName()
```

Function returns the sublocation's name.

### Function getWidth
```java
public float getWidth()
```

Function returns the sublocation's width (in meters).

### Function getHeight
```java
public float getHeight()
```

Function returns the sublocation's height (in meters).

### Function getAzimuth
```java
public float getAzimuth()
```

Function returns the sublocation's azimuth angle (in degrees, clockwise).

### Function getImageId
```java
public String getImageId()
```

Function returns the image id, which could be used for getting [[Image|Class-Image]] using [[ResourceManager|Class-ResourceManager]].

### Function getBeacons
```java
public ArrayList<Beacon> getBeacons()
```

Function returns the list of beacons, attached to this sublocation (see [[Beacon|Class-Beacon]] class).

### Function getEddystones
```java
public ArrayList<Eddystone> getEddystones()
```

Function returns the list of eddystones, attached to this sublocation (see [[Eddystone|Class-Eddystone]] class).

### Function getWifis
```java
public ArrayList<Wifi> getWifis()
```

Function returns the list of wifis, attached to this sublocation (see [[Wifi|Class-Wifi]] class).

### Function getReferencePoints
```java
public ArrayList<ReferencePoint> getReferencePoints()
```

Function returns the list of reference points, attached to this sublocation (see [[ReferencePoint|Class-ReferencePoint]] class).


### Function getVenues
```java
public ArrayList<Venue> getVenues()
```

Function returns the list of venues, attached to this sublocation (see [[Venue|Class-Venue]] class).

### Function getZones
```java
public ArrayList<Zone> getZones()
```

Function returns the list of zones from this sublocation (see [[Zone|Class-Zone]] class).

### Function localToGlobal
```java
public GlobalPoint localToGlobal(LocationPoint lp)
```

Function is used for converting the local sublocation coordinates to the global
geographic coordinates (latitude and longitude) using the geographic binding of
the sublocation.

##### Parameters
 * `lp` — the sublocation local point.

##### Return value

Global point — the geographical latitude and longitude, corresponding to the specified position within the sublocation.

### Function globalToLocal
```java
public LocationPoint globalToLocal(GlobalPoint gp)
```

Function is used for converting the global geographic coordinates (latitude and longitude)
to the local sublocation coordinates (x and y) using the geographic binding of the sublocation.

##### Parameters
 * `gp` — the global point.

##### Return value

The location point within the sublocation corresponding to the specified global point.

### Function getVenueById
```java
public Venue getVenueById(int id)
```

##### Parameters
 * `id ` — the identifier of the venue.

##### Return value

Function returns the venue (within the current sublocation) with the specified identifier or `null` if no such venue exists.

### Function getZoneById
```java
public Zone getZoneById(int id)
```

##### Parameters
 * `id ` — the identifier of the zone.

##### Return value

Function returns the zone (within the current sublocation) with the specified identifier or `null` if no such zone exists.