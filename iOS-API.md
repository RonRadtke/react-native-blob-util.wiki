# RNFetchBlob.ios

- [openDocument](#user-content-iosopendocumentpathstring)
- [previewDocument](#user-content-iospreviewdocumentpathstring)

## ios.previewDocument(path:string)

`0.10.0`

Open a file in [UIDocumentInteractionController](https://developer.apple.com/reference/uikit/uidocumentinteractioncontroller), this is the default document viewer of iOS, supports several kinds of files. On Android, there's an similar method [android.actionViewIntent](https://github.com/wkh237/react-native-fetch-blob/wiki/Android-API#user-content-actionviewintent).

### path:string 

This is a required field, the path to the document. The path should **NOT** contains any scheme prefix.


```js

RNFetchBlob.ios.previewDocument(pathToLocalFile)

```

## ios.openDocument(path:string)

`0.10.0`

Show options menu for interact with the file.

<img src="https://raw.githubusercontent.com/wkh237/react-native-fetch-blob/master/img/action-menu.png" width="300"/>

### path:string 

This is a required field, the path to the document. The path should **NOT** contains any scheme prefix.

```js

RNFetchBlob.ios.openDocument(pathToLocalFile)

```
