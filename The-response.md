# The response

The config decides where the body lives; the accessors hide that, and every accessor
returns a Promise regardless of where it is. On top sit the fields a fetch `Response`
offers first: `status`, `ok`, `headers` and `url`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/response-dark.svg">
  <img alt="Without path, fileCache or key the body is held in memory as utf8 when the bytes decode as UTF-8 and base64 otherwise; with path, fileCache, key or the download manager it is written to a file and res.path() names it." src="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/response-light.svg">
</picture>

`res.type` says which of the three forms the body took: `'utf8'`, `'base64'` or `'path'`.
The in-memory choice is made from the bytes, not from the Content-Type: text that happens
to be valid UTF-8 arrives as `'utf8'`, anything else as `'base64'`. (`respType` in the
response info is what the Content-Type said: `text`, `json` or `blob`.) The request header
`RNFB-Response` set to `'base64'` or `'utf8'` forces one form on Android and iOS; the
library reads it and does not send it. Windows always keeps an in-memory body as text, so
download binary data to a file there.

`config({auto: true})` writes a binary response to a cache file, as `fileCache` does, and
keeps text and JSON in memory; `binaryContentTypes` lists Content-Type fragments that
count as binary. The README's config table says what each platform does with them.

With `config({path})` an HTTP error body is what was written to the file, so check
`res.ok` before using the file.

## What each accessor does

`status`, `ok` (200..299), `headers` (names in lower case) and `url` (the URL after
redirects, or `undefined`) come from the response info whatever the body type;
`info()` returns the whole `respInfo`. The body accessors depend on where the body is:

| Accessor | `type 'utf8'` (text in memory) | `type 'base64'` (bytes in memory) | `type 'path'` (a file) |
|---|---|---|---|
| `text()` | the string, a leading byte order mark dropped | decoded to bytes, then UTF-8 decoded in JS | the file read as base64 and decoded in JS, so an embedded NUL survives on iOS too |
| `json()` | `JSON.parse(await text())` | `JSON.parse(await text())` | `JSON.parse(await text())` |
| `base64()` | the UTF-8 bytes, encoded | the string | `fs.readFile(path, 'base64')` |
| `array()` · `arrayBuffer()` | the UTF-8 bytes, 0..255 | the decoded bytes | `fs.readFile(path, 'ascii')` |
| `path()` | `null` | `null` | the path (synchronous) |
| `flush()` | resolves, nothing to do | resolves, nothing to do | `fs.unlink(path)` |
| `readFile(encoding)` · `readStream(encoding)` | rejects `EINVAL` | rejects `EINVAL` | forwards to `fs` |
| `session(name)` | throws `EINVAL` | throws `EINVAL` | `fs.session(name).add(path)` (synchronous) |

`text()`, `json()` and `base64()` used to return a value for an in-memory body and a
Promise for a file, so code worked or broke depending on `config()`. They always return a
Promise now; `await` them.

```js
const res = await config({fileCache: true}).fetch('GET', 'https://example.com/report.pdf');
if (!res.ok) {
    await res.flush();
    throw new Error(`HTTP ${res.status}`);
}
await open.file(res.path(), {mime: 'application/pdf'});
```

## The response info

`res.info()` (also `res.respInfo`) holds `taskId`, `state`, `status`, `headers`,
`redirects` (every URL a redirect went through), `respType` (`text`, `json` or `blob`,
from the Content-Type), `rnfbEncode` (the same value as `res.type`) and `timeout`
(`true` when the request timed out). The `stateChange` handler receives the same object
when the headers arrive.

The reference is in the README under
[The response](https://github.com/RonRadtke/react-native-blob-util#the-response) and
[Download to a file](https://github.com/RonRadtke/react-native-blob-util#download-to-a-file).
