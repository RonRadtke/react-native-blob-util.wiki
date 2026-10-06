# Request bodies

Only a plain string is still interpreted, by the rule 0.x documented. Everything else
says what it is, and native never looks at a prefix or a Content-Type again. Each body
travels to native with its kind in `options.bodyType` (a `kind` per field for a
multipart form).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/body-dark.svg">
  <img alt="Explicit body forms map straight to a kind: {text} to text, {base64} to base64, {file} to file, bytes to base64. A plain string goes through two questions: does it start with the wrap prefix (then file), does its Content-Type say ;base64 or application/octet (then base64), otherwise text. A multipart array classifies each field the same way." src="https://raw.githubusercontent.com/wiki/RonRadtke/react-native-blob-util/img/body-light.svg">
</picture>

## The explicit forms

Use these for anything that comes from a user or a server. A plain string that happens to
start with the wrap prefix would be uploaded as that file's contents; `{text}` cannot be.

```js
await fetch('POST', url, {'Content-Type': 'text/plain'}, {text: userInput});
await fetch('POST', url, {'Content-Type': 'image/png'}, {base64: pngAsBase64});
await fetch('PUT', url, {'Content-Type': 'application/octet-stream'}, {file: fs.dirs.DocumentDir + '/backup.bin'});
await fetch('PUT', url, {'Content-Type': 'application/octet-stream'}, {file: 'content://media/external/images/1'}); // Android
await fetch('POST', url, {}, new Uint8Array([1, 2, 3]));   // bytes are base64-encoded in JS
```

## A plain string

The rule the library has always documented, now applied in one place:

1. It starts with the `wrap()` prefix (`ReactNativeBlobUtil-file://` or
   `ReactNativeBlobUtil-content://`) → a **file**.
2. The Content-Type ends in `;base64`, or starts with `application/octet` → **base64**.
   The `;base64` suffix is removed before sending; it only ever told this library how to
   read the body.
3. Otherwise → **text**. Without a Content-Type a string is text on every platform (iOS
   used to decode it as base64).

## Multipart forms

An array of fields is a multipart form. Each field's `data` is classified the same way:

- given as `{text}`, `{base64}`, `{file}` or bytes → that kind;
- a plain string **with** a `filename` → a file when it is wrapped, base64 otherwise;
- a plain string **without** a `filename` → text.

A file part without a `filename` is named after the file, as browsers do. `name` and
`filename` are escaped the way browsers escape them (`"` → `%22`, CR → `%0D`, LF →
`%0A`); a field `type` containing CR or LF rejects `EINVAL`.

```js
await fetch('POST', url, {'Content-Type': 'multipart/form-data'}, [
    {name: 'title', data: 'Holiday'},
    {name: 'photo', filename: 'IMG_0001.jpg', type: 'image/jpeg', data: {file: photoPath}},
    {name: 'thumb', filename: 'thumb.jpg', data: thumbAsBase64},
]);
```

## Rules that apply to every body

- A missing Content-Type is filled in, as `fetch` does for a string body:
  `text/plain;charset=UTF-8` for text, `application/octet-stream` for base64, bytes and
  files. The platforms used to disagree (Android sent none, Windows `text/plain`, iOS
  `application/x-www-form-urlencoded`).
- A body on `GET` or `HEAD` rejects `EINVAL`. `DELETE` and `OPTIONS` send the body they
  are given.
- A file body whose file does not exist rejects `ENOENT`.
- A header with a `null` or `undefined` value is sent as `""`.

The reference for bodies and multipart forms is in the README under
[Request bodies](https://github.com/RonRadtke/react-native-blob-util#request-bodies) and
[Multipart form data](https://github.com/RonRadtke/react-native-blob-util#multipart-form-data).
