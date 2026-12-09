# Chapter 028 - Limit File Types, Sizes, Names, and Upload Locations

## Define an upload policy before accepting files

An upload feature needs clear limits. Decide which file purpose is supported, which formats are allowed, the maximum size, how many files a request can contain, where files are stored, and who can retrieve them. A file that is safe for one purpose may be unsafe for another.

For a profile avatar, a reasonable policy might accept only selected image formats, limit dimensions and size, store a generated name, and keep the file in a non-executable location.

## Check size and format

CodeIgniter file validation rules can enforce several upload checks:

```php
$rules = [
    'document' => [
        'uploaded[document]',
        'max_size[document,5120]',
        'ext_in[document,pdf]',
        'mime_in[document,application/pdf]',
    ],
];
```

An extension is only a label and can be misleading. Combine the checks available for the file type and application, and remember that no single string check proves that a file is harmless. For images, use image-specific validation and consider decoding or re-encoding through a trusted image workflow.

PHP and the web server also impose limits such as maximum upload size and maximum request body size. The application cannot accept a file that the server rejects before PHP receives it. Keep the total request limit higher than the per-file limit only by a deliberate amount.

## Use generated names and controlled paths

Do not trust client names or folder paths. Generate a storage name, keep the destination fixed or derived from an allowlisted category, and prevent path traversal:

```php
$storedName = $file->getRandomName();
$destination = WRITEPATH . 'uploads/documents';
$file->move($destination, $storedName);
```

Never append a raw form value such as `folder=../../public` to a filesystem path. If the user can choose a category, map known category values to predefined folders.

## Make files private by default

If a document is private, a public static URL is the wrong delivery method. Store it in a protected location and serve it only after authentication and an authorization check. For a public asset, still prevent the web server from executing uploaded code and set a safe content type when serving it.

Keep only necessary metadata, such as a generated ID, detected content type, file size, owner ID, and upload time. Do not store a path supplied by the client.

## Exercise 1: Choose the safer name

Which is safer as a stored filename: the original `../../index.php` or a server-generated random name?

### Answer

A server-generated random name is safer. The original client filename should never control a filesystem path.

## Exercise 2: Extension and content type

A file is named `photo.jpg` but its content is an executable script. Does the `.jpg` suffix make it a safe image?

### Answer

No. A filename suffix does not prove what the bytes contain. Use server-side validation and a storage design that does not execute uploaded files.

## Exercise 3: Request size settings

Why might a 6 MB file fail before your controller validation runs?

### Answer

PHP or the web server may have a lower upload or request-body limit. Check the runtime and server settings as well as the application rule.

## Coding challenge: Create an upload policy

Write a small PHP policy array for a private PDF attachment: maximum 5 MB, accepted PDF extension and MIME type, generated stored name, and non-public storage location.

### Solution

```php
$rules = [
    'document' => [
        'uploaded[document]',
        'max_size[document,5120]',
        'ext_in[document,pdf]',
        'mime_in[document,application/pdf]',
    ],
];

$storedName = $file->getRandomName();
$privateDirectory = WRITEPATH . 'uploads/private-documents';
$file->move($privateDirectory, $storedName);
```

After storing, save the generated name and owner identifier in the database. A download controller must authenticate the requester, check that they may access the record, then stream the file from the protected directory. Do not expose the directory as a public URL.

## Key takeaways

- Set explicit file type, size, count, storage, and access rules.
- Check server-level upload limits in addition to framework validation.
- Use generated names and fixed or allowlisted storage locations.
- Private files need an authorization check when downloaded.
