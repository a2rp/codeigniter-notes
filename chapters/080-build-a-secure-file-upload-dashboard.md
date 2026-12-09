# Chapter 080 - Build a Secure File Upload Dashboard

## Project goal

Build a private dashboard where signed-in users upload, list, and download their own documents. Store files outside the public web root, assign generated storage names, save metadata in a database, and authorize every operation.

Suggested metadata: ID, owner ID, storage key, original display name, detected media type, size in bytes, and creation time. Do not store a client-supplied path or trust the original filename as a storage key.

## Upload flow

1. Authenticate the user and validate CSRF for a browser form.
2. Check upload success, maximum size, and allowed detected types.
3. Generate an unpredictable storage name.
4. Move the file to private writable storage with safe permissions.
5. Save metadata only after successful storage; clean up if the database write fails.
6. Consider malware scanning and content transformation for the use case.

Example core check:

```php
$file = $this->request->getFile('document');
$allowed = ['application/pdf'];

if ($file === null || ! $file->isValid() || $file->hasMoved()) {
    return redirect()->back()->with('error', 'Choose a valid PDF.');
}

if ($file->getSizeByUnit('mb') > 10 || ! in_array($file->getMimeType(), $allowed, true)) {
    return redirect()->back()->with('error', 'Upload a PDF up to 10 MB.');
}

$key = $file->getRandomName();
$file->move(WRITEPATH . 'private-documents', $key);
```

The MIME check is only one layer. Verify actual file handling for the selected framework/runtime and do not enable execution from the storage directory.

## List and download authorization

List records scoped to the authenticated owner. For download, look up the metadata by both file ID and owner ID, verify the stored file exists, then stream it with a safe content disposition. Never accept a filesystem path from the request.

## Exercises with answers

### Exercise 1: Guessable URL

Why should a private document not be served from a predictable public path such as `/uploads/17.pdf`?

**Answer:** Anyone who guesses the path may access it without the owner's authorization. Use private storage and an authorized download route.

### Exercise 2: Database write fails

What should happen if the file moved successfully but metadata insertion fails?

**Answer:** Remove the orphaned file or queue a safe cleanup action and report the failure. Avoid leaving unmanaged private files indefinitely.

### Exercise 3: Content type

Is the browser's uploaded MIME header sufficient validation?

**Answer:** No. It is client-controlled. Apply server-side detection and additional checks appropriate to the allowed file types.

## Coding challenge: Owner-only document lookup

Write the query used before streaming a document.

### Solution

```php
$document = $this->documentModel
    ->where('id', $documentId)
    ->where('owner_id', $identity->id)
    ->first();

if ($document === null) {
    throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
}
```

After that, resolve the stored key under the configured private storage directory, verify it remains inside that directory, and stream only after checking the file exists.

## Acceptance checklist

- Upload validates size, detected type, and error state.
- Files use generated names in private, non-executable storage.
- Metadata and files are reconciled if either write fails.
- Listing and download routes enforce owner access.
- Tests cover invalid files, oversize uploads, and cross-user access.
