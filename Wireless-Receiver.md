Intended for receiving frame data from a [CMOS Camera](CMOS-Camera)

This peripheral exposes no functions.

This peripheral emits the events:
* `wireless_frame (side: string, paletteId: string | nil, size: [int, int], data: string)` \
Note: `data` is the raw data from `io.github.mortuusars.exposure.world.level.storage.ExposureData::getPixels`