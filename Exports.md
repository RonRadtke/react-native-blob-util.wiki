# Default and named exports

The package has one default export that holds everything, and named exports for the
same objects. Either import style reaches the same nine objects; code that moves to
named imports has already left the pre-1.0 namespaces behind, because those exist only
on the default export.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/exports-dark.svg">
  <img alt="Two overlapping sets: the default export and the named exports share fetch, config, session, fs, open, media, wrap, base64 and CanceledFetchError; android, ios and MediaCollection exist only on the default export; FetchBlobResponse, URIUtil, getUUID and the types only as named exports." src="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/exports-light.svg">
</picture>

```js
import ReactNativeBlobUtil from 'react-native-blob-util';
const res = await ReactNativeBlobUtil.fetch('GET', 'https://example.com/data.json');

import {fetch, config, fs, open, media, wrap, session, base64} from 'react-native-blob-util';
const same = await fetch('GET', 'https://example.com/data.json');
```

| Where | What |
|---|---|
| both | `fetch`, `config`, `session` (the same function as `fs.session`), `fs`, `open`, `media`, `wrap` (the same as `URIUtil.wrap`), `base64` (the [base-64](https://github.com/mathiasbynens/base64) package), `CanceledFetchError` |
| default export only | `android`, `ios`, `MediaCollection`: the namespaces from before 1.0. Every member warns once and forwards to `open.*`, `media.*` or `fs.*`, keeping its old platform scope and its old resolved value. See [Migrating from 0.x](Migrating-from-0.x). |
| named exports only | the class `FetchBlobResponse`, `URIUtil`, `getUUID`, and the types: `ErrorCode`, `CodedError`, `FetchError`, `ReactNativeBlobUtilConfig`, `ReactNativeBlobUtilResponseInfo`, `ReactNativeBlobUtilStat`, `ReactNativeBlobUtilDf`, `Encoding`, `StatefulPromise`, `Methods`, `RequestBody`, … |

`index.d.ts` is the package's one typed surface. Every runtime method is declared there,
and every declaration exists at runtime; `tests/unit/types.test.js` compiles it together
with a sample that calls every declared API.

Note that `import {fetch}` shadows the global `fetch` in that module, and the two take
different arguments (the method comes first here). Alias it if the module also uses the
global one: `import {fetch as rnFetch} from 'react-native-blob-util'`.
