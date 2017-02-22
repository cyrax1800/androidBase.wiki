Android Base

## Yang disediakan

- [RecyclerView](https://github.com/cyrax1800/androidBase/wiki/Reycler-View)
- [Permission](Permission)
- [Retrofit](retrofit)
- [Realm database](realm)

## Settingan penggunaan

- Copykan folder base pada root project kalian
- Copykan folder assets pada folder app->src->main kalian.
- silahkan edit settingan json pada folder assets tersebut.
- pada gradle project tambahkan pada buildscript kalian  
  
    `buildscript {`  
    `    repositories {`  
    `        jcenter()`  
    `        mavenCentral()`  
    `    }`  
    `    dependencies {`  
    `        classpath "io.realm:realm-gradle-plugin://CurrentVersion"`  
    `        classpath "com.jakewharton:butterknife-gradle-plugin://CurrentVersion"`  
    `    }`  
    `}`  
- serta tambahkan 

    `ext {`  
    `    compileSdkVersion = 25`  
    `    buildToolsVersion = "25.0.2"`  
    `    googlePlayServicesVersion = '9.0.2'`  
    `    supportLibraryVersion = '25.1.0'`  
    `    butterKnifeVersion = '8.5.1'`  
    `    retrofitVersion = '2.1.0'`  
    `}`

    Sesuaikan dengan versi yang ingin anda gunakan

- Pada gradle app tambahkan  
  
    `compile project(':base')`  
    `compile "com.android.support:appcompat-v7:${rootProject.supportLibraryVersion}"`  
    `annotationProcessor "com.jakewharton:butterknife-compiler:${rootProject.butterKnifeVersion}"`  


## Strutuk folder
     project-folder
         app
            src
               main
                   assets
         base