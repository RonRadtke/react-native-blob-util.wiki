# How a request works

Everything that can be decided without the network is decided in JavaScript before
native is involved, so the three platforms cannot disagree about it. Native receives a
body it does not have to interpret, plus `options.bodyType` telling it what the body is.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/request-dark.svg">
  <img alt="Flow: fetch call, then JavaScript checks (normalize config, classify body, default Content-Type, lower-case pinnedHosts), then native fetchBlob, then one settle with three outcomes; the call returns a StatefulPromise at once; native events filtered by taskId feed its handlers; cancel() reaches native and rejects the task with ECANCELED at once; invalid input rejects EINVAL before native." src="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/request-light.svg">
</picture>

## Step by step

1. `fetch(method, url, headers, body)`, or `config(options).fetch(...)`, returns a
   Promise at once. It is a `StatefulPromise`: a Promise with `taskId`, `progress`,
   `uploadProgress`, `stateChange`, `part` and `cancel` on it.
2. **Before native:** the config is normalized (old keys such as `transformFile` are mapped
   to their 1.0 names and warn once), the body is classified into `text`, `base64`,
   `file` or a multipart form with a kind per field (see [Request bodies](Request-bodies)),
   a missing Content-Type is filled in, and `pinnedHosts` are lower-cased.
3. **Refused before native, with `EINVAL`:** a body on `GET` or `HEAD`, a header name
   or value containing CR, LF or NUL, an `appendExt` with a path separator, an
   unknown body shape. Nothing has reached native, so no listener exists yet.
4. **Native** runs `fetchBlob` (or `fetchBlobForm` for a multipart body) with the task id
   and the options. While it runs it emits events; JavaScript filters them by `taskId` and
   calls the handler registered for each: `State` → `stateChange`, `Progress` →
   `progress`, `Progress-upload` → `uploadProgress`, `ServerPush` → `part`.
5. **The task settles once.** It resolves a [`FetchBlobResponse`](The-response), or rejects
   an `Error` whose `code` names the failure and whose `respInfo` holds the response info
   received so far (see [Errors](Errors)). `cancel()` rejects the task with
   `CanceledFetchError` (`code: 'ECANCELED'`) immediately and asks native to cancel.
6. Every listener the task registered is removed when it settles or is cancelled, so a
   task leaves nothing behind for the life of the app.

## The task methods

| Method | What it does |
|---|---|
| `progress(fn)` / `progress({interval, count}, fn)` | `fn(received, total[, chunk])`, numbers. At most every `interval` ms (default 250; `0` reports every chunk), or `count` times in total. `total` is `-1` when the length is unknown. |
| `uploadProgress(fn)` / `uploadProgress({interval, count}, fn)` | the same for the upload side: `fn(sent, total)` |
| `stateChange(fn)` | `fn(info)` when the response headers arrive, before the body is complete |
| `part(fn)` | `fn(chunk)` for server-push chunks |
| `cancel(cb?)` | returns a Promise that resolves once native has cancelled; `cb` is called then, with an error argument if cancelling failed. The task itself rejects at once. |
| `taskId` | the id native knows the task by |

They stay callable after the task has settled and do nothing then, so a handler registered
late, or a cancel of a finished task, is not an error.

```js
const task = config({fileCache: true, appendExt: 'zip'})
    .fetch('GET', 'https://example.com/big.zip')
    .progress({interval: 500}, (received, total) => setPercent(total > 0 ? received / total : 0));

cancelButton.onPress = () => task.cancel();

try {
    const res = await task;
    console.log(res.status, res.path());
} catch (err) {
    if (err.code !== 'ECANCELED') throw err;
}
```

The per-call reference, including the config options, is in the README under
[Requests](https://github.com/RonRadtke/react-native-blob-util#requests).
