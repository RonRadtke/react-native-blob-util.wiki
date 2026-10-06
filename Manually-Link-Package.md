> **This page describes the API before 1.0** (up to 0.25, under the RNFetchBlob names). For 1.0 see [Home](Home), the [README](https://github.com/RonRadtke/react-native-blob-util#readme) and [Migrating from 0.x](Migrating-from-0.x).

## Index

- [Link Android Package](#user-content-link-android-package)
- [Link IOS Package](#user-content-link-ios-package)

### General
If you're using RN 0.60 or higher, manuall linking should not be required anymore.

### Link Android Package

Open `android/app/build.gradle`, add this line

```diff
dependencies {
    ...
+    compile project(':react-native-fetch-blob')                                                                      
}
```

Open `android/settings.gradle`, and add these lines which will add RNFetchBlob Android project dependency to your app.

```diff
include ':app'      
+ include ':react-native-fetch-blob'                                                                                                  
+ project(':react-native-fetch-blob').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-fetch-blob/android')                        
```

Add these lines to `MainApplication.java`, so that RNFetchBlob package becomes part of react native package.

```diff
...
+ import com.RNFetchBlob.RNFetchBlobPackage;                                                                                 
...
protected List<ReactPackage> getPackages() {
      return Arrays.<ReactPackage>asList(
          new MainReactPackage(),
+          new RNFetchBlobPackage()                                                                                         
      );
    }
  };
...
```

For projects < 0.28

React Native has changed OkHttp version in 0.27, if your project is older than 0.28 you have to explicitly specify OkHttp version in `node_modules/react-native-fetch-blob/android/build.gradle`

```diff
dependencies {
    compile 'com.facebook.react:react-native:+'
+    compile 'com.squareup.okhttp3:okhttp:3.4.1'                                                                                           
-    //{RNFetchBlob_PRE_0.28_DEPDENDENCY}                                                                         
}

```

> If you still having problem on installing this package, please check the [trouble shooting page](https://github.com/RonRadtke/react-native-blob-util/wiki/Trouble-Shooting) or [file an issue](https://github.com/RonRadtke/react-native-blob-util/issues/new)

### Link IOS Package

Open Xcode expand your project in the navigator and right-click `Libraries`, select `Add files to ..`

![](https://github.com/RonRadtke/react-native-blob-util/blob/master/img/ios-1.png)

Select `node_modules/react-native-fetch-blob/ios/RNFetchBlob.xcodeproj`

![](https://github.com/RonRadtke/react-native-blob-util/blob/master/img/ios-2.png)

Click your project in navigator, select your project in **TARGET**, then click `General`

![](https://github.com/RonRadtke/react-native-blob-util/blob/master/img/ios-3.png)

Click `+ sign` under **Linked Frameworks and Libraries**

![](https://github.com/RonRadtke/react-native-blob-util/blob/master/img/ios-4.png)

Select and add `libRNFetchBlob.a`

![](https://github.com/RonRadtke/react-native-blob-util/blob/master/img/ios-5.png)
