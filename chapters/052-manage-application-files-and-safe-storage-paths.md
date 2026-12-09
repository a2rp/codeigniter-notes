# Chapter 052 - Manage Application Files and Safe Storage Paths

## Treat every upload as untrusted

An uploaded filename and its contents come from the client. Validate upload errors, size, and allowed content types. Do not trust the extension alone, and never place user uploads inside a public executable-code directory.

CodeIgniter gives uploaded files through the request object. A simple controller flow:

```php
$file = $this->request->getFile('photo');

if ($file === null || ! $file->isValid() || $file->hasMoved()) {
    return redirect()->back()->with('error', 'Choose a valid image file.');
}

if ($file->getSizeByUnit('mb') > 5) {
    return redirect()->back()->with('error', 'The image must be 5 MB or smaller.');
}

$allowed = ['image/jpeg', 'image/png', 'image/webp'];
if (! in_array($file->getMimeType(), $allowed, true)) {
    return redirect()->back()->with('error', 'Unsupported image type.');
}

$file->move(WRITEPATH . 'uploads', $file->getRandomName());
```

The final MIME check should rely on server-side inspection and project policy. For sensitive applications, scan files, limit dimensions, and consider image re-encoding. Ensure the storage folder is not executable and is not publicly browsable.

## Store metadata separately

Save a generated storage key, safe display name, detected type, size, owner, and creation time in the database. Do not use the original filename as a filesystem path. Serve private files through a controller that checks authorization before streaming them.

## Exercise 1: Trust the extension?

An uploaded file is named `photo.jpg`. Does that prove its content is a safe JPEG?

### Answer

No. A client can rename a file. Enforce size and server-inspected type rules, and use additional scanning or transformation when needed.

## Exercise 2: Public folder

Why should private user uploads not be stored in a folder that executes scripts?

### Answer

An attacker may upload executable content and cause it to run or be served unsafely. Keep uploads outside executable paths and control access through the application.

## Exercise 3: Original filename

Why generate a random storage name?

### Answer

It prevents path tricks and collisions, and avoids trusting a client-controlled path-like name.

## Coding challenge: Validate an avatar upload

Accept an uploaded avatar up to 2 MB, limited to JPEG or PNG, and save it with a generated name under writable storage.

### Solution

```php
$file = $this->request->getFile('avatar');
$allowed = ['image/jpeg', 'image/png'];

if ($file === null || ! $file->isValid() || $file->hasMoved()) {
    return redirect()->back()->with('error', 'Upload a valid avatar.');
}

if ($file->getSizeByUnit('mb') > 2 || ! in_array($file->getMimeType(), $allowed, true)) {
    return redirect()->back()->with('error', 'Use a JPEG or PNG no larger than 2 MB.');
}

$storedName = $file->getRandomName();
$file->move(WRITEPATH . 'uploads/avatars', $storedName);
```

Create the target directory with restricted permissions and store a database record connecting the generated name to the authenticated owner.

## Key takeaways

- Validate size, upload state, and server-detected content type.
- Generate storage names and keep uploads out of executable public paths.
- Authorize downloads and avoid exposing private filesystem paths.
