This page contains some extra configuration options and apps that you might want to install for full functionality of memories.

## Storage Support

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

## Video Transcoding

Memories bundles a [transcoding server](https://github.com/m1k1o/go-transcode) with HLS capabilites for adaptive streaming. You need to configure transcoding to be able to play any videos. HLS enables the browser to download the video as small chunks and in resolutions adaptive to the connection speed. As a result, this is usually expected to have a major boost in video experience and performance.

```bash
occ memories:video-setup
```

If using docker, make sure the prompt is interactive
```
docker exec -it php occ memories:video-setup
```

**Reboot the server** after reconfiguring.

Read the following considerations carefully regarding transcoding:
1. In general, transcoding can be very compute intensive. If you run Nextcloud on an RPi, it might not work for you.
1. If you use external storage, transcoding might be very slow or not work at all. In this case, run setup again to disable it.
1. Make sure there is a lot of space available in `/tmp` for the transcoded files. You may want to periodically clear the caches at `/tmp/transcoder/data` and `/tmp/transcoder/cache` if these get too large.
1. If transcoding fails, the video player will fall back to the original video stream. Check the output of `/tmp/go-vod.log`
1. For (much) better performance, you may configure the transcoder to use Intel QuickSync on compatible CPUs, or GPU encoding on NVIDIA GPUs (v4.9.0+). See [this page](https://github.com/pulsejet/memories/wiki/QSV-Transcoding).

The following extra config options are available (`config.php`). Remember to restart Nextcloud if you change these and run `pkill go-vod`.
```php
'memories.ffmpeg_path' => '/usr/bin/ffmpeg',
'memories.ffprobe_path' => '/usr/bin/ffprobe',
'memories.tmp_path' => '/tmp',

'memories.qsv' => true,  // enable QSV transcoding with VAAPI
'memories.nvenc' => true,  // enable GPU transcoding with NVENC
```

## Recommended Apps

- [Preview Generator](https://github.com/rullzer/previewgenerator) - For pre-generating image previews (**strongly recommended**)
- [Recognize](https://github.com/nextcloud/recognize) - The official Nextcloud app for AI tagging of images and people.
- [Photos](https://github.com/nextcloud/photos) - The official Nextcloud Photos app, required for albums support.

## Other Configuration

- For optimal performance, enable HTTP/2 on your reverse proxy (nginx/apache)
- Make sure your server timezone is configured correctly. If a photo does not contain an Exif date, the server time is used.
- The archive feature moves photos to a separate folder called `.archive` at the root of your timeline. You can, for example, mount this folder to a cold storage.
