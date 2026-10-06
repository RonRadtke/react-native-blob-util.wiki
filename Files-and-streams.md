# Files and streams

The `fs` namespace is the one from 0.x with its resolved values made uniform across the
platforms and its positional flags folded into options objects. The positional forms still
work: `readFile(path, 'base64')` and `readFile(path, {encoding: 'base64'})` are the same
call.

## The namespace by job

| Job | Calls |
|---|---|
| read and write | `readFile(path, enc \| {encoding, transform})` · `writeFile(path, data, enc \| {…}, {transform})` and `appendFile(path, data, enc \| {encoding})`, both resolving the number of bytes written · `createFile(path, data, enc)`, `EEXIST` when the file exists |
| encodings | `utf8` · `base64` · `ascii` (byte values 0..255, as an array) · `uri` (write only: copy the file the data string names) |
| inspect | `stat(path)` → `{filename, path, size, type, lastModified}` (bytes and milliseconds) · `ls(path)` → names, `ls(path, {stats: true})` → a stat per entry · `exists`, `isDir` → boolean · `hash(path, algorithm)` with `md5`, `sha1`, `sha224`, `sha256`, `sha384`, `sha512` · `df()` → `{free, total}` in bytes, plus Android's four volumes |
| move and remove | `cp`, `mv` (an existing destination is overwritten) · `mkdir` (creates parents, `EEXIST` when it exists) · `unlink` (resolves for a missing path) · `slice(src, dest, start, end)` (negative offsets count from the end). All resolve `undefined`. |
| places and cache | `dirs.DocumentDir` and the other well-known directories, read from native on first access, `""` where a platform has none · `asset(name)` → the path of a bundled asset · `session(name)` → `add`, `remove`, `list`, `dispose` · `sdCardDir()`, `sdCardApplicationDir()` on Android · `excludeFromBackup(path)`, `appGroupDir(name)`, `appGroupDirSync(name)` on iOS |

A call resolves `undefined` unless it returns something you do not already have: the
bytes written, a stat, a hash, the names in a directory. The table under
[What the calls resolve](https://github.com/RonRadtke/react-native-blob-util#what-the-calls-resolve)
in the README lists every call.

## The two streams

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/streams-dark.svg">
  <img alt="A read stream is created, handlers are registered, open() starts it, data events call onData, end resolves open() and calls onEnd, error rejects open() with a code and calls onError; afterwards open() rejects EBADF. A write stream is opened, write(chunk) resolves the stream, close() closes it, and writes after that reject EBADF." src="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/streams-light.svg">
</picture>

**Read stream.** `fs.readStream(path, {encoding, bufferSize, tick})` resolves a stream
that is not reading yet. Register `onData`, `onEnd` and `onError`, then call `open()`.
`open()` returns a Promise that resolves when the stream ends and rejects with the error
when it fails; with `onError` set, that rejection counts as handled. The native listener
is added by `open()`, so a stream that is never opened leaves nothing behind. Afterwards
the stream is closed and another `open()` rejects `EBADF`.

The default `bufferSize` is 12288 bytes, a multiple of 3 so that base64 chunks concatenate
without padding in the middle; `tick` is the pause between chunks in milliseconds,
default 10.

```js
const stream = await fs.readStream(path, {encoding: 'base64', bufferSize: 3 * 4096});
let out = '';
stream.onData((chunk) => { out += chunk; });
await stream.open();            // resolves at 'end', rejects with err.code on failure
```

**Write stream.** `fs.writeStream(path, {encoding, append})` resolves an open stream.
`write(chunk)` resolves the stream itself, so writes can be chained; `close()` resolves
`undefined`. Writing to or closing a stream that was already closed rejects `EBADF` (on
Android this used to crash the app).

```js
const w = await fs.writeStream(path, {encoding: 'utf8', append: true});
await w.write('line 1\n');
await w.write('line 2\n');
await w.close();
```

The reference is in the README under
[File System](https://github.com/RonRadtke/react-native-blob-util#file-system) and
[File streams](https://github.com/RonRadtke/react-native-blob-util#file-streams).
