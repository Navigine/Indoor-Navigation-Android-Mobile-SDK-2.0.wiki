Location class is used for storing location parameters: identifier, version,
name, a list of sublocations, etc. Location instance can be obtained from [[LocationManager|class-LocationManager]]
using [[LocationListeners'|class-LocationListener]] callback, when the location is loaded.

Referenced from: [[LocationManager|Class-LocationManager]].

## Public methods

### Function getId
```java
public abstract int getId();
```

Function returns location's identifier.

### Function getVersion
```java
public abstract int getVersion();
```

Function returns location's version.

### Function getName
```java
public abstract String getName();
```

Function returns location's name.

### Function getDescript
```java
public abstract String getDescript();
```

Function returns location's description.

### Function getSublocations
```java
public abstract ArrayList<Sublocation> getSublocations();
```

Function returns list of sublocations (see [[Sublocation|Class-Sublocation]] class).

### Function getCategories
```java
public abstract ArrayList<Category> getCategories();
```

Function returns list of venue categories defined for the location (see [[Category|Class-Category]] class).

### Function getSublocationById
```java
public Sublocation getSublocationById(int id)
```
Function is used for obtaining a sublocation with the specified identifier from the current location.

##### Parameters
 * `id` — the sublocation identifier.

##### Return value
The [[Sublocation|Class-Sublocation]] of the current location with the specified
identifier, if it exists. If sublocation with the specified identifier doesn't
exist, function returns `null`.

### Function getCategoryById
```java
public Category getCategoryById(int id)
```
Function is used for obtaining a category with the specified identifier from the current location.

##### Parameters
 * `id` — the category identifier.

##### Return value
The [[Category |Class-Category]] of the current location with the specified
identifier, if it exists. If category with the specified identifier doesn't
exist, function returns `null`.
