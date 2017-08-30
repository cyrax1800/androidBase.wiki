# Android Base
A base for helping development in Android java.

## Provides
- [Check Permission](Permission)
- [REST API Retrofit](REST-API-Retrofit)
- [Realm database](realm)
- [Butterknife](butterknife)
- [Fast Adapter](fastadapter), inspirated from [Mikepenz,FastAdapter](https://github.com/mikepenz/FastAdapter)
- [Endless RecyclerView](https://github.com/cyrax1800/androidBase/wiki/Reycler-View)

## PreRequest
### Import to existed project
- Copy Base library folder to rootProject.
- Copy folder assets to your `app/src/main`.
- Edit `settings.gradle` by adding `include ':base'`
- Edit Settings.json as your wish.  
  `clientId` and `clientSecret` is used with JWT Token
```JSON
{
    "usingRealmDatabase": false,
    "realmDatabaseName": "YOUR_DATABASE_NAME",
    "realmDatabaseSchemaVersion": 0,
    "usingSharedPreference": false,
    "sharedPreferenceName": "YOUR_SHARED_PREFERENCE_NAME",
    "usingRetrofitAPI": false,
    "retrofitAPIUrl": "YOUR_ROOT_API_URL",
    "clientID":2, //Use for JWT Token
    "clientSecret": "YOUR_SECRET_CLIENT_KEY"
}

```
- Add dependecies on your Top-level build gradle  
  Manually adjust the version from your project.
```gradle
    buildscript {
        repositories {
            jcenter()
            mavenCentral()
        }
        dependencies {
            classpath "io.realm:realm-gradle-plugin:/*CurrentVersion*/"
            classpath "com.jakewharton:butterknife-gradle-plugin:/*CurrentVersion*/"
        }
    }
...
ext {
    compileSdkVersion = 25
    buildToolsVersion = '25.0.2'
    googlePlayServicesVersion = '9.0.2'
    supportLibraryVersion = '25.1.0'
    butterKnifeVersion = '8.5.1'
    retrofitVersion = '2.1.0'
}
```

- Add dependecies on app build.gradle
```gradle
apply plugin: 'realm-android'
...
dependencies {
    ...
    compile project(':base')
    compile "com.android.support:appcompat-v7:${rootProject.supportLibraryVersion}"
    annotationProcessor "com.jakewharton:butterknife-compiler:${rootProject.butterKnifeVersion}" 
    ...
}
```
- Add Aplication class to AndroidManifext.xml
```xml
   ...
   <application 
      ...
      android:name="base.BaseApplication"> <!-- you can use your application and extends BaseApplication -->
   ...
```

## Folder Structure
```
├── project-folder/
│   ├── app
│   │   ├── src
│   │   │   ├── main
│   │   │   │   ├── assets
│   │   │   │   │   ├── settings.json
│   ├── base
``