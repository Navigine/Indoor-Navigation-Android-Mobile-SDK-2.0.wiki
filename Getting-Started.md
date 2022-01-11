To start using Navigation library in your project you should do the following steps.

##### Step 1
Register on http://client.navigine.com, create a location and get your personal security key in the profile (it has the form 16 hexadecimal digits: `XXXX-XXXX-XXXX-XXXX`).

##### Step 2
Download "[[libnavigine.aar|https://github.com/Navigine/Android-SDK-2.0/blob/master/libs/libnavigine.aar]]" and add it to the Android project. For Android Studio users [this page](https://developer.android.com/studio/projects/android-library#AddDependency) may be useful.

##### Step 3
Initialize Navigation library in your code **before** any other library functions are called:
```java
// Initialize Navigine library
Navigine.initialize(Context);

// Set user hash and server before getting the instance of [[NavigineSdk|class-NavigineSdk]]

NavigineSdk.setUserHash(mUserHash); // your user hash from the server
NavigineSdk.setServer(mLocationServer); // your server url (by default `https://api.navigine.com`)
NavigineSdk mNavigineSdk = NavigineSdk.getInstance();
```

If `mNavigineSdk` is null than library is not initialized and cannot be used. This generally happens in one of the following cases:
 * Android SDK version is less than 21;
 * Android device doesn't support Bluetooth 4.0;
 * CPU architecture is not supported yet.

##### Step 4

Get instance of [[LocationManager|class-LocationManager]], set [[LocationListener|class-LocationListener]] and download a location archive from the server using the following (or similar) code:

```java
LocationManager mLocationManager = mNavigineSdk.getLocationManager();
mLocationManager.addLocationListener(new LocationListener() {
  @Override
  public void onLocationLoaded(Location location) {
     // do smth with location
  }

  @Override
  public void onDownloadProgress(int progress, int total) {
     // do smth with location download progress
  }

  @Override
  public void onLocationFailed(Error error) {
     // do smth if error occurs during downloading location
  }
});

mLocationManager.setLocation(/* your location id */);
```

##### Step 5
If location archive was successfully loaded you can start navigation (see [[NavigationManager|Class-NavigationManager]] for details). You can set the [[LocationView|Class-LocationView]] and it will display your position, or you can use [[NavigationManager|Class-NavigationManager]] and get updates about your position through [[PositionListener|Class-PositionListener]].
```java
NavigationManager mNavigationManager = mNavigineSdk.getNavigationManager();
mNavigationManager.addPositionListener(new PositionListener() {
  @Override
  public void onPositionUpdated(Position position) {
     // do smth with position
  }

  @Override
  public void onPositionError(Error error) {
     // do smth if error occurs during downloading location
  }
});
```
##### Step 6
Add following code in layout xml file
```xml
    <com.navigine.view.LocationView
        android:id="@+id/location_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent">
```

#### Step 7 

Use LocationView in your code

``` java

public class NavigationFragment extends Fragment {
    LocationView mLocationView;
    LocationManager mLocationManager
    IconMapObject mPosition = null;


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        mLocationView = view.findViewById(R.id.location_view);
        mPosition = locationView.getLocationViewController().addIconMapObject();
        mPosition.setSize(30, 30);
        mPosition.setBitmap(BitmapFactory.decodeResource(getResources(), R.drawable.blue_dot));

        mLocationManager = mNavigineSdk.getLocationManager();
        mLocationManager.addLocationListener(new LocationListener() {
          @Override
          public void onLocationLoaded(Location location) {
             locationView.getLocationViewController().setSublocationId(location.getSublocations().get(0).getId());
          }

          @Override
          public void onDownloadProgress(int progress, int total) {
             // do smth with location download progress
          }

          @Override
          public void onLocationFailed(Error error) {
             // do smth if error occurs during downloading location
          }
      });
    }

mLocationView.getLocationViewController().setSublocationId(sublocation.getId());

}

````