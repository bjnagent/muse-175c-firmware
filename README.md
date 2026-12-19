# muse-175c-firmware

Built firmware for one Waveshare ESP32-S3-Touch-AMOLED-1.75C running a custom
build of Meta's open-source [Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk)
(Apache-2.0). The device's **Settings > About > Update firmware** button
downloads `muse-gadget.bin` from the `main` branch of this repository.

- `muse-gadget.bin`: the current application image (1.75C only, 32 MB flash)
- `VERSION`: its version string
- `SHA256SUMS`: its checksum

The image holds no SDK token or account data; those stay on the device.
Provided as-is, without warranty.
