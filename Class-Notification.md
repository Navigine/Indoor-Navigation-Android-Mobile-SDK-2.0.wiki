Notification class is used for working with the notifications and storing its data.

Referenced from: [[NotificationListener|Class-NotificationListener]].

## Public methods

### Function getId
```java
public int getId()
```

Function returns the notification's identifier.

### Function getTitle
```java
public String getTitle()
```
Function returns the notification's title.

### Function getContent
```java
public String getContent()
```

Function returns the notification's content description.

### Function getImageId
```java
public String getImageId()
```

Function returns the notification's image id, which could be used for getting [[Image|Class-Image]] using [[ResourceManager|Class-ResourceManager]].


## Usage example


```java

public class MyApp extends Application {
    public static LocationManager mLocationManager = null;
    public static NotificationManager mNotificationManager = null;

...

    @Override
    public void onCreate() {
        super.onCreate();
        NavigineSdk.setUserHash("0000-0000-0000-0000");
        NavigineSdk.setServer("https://api.navigine.com");
        mNavigineSdk = NavigineSdk.getInstance();
        mLocationManager = mNavigineSdk.getLocationManager();
        mLocationManager.setLocationId(12345);
        mNotificationManager = mNavigineSdk.getNotificationManager(mLocationManager);

        mNotificationManager.addNotificationListener(new NotificationListener() {
            @Override
            public void onNotificationLoaded(Notification notification) {
                Log.d("Notification", "onNotificationReceived: " + notification.getTitle());
            }

            @Override
            public void onNotificationFailed(Error error) {
                Log.d("Notification", "onNotificationFailed: " + error.getMessage());
            }
        });

...
```

## Notifications in background

* Request `ACCESS_BACKGROUND_LOCATION` and `FOREGROUND_SERVICE` permissions
* Add foreground service to your app
* Call `Navigine.setMode(Navigine.Mode.BACKGROUND);` when your app goes to background
* Call `Navigine.setMode(Navigine.Mode.NORMAL);` when your app goes to foreground

P.S Check [NavigineDemo](https://github.com/Navigine/Indoor-Navigation-Android-Mobile-SDK-2.0/tree/master/NavigineDemo) how to do it correct
