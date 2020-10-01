Venue class is used for storing location venues.

Referenced from: [[SubLocation|Class-SubLocation]].

## Public methods

### Function getId
```java
public int getId()
```

Function returns the venue's identifier.

### Function getLocationId
```java
public int getLocationId()
```

Function returns the venue's location identifier.

### Function getSublocationId
```java
public int getSublocationId()
```

Function returns the venue's sublocation identifier.

### Function getName
```java
public String getName()
```

Function returns the venue's name.

### Function getPhone
```java
public String getPhone()
```

Function returns the venue's telephone number.

### Function getImageId
```java
public String getImageId()
```

Function returns the venue's image id, which could be used for getting [[Image|Class-Image]] using [[ResourceManager|Class-ResourceManager]].

### Function getAlias
```java
public String getAlias()
```

Function returns the venue's alias name (external identifier).

### Function getDescript
```java
public String getDescript()
```

Function returns the venue's description.

### Function getCategoryId
```java
public int getCategoryId()
```

Function returns the venue's category id (see class [[Category|Class-Category]]).

### Function getPoint
```java
public Point getPoint()
```

Function returns the venue's X and Y coordinates in meters as Point (within the sublocation).