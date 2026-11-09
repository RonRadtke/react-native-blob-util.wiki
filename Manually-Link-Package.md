React Native's autolinking links react-native-blob-util on both platforms, so there is
nothing to link by hand. This page covers the two cases where you still touch it.

### iOS

Run `pod install` in your app's `ios` folder after installing or upgrading the package.
On React Native 0.87 and newer, Swift Package Manager autolinking works as well (1.1.0 and
newer; on React Native 0.88 from 1.1.1).

There is no Xcode project to drag into your app: `ios/ReactNativeBlobUtil.xcodeproj` was
removed in 1.0, and it had stopped matching the sources long before that. Linking through
CocoaPods or Swift Package Manager is the only supported way.

### Android

Autolinking registers the package. If your app turns autolinking off for this library and
registers packages itself, the names are:

`android/settings.gradle`

```gradle
include ':react-native-blob-util'
project(':react-native-blob-util').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-blob-util/android')
```

`android/app/build.gradle`

```gradle
dependencies {
    implementation project(':react-native-blob-util')
}
```

`MainApplication.kt`

```kotlin
import com.ReactNativeBlobUtil.ReactNativeBlobUtilPackage

// in getPackages():
add(ReactNativeBlobUtilPackage())
```

The class keeps its name and its no-argument constructor in 1.x, so a `MainApplication.java`
that registers `new ReactNativeBlobUtilPackage()` keeps compiling.

Older versions of this page used the names of react-native-fetch-blob (`RNFetchBlobPackage`,
`:react-native-fetch-blob`), the project this one was forked from. They never applied to
react-native-blob-util.

> Still stuck? See [Trouble Shooting](Trouble-Shooting) or [open an issue](https://github.com/RonRadtke/react-native-blob-util/issues/new).
