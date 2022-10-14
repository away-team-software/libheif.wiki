This page shows the quality, compression factor, and encoding time for different AVIF encoders.
The image used in these tests was 
[dsc_1385.jpg](https://user-images.githubusercontent.com/968944/195858074-e9ab7e1a-c06e-4d25-944a-6b1f6e646fac.jpg).
Resolution of this image is 4288x2848 pixels. You can use the image file to reproduce these experiments.
PSNR values were computed with the `heif-enc --benchmark` option. The PSNR is computed on the luminance channel only.

The encoders used were:
* AOM v3.3.0
* SVT-AV1 v1.2.1
* Rav1e v0.5.0

All tests were run on an i7-4770K @3.50 GHz.

We first show the rate-distortion curves for each encoder at different speed settings.
The numbers along the curve are the encoding times in seconds.

## AOM v3.3.0
![221014-aom-3 3 0](https://user-images.githubusercontent.com/968944/195858786-bcac8f49-c33f-4b96-8664-4e7916fef879.png)
## SVT-AV1 v1.2.1
![221014-svt-1 2 1](https://user-images.githubusercontent.com/968944/195858853-c468b7e8-c4d7-4b35-b558-b59f1c72cfd0.png)
## rav1e v0.5.0
![221014-rav-0 5 0](https://user-images.githubusercontent.com/968944/195858895-b734d30e-1b2c-4259-b750-3ef807d46db6.png)

# Encoder Comparison

## Operating point 40dB/400kB

In order to compare the execution speed for different encoders, I have selected the speed setting for each encoder such
the RD-curve passes as close to the point 40 dB @ 400 kB as possible. This lets us compare the speed for the encoders
at comparable compression factors and quality. There are two curves for the AOM encoder, as they nicely enclose the other two curves.

It shows that the SVT-AV1 at this operating point is about 2x as fast as AOM and 5x as fast as Rav1e.

![221014-avif-speed](https://user-images.githubusercontent.com/968944/195860125-aa639dca-43ba-426c-b11c-31945e4c0b41.png)
![221014-avif-speed-magnified](https://user-images.githubusercontent.com/968944/195860167-327ee595-7905-4b9d-a530-d089b613afc4.png)

## Fastest speed

Finally, we show the encoder performance with each encoder set to the maximum speed settings.
We see that the fastest speeds can be obtained with AOM, but at a slightly lower quality than SVT-AV1.

![221014-fastest-speed](https://user-images.githubusercontent.com/968944/195862971-87a7285e-c6fe-4274-b45f-9bcf4bc36e5f.png)
![221014-fastest-speed-magnified](https://user-images.githubusercontent.com/968944/195863006-24b5f4d4-2865-45d1-bac9-af7e853b3e92.png)
