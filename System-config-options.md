This is a list of all options in `config.php` that memories uses

### General

```php
  // Path to exiftool binary
  'memories.exiftool' => '/var/www/html/apps/memories/exiftool-bin/exiftool-amd64-glibc',

  // Do not use packaged binaries of exiftool
  // This requires perl to be available
  'memories.exiftool_no_local' => false,

  // Makes the memories instance readonly
  'memories.readonly' => false,

  // Type of reverse geocoding planet database
  // -1 => Unconfigured
  //  0 => Disable
  //  1 => MySQL / MariaDB
  //  2 => PostgreSQL
  'memories.gis_type' => -1,
```

### Transcoding

```php
  // Disable transcoding
  'memories.no_transcode' => false,

  // Hardware support for transcoding
  'memories.qsv' => false,  // Transcode with VAAPI QSV
  'memories.nvenc' => false,  // Transcode with NVIDIA NVENC

  // Paths to ffmpeg and ffprobe binaries
  'memories.ffmpeg_path' => '/usr/bin/ffmpeg',
  'memories.ffprobe_path' => '/usr/bin/ffprobe',

  // Path to go-vod binary
  'memories.transcoder' => '/var/www/html/apps/memories/exiftool-bin/go-vod-amd64',

  // Path to use for transcoded files (/tmp/go-vod/instanceid)
  // Make sure this has plenty of space
  'memories.tmp_path' => '/tmp/my-dir',

  // Port to use for transcoding server
  // Uses 127.0.0.1:47788 by default
  'memories.govod_port' => 47788,

  // Set the default video quality for a first time user
  //    0 => Auto (default)
  //   -1 => Original (max quality with transcoding)
  //   -2 => Direct (disable transcoding)
  // 1080 => 1080p (and so on)
  'memories.video_default_quality' => '0',
```