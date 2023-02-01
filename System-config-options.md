This is a list of all options in `config.php` that memories uses

### Basic

```php
  'memories.exiftool' => '/var/www/html/apps/memories/exiftool-bin/exiftool-amd64-glibc',  // path to exiftool binary
  'memories.exiftool_no_local' => false, // do not use packaged binaries of exiftool
  'memories.readonly' => false,  // makes the memories instance readonly
```

### Transcoding

```php
  'memories.no_transcode' => false,  // disable transcoding
  'memories.qsv' => false,  // Transcode with VAAPI QSV
  'memories.nvenc' => false,  // Transcode with NVIDIA NVENC
  'memories.ffmpeg_path' => '/usr/bin/ffmpeg',  // path to ffmpeg
  'memories.ffprobe_path' => '/usr/bin/ffprobe',  // path to ffprobe
  'memories.transcoder' => '/var/www/html/apps/memories/exiftool-bin/go-vod-amd64',  // path to go-vod
  'memories.tmp_path' => '/tmp',  // path to use for transcoded files (/tmp/go-vod/instanceid)
  'memories.govod_port' => 47788,
```