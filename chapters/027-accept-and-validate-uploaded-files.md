# Chapter 027 - Accept and Validate Uploaded Files

## Uploads need server-side checks

A browser file picker is only a convenience. A caller can send a request without using your page, so the server must check each uploaded file. Decide which fields accept files, the maximum size, allowed formats, storage location, and whether the user is authorized to upload.

The HTML form must use `method="post"` and `enctype="multipart/form-data"`:

```html
<form action="/profile/avatar" method="post" enctype="multipart/form-data">
    <label for="avatar">Choose a profile image</label>
    <input id="avatar" name="avatar" type="file" accept="image/png,image/jpeg">
    <button type="submit">Upload</button>
</form>
```

The `accept` attribute guides the file picker but does not secure the upload.

## Validate an uploaded image

Controller validation rules can check the file field:

```php
$rules = [
    'avatar' => [
        'uploaded[avatar]',
        'max_size[avatar,2048]',
        'is_image[avatar]',
        'mime_in[avatar,image/jpg,image/jpeg,image/png]',
    ],
];

if (! $this->validate($rules)) {
    return view('profile/avatar', ['validation' => $this->validator]);
}
```

The size value is in kilobytes for this rule. Confirm the exact accepted image types and size limits required by the product. Also check server-level upload limits, since PHP can reject a file before application validation runs.

## Move the file to controlled storage

Read the uploaded file and move it to a server-controlled folder. Use a generated file name rather than trusting the original name:

```php
$file = $this->request->getFile('avatar');

if ($file === null || ! $file->isValid()) {
    return redirect()->back()->withInput();
}

$newName = $file->getRandomName();
$file->move(WRITEPATH . 'uploads/avatars', $newName);
```

Do not place arbitrary uploads in an executable code folder. If files must be publicly downloadable, use a controlled delivery route or a storage design that prevents uploaded content from being executed. Record a safe generated identifier and the file metadata your application needs.

## Do not trust client file names

The original name can contain confusing characters, path separators, or misleading extensions. Do not use it to build a filesystem path. A random server-generated name reduces collisions and path manipulation risks. Validate the actual content and enforce limits even when a filename ends in `.png`.

## Exercise 1: What does `accept` do?

If an input says `accept="image/png"`, does that guarantee the uploaded content is a PNG image?

### Answer

No. It guides the browser's file picker. The server must still validate the upload and inspect it using appropriate framework and server checks.

## Exercise 2: Choose a stored name

Should the application build a filesystem path directly from `getClientName()`?

### Answer

No. Use a generated safe name such as `getRandomName()` and keep the client name only as display metadata if there is a valid product need.

## Exercise 3: Choose a storage location

Should an untrusted PHP upload be moved into a folder from which the web server executes PHP files?

### Answer

No. Store uploads in a controlled location that does not execute user content. Apply access and download rules appropriate to the file.

## Coding challenge: Validate and store a profile avatar

Write a controller outline that accepts a PNG or JPEG up to 2 MB, moves it to a writable avatar folder under a generated name, and reports validation failure without trusting the original filename.

### Solution

```php
$rules = [
    'avatar' => 'uploaded[avatar]|max_size[avatar,2048]|is_image[avatar]|mime_in[avatar,image/jpg,image/jpeg,image/png]',
];

if (! $this->validate($rules)) {
    return view('profile/avatar', ['validation' => $this->validator]);
}

$file = $this->request->getFile('avatar');

if ($file === null || ! $file->isValid()) {
    return redirect()->back()->withInput();
}

$storedName = $file->getRandomName();
$file->move(WRITEPATH . 'uploads/avatars', $storedName);
```

Before using this outline, create the storage directory with appropriate permissions, verify upload errors, enforce the current user's authorization, and store the generated name in the database only after the move succeeds.

## Key takeaways

- Use multipart form encoding for browser uploads.
- Validate uploaded content and size on the server.
- Generate a storage name and never build paths from an untrusted filename.
- Store user files outside executable source folders and enforce access rules.
