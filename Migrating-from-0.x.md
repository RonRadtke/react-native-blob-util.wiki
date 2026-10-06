# Migrating from 0.x

[Migration.md](https://github.com/RonRadtke/react-native-blob-util/blob/master/Migration.md)
in the repository lists every change 1.0 makes: the new requirements (New Architecture,
React Native 0.84, Android `minSdk` 24, iOS 15.1), the removed APIs, the values that are
now the same on every platform, the error codes, the request body rules and the Android
`content://` fix. This page covers the one structural change, so that an app knows where
each old name went.

## Platform namespaces become capability namespaces

The old API was grouped by platform: `android.*`, `ios.*`, `MediaCollection.*`, with a few
platform-specific names scattered through `fs` and the config. 1.0 groups by what a call
does, and states the platform scope per call: a call a platform cannot make rejects
`ENOTSUP` (see [Platform support](Platform-support)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/regroup-dark.svg">
  <img alt="Five boxes on the left (android, ios, MediaCollection, old fs names, flat config keys) send their members to four boxes on the right (open, media, fs, config); the arrows carry the number of calls that move." src="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/regroup-light.svg">
</picture>

Every old name still works for this release. It prints one deprecation warning the first
time it is called, forwards to the new call, and keeps the value and the platform scope it
had. Removal is planned for 2.0.

## Where each name went

| Before | 1.0 | Note |
|---|---|---|
| **open** | | |
| `android.actionViewIntent(path, mime)` · `ios.presentPreview(path)` · `ios.previewDocument` | `open.file(path, {mime, scheme})` | `previewDocument` now previews; it used to show the options menu |
| `android.actionViewIntent(path, mime, title)` · `ios.presentOpenInMenu` | `open.chooser(path, {mime, scheme, title})` | |
| `ios.presentOptionsMenu` · `ios.openDocument` | `open.optionsMenu(path, {scheme})` | `openDocument` now opens the menu; it used to preview |
| `android.getContentIntent(mime)` | `open.pick(mime \| {mime})` | resolves `null` when the user cancels, instead of never settling |
| **media** | | |
| `MediaCollection.createMediaFile` / `createMediafile` | `media.createFile(fd, collection)` | |
| `MediaCollection.writeToMediaFile` / `…WithTransform` (and the `Mediafile` spellings) | `media.write(uri, path, {transform})` | the alias keeps resolving `"Success"`; the new call resolves `undefined` |
| `MediaCollection.copyToMediaStore` · `copyToInternal` | `media.copyToMediaStore` · `media.copyToInternal` | the old `copyToInternal` keeps resolving `""` |
| `MediaCollection.getBlob(uri, encoding)` | `media.read(uri, encoding \| {encoding})` | an unknown encoding now rejects `EINVAL` |
| `android.addCompleteDownload(options)` | `media.addDownload(options)` | |
| `android.scanFile(files)` · `fs.scanFile` | `media.scan(files)` | |
| **fs** | | |
| `android.getSDCardDir` · `getSDCardApplicationDir` | `fs.sdCardDir()` · `fs.sdCardApplicationDir()` | the `fs.dirs.SDCardDir` constants stay, deprecated |
| `ios.excludeFromBackupKey(path)` | `fs.excludeFromBackup(path)` | |
| `ios.pathForAppGroup` · `fs.pathForAppGroup` · `syncPathAppGroup` (both) | `fs.appGroupDir(name)` · `fs.appGroupDirSync(name)` | |
| `fs.lstat(path)` | `fs.ls(path, {stats: true})` | `lstat` means "stat without following a link" in Node |
| `fs.readFileWithTransform` · `fs.writeFileWithTransform` | `readFile(path, encoding, {transform: true})` · `writeFile(path, data, encoding, {transform: true})` | |
| **config** | | |
| `transformFile` | `transform` | as in `readFile` and `writeFile` |
| `addAndroidDownloads` · `wifiOnly` · `targetHostIp` | `android: {downloadManager, wifiOnly, targetHostIp}` | |
| `IOSBackgroundTask` | `ios: {backgroundTask}` | |
| **removed** | | |
| `polyfill.*` (Blob, File, XMLHttpRequest, FileReader, Fetch) · `JSONStream` · `response.blob()` · `fetch` of a `ReactNativeBlobUtil-file://` URL · `task.expire` · the config keys `Progress`, `UploadProgress`, `indicator` | gone | Migration.md, "Removed", says what to use instead |

## Three contracts to keep in mind

These hold across the whole 1.0 surface. A change that breaks one reopens a bug that was
fixed on purpose.

1. **JavaScript decides what a request body is.** Native obeys `options.bodyType` and
   infers nothing from a Content-Type or a prefix. The platforms used to guess
   differently. See [Request bodies](Request-bodies).
2. **A `content://` URI is never turned into a file path on Android.** It is opened
   through the provider or the call rejects `ENOTSUP`. Resolving one to a path let a URI
   shared by another app read or delete this app's private files.
3. **A call resolves `undefined` unless it returns something the caller does not already
   have**, and every rejection carries a `code`. A deprecated alias keeps resolving what
   it resolved before.
