After installing Memories:

Some of these commands require the usage of the `occ` command line. Refer [here](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/occ_command.html) for more information. For a quick start after installing Memories, you can run,
```bash
occ memories:index           # index existing photo files
occ memories:video-setup     # set up video playback and transcoding
occ memories:places-setup    # set up reverse geocoding

# NOTE: DO NOT use OCCWeb to run any command.
```

## Video Transcoding

```bash
occ memories:video-setup
```

**Reboot the server** after reconfiguring.