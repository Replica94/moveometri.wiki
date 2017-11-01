# Trip handler
## Content


## How it works

When trip handler is run.
* Takes up starting time.
* Marks up the position in the map.

When trip is running.
* Save user position.

When trip ends.
* Calculate the duration of trip.
* Marks up the position in the map.
* Calculate travel distance using saved geolocation positions when trip ends.

## Required technologies

Google Play Services [Setup guide](https://developers.google.com/android/guides/setup).

### Dependencies

Requires Google Play services SDK. Download it in Android Studio.

Add following lines in AndroidManifest.xml
```android
<application>
    ...
    <meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="YOUR_API_KEY"/>

    ...
</application>
```

Add permission to use API
```android
<manifest>
<uses-permission
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="18" />
    
</manifest>
```

Add following dependencies to build.graddle file.
Using following google play services:
* Location
    * Get locatin of user when timer runs.
* Maps
    * Show map when timer runs.
    * Adds marker for start and end position.
    * Polyline is drawn when user travels during timer run.

```android
apply plugin: 'com.android.application'
    ...

    dependencies {
        compile 'com.google.android.gms:play-services:11.4.2'
        compile 'com.google.android.gms:play-services-location:11.4.2'
        compile 'com.google.android.gms:play-services-maps:11.4.2'
    }

```

### Links

* [Setting up Google Play Service](https://developers.google.com/android/guides/setup)
* [Google Developer Console](https://console.developers.google.com/)
* [Configure Google Maps](https://developers.google.com/maps/documentation/android-api/config)
* [Google Maps with Marker](https://developers.google.com/maps/documentation/android-api/map-with-marker)
* [Google Maps Location](https://developers.google.com/maps/documentation/android-api/location)
* [Google Maps custom Markers](https://developers.google.com/maps/documentation/android-api/marker)
* [Google Maps Shapes - Polyline](https://developers.google.com/maps/documentation/android-api/shapes)