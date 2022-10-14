This page shows the quality, compression factor, and encoding time for HEIC using the x265 encoder compared to different AVIF encoders.
The image used in these tests was 
[dsc_1385.jpg](https://user-images.githubusercontent.com/968944/195858074-e9ab7e1a-c06e-4d25-944a-6b1f6e646fac.jpg).
Resolution of this image is 4288x2848 pixels. You can use the image file to reproduce these experiments.
PSNR values were computed with the `heif-enc --benchmark` option. The PSNR is computed on the luminance channel only.

The encoders used were:
* x265 v3.5
* AOM v3.3.0
* SVT-AV1 v1.2.1

I have omitted the rav1e encoder. See the the [AVIF encoder benchmark](https://github.com/strukturag/libheif/wiki/AVIF-Encoder-Benchmark) for rav1e results.

All tests were run on an i7-4770K @3.50 GHz.

We first show the rate-distortion curves for different speed presets of x265.
The numbers along the curve are the encoding times in seconds.

## x265 v3.5
![201014-x265-all-presets](https://user-images.githubusercontent.com/968944/195951616-24bc28ce-08c2-43c4-95af-2a3b23d24f46.png)
As can be seen, only the three presets `ultrafast`, `superfast`, `slow` are relevant for still image coding, since the other presets give almost identical results.
![201014-x265-relevant-presets](https://user-images.githubusercontent.com/968944/195951620-6e574bd1-7686-480f-8c83-e7e5e1afed78.png)

# HEIC vs AVIF

## Operating point: 'slow' preset

In order to compare the execution speed between HEIC and AVIF, I have selected the 'slow' preset for HEIC and selected speed settings for the AVIF encoders to match this as close as possible.

It shows that HEIC and SVT-AV1 are very close in speed, with HEIC being slightly faster. AOM is about 2x slower.

![201014-heic-vs-avif-slow-preset](https://user-images.githubusercontent.com/968944/195952805-6e8a4f96-f2db-453f-857f-5fbcd583aef7.png)
![201014-heic-vs-avif-slow-preset-magnification](https://user-images.githubusercontent.com/968944/195952806-758d0240-020b-4936-ba09-d79e62bf0d3f.png)

## Fastest speed

Finally, we show the encoder performance with each encoder set to the maximum speed settings.
At the fastest speed settings, HEIC/x265 gives better compression at a lower computational complexity then the AVIF encoders.
AOM can encode a bit faster at its fastest setting (speed=9) than x265, but at a considerably lower quality. Hence I think
that AOM at speed=8 is the fair comparison to x265 at ultrafast.

![201014-heic-vs-avif-fast](https://user-images.githubusercontent.com/968944/195952756-3d9a3b23-b07c-487f-a695-6f99c1aa85fe.png)
![201014-heic-vs-avif-fast-magnification](https://user-images.githubusercontent.com/968944/195952757-cd1cdab4-6c8e-46a3-b5ed-de7fcce1371f.png)
