# Platform support

Platform scope is a property of the call, not of the namespace. A call a platform cannot
make rejects with an `Error` whose `code` is `ENOTSUP`, before touching native. Options a
platform does not read are simply ignored.

| Call | Android | iOS | Windows | Note |
|---|:-:|:-:|:-:|---|
| `fetch`, `config`, the core of `fs`, streams, sessions | yes | yes | yes | one behaviour; Migration.md lists what was aligned |
| a binary response held in memory (no `path`, no `fileCache`) | `'base64'` | `'base64'` | `'utf8'` | Windows reads the body as a string; use `path` or `fileCache` for binary downloads there |
| `fs.hash(path, 'sha224')` | yes | yes | rejects | WinRT has no SHA-224 |
| `fs.sdCardDir` · `fs.sdCardApplicationDir` | yes | ENOTSUP | ENOTSUP | |
| `fs.excludeFromBackup` · `fs.appGroupDir` | ENOTSUP | yes | ENOTSUP | |
| `fs.appGroupDirSync` | `""` | yes | `""` | synchronous, so it cannot reject |
| `open.file` · `open.chooser` | yes (`mime`, `title`) | yes (`scheme`) | ENOTSUP | one options object; each platform reads its key. `ENOAPP` on Android when no app can open the file |
| `open.optionsMenu` | ENOTSUP | yes | ENOTSUP | UIDocumentInteractionController's options menu |
| `open.pick` | yes | ENOTSUP | ENOTSUP | resolves `null` when the user cancels; `EBUSY` while a picker is already open |
| `media.*` (all seven calls) | yes | ENOTSUP | ENOTSUP | MediaStore, the Downloads app, the media scanner |
| `config({android: {…}})` · `config({ios: {…}})` | reads `android` | reads `ios` | ignored | options, not calls: never ENOTSUP |
| a `content://` URI in `ls`, `mv`, `mkdir`, `createFile`, `writeFile`, or as a `slice` destination | ENOTSUP | – | – | these take file paths only; `fs.cp(uri, path)` first |

## content:// URIs on Android

A `content://` URI is never turned into a file path. `readFile`, `readStream`, `hash`,
`cp` (source and destination), `writeStream`, `stat`, `exists`, `unlink`, `media.write`,
`media.copyToMediaStore` and uploads of `wrap(uri)` go through `ContentResolver`, and the
provider decides. A URI the provider refuses rejects `EACCES`. `stat` of a content URI
reports what the provider reports and gives the URI itself as `path`.

Before 1.0 the URI was resolved to a path and opened with the app's own rights, so a URI
another app shared could name any file the app can read or delete, including its private
files. The README explains the consequences under
[content:// URIs on Android](https://github.com/RonRadtke/react-native-blob-util#content-uris-on-android).

## Differences that stay

Two network-level differences are documented rather than aligned: a URL without a host
(`http://`) is `EINVAL` on Android, which rejects it before connecting, and `ECONNREFUSED`
on iOS, which tries to connect; and only iOS puts `rnfbEncode` on the first
`stateChange`.

One difference cannot be aligned from the JavaScript side: a string resolved by a native
module on iOS stops at the first NUL byte, so `fs.readFile(path, 'utf8')` of content
holding a NUL returns everything up to it. `base64` and `ascii` are unaffected, and are
how to read a file that is not text.
