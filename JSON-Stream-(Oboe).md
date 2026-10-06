> **This page describes the API before 1.0** (up to 0.25, under the RNFetchBlob names). For 1.0 see [Home](Home), the [README](https://github.com/RonRadtke/react-native-blob-util#readme) and [Migrating from 0.x](Migrating-from-0.x).

After `0.10.0`, our library supports `JSON stream`, it's a wrapper of [Oboe](http://oboejs.com) which created by @jimhigson. Generally you can create a JSON stream from a `file` or `HTTP(S)` address. 

## Usage

```js

const JSONStream = RNFetchBlob.JSONStream

// from remote JSON 
JSONStream('http://example.com/large-json.json')
.node('*', () => { /* handle node */ })
.fail((err) => { /* handling error */ })

// from file system
JSONStream(RNFetchBlob.wrap('/path/to/a/json/file.json'))
.node('*', () => { /* handle node */ })
.fail((err) => { /* handling error */ })

```

See [Oboe.js](http://oboejs.com)