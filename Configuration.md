This page contains some extra configuration options and apps that you might want to install for full functionality of memories.

## Storage Support

All photos in the memories timeline must be on a single storage backend. For example, you cannot have a mounted directory inside your photos directory.

The app can work with external storage for photos. Just set the mountpoint as the timeline directory.
  - If you add any photos from outside Nextcloud, you must run the scan and index commands.
  - Indexing may be slow, since all files must be downloaded from the storage.

## Image/Video Support

To get support for all file types including HEIC, TIFF and RAW, please see [this page](https://github.com/pulsejet/memories/wiki/File-Type-Support).

To enable support for high resolution images, you need to update Nextcloud's `config.php` to include
```php
'preview_max_memory' => 4096,
'preview_max_filesize_image' => 256,
```

## Recommended Apps

- [Preview Generator](https://github.com/rullzer/previewgenerator) - For pre-generating image previews (**strongly recommended**)
- [Recognize](https://github.com/nextcloud/recognize) - The official Nextcloud app for AI tagging of images and people.
- [Photos](https://github.com/nextcloud/photos) - The official Nextcloud Photos app, required for albums support.

## Other Configuration

- For optimal performance, enable HTTP/2 on your reverse proxy (nginx/apache)
- Make sure your server timezone is configured correctly. If a photo does not contain an Exif date, the server time is used.
- The archive feature moves photos to a separate folder called `.archive` at the root of your timeline. You can, for example, mount this folder to a cold storage.
