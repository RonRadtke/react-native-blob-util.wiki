# Errors

One shape: every rejection is an `Error` with a `code` from the `ErrorCode` union. A
failed `fetch` adds `respInfo`, the response info received before it failed. A cancelled
`fetch` is a `CanceledFetchError` instance with `code: 'ECANCELED'`. Messages were kept
where they existed, so string matching keeps working; the code is what to match on.

```js
import {config} from 'react-native-blob-util';

try {
    const res = await config({timeout: 10000}).fetch('GET', 'https://example.com/data');
} catch (err) {
    switch (err.code) {
        case 'ETIMEDOUT':      // err.respInfo.timeout is true as well
        case 'ENOTFOUND':
        case 'ECONNREFUSED':
        case 'ENETUNREACH':
            showOffline();
            break;
        case 'ECANCELED':
            break;
        default:
            console.warn(err.code, err.message, err.respInfo);
    }
}
```

## The codes

| Group | Code | Meaning |
|---|---|---|
| file system | `ENOENT` | a file or directory does not exist, or the destination's directory does not |
| | `EISDIR` | a directory where a file was expected |
| | `ENOTDIR` | a file where a directory was expected; the download directory could not be created |
| | `EEXIST` | the file or directory already exists (`mkdir`, `createFile`) |
| | `EACCES` | a `content://` provider refused access (Android) |
| | `EBADF` | the stream is already closed |
| requests | `ETIMEDOUT` | the request timed out (`respInfo.timeout` is also true) |
| | `ENOTFOUND` | the host name could not be resolved |
| | `ECONNREFUSED` | the host refused the connection |
| | `ECONNRESET` | the connection was lost |
| | `ENETUNREACH` | no usable network (Android `wifiOnly` without WiFi; iOS offline) |
| | `ESSL` | the TLS handshake or certificate check failed, including `customCACerts` and `pinnedHosts` rejections |
| | `ECANCELED` | the request was cancelled |
| everywhere | `EINVAL` | an invalid argument: URL, method, header, encoding, a body on `GET`/`HEAD`, an `appendExt` with a separator |
| | `ENOTSUP` | not available on this platform, or a `content://` URI where only a file path works |
| | `EBUSY` | a file picker is already open |
| | `ENOAPP` | no app can open the file (Android) |
| | `EUNSPECIFIED` | anything else; the message says what |

In TypeScript, `CodedError` and `FetchError` describe these errors, and `ErrorCode` is the
union of the codes.

## Where the rule is bent on purpose

- `fs.appGroupDirSync` is synchronous, so it cannot reject: it returns `""` off iOS.
- `res.session(name)` returns a session object, so it cannot reject either: it throws an
  `Error` with `code: 'EINVAL'` when the body is not a file. `res.readFile()` and
  `res.readStream()` reject with the same code.
- Config options a platform does not read (`android: {…}` on iOS) are ignored, not
  refused.

Every code is also listed in the README under
[Errors](https://github.com/RonRadtke/react-native-blob-util#errors).
