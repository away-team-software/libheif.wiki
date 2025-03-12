# Introduction

HEIF files can contain image sequences. These sequences can consist of several media tracks.
A media track is either a visual track or a metadata track. Other track types are currently not supported.

A track contains timed samples. Metadata samples can contain any arbitrary data and the track header specifies what kind of data is contained through an URI-based naming scheme.
Samples from different tracks do not necessarily come in pairs, instead they can be timed independently.
While the visual track may carry a 30 fps video stream, the metadata track may contain acceleration sensor data, sampled at a higher rate.

Additionally, each sample (image or metadata) can contain *sample auxiliary information* (SAI). This is a usually small data package with auxiliary information that is directly attached to the sample. Libheif currently supports TAI timestamps and textual content IDs as defined in the GIMI standard.

Finally, metadata can also be attached to a track as a whole. Currently, libheif support the TAI timestamp configuration block and GIMI track content IDs.

Relations between tracks are defined by track references. For example, a `cdsc` (content description) reference from the metadata track to the visual track denotes that this metadata track is related to the referenced visual track.

The API specific to sequence processing can be found in the `libheif/heif_sequences.h` header file.
This document only describes the basic steps to decode and encode HEIF sequences. For more specific functionality, the reader is referred to that header file.

## Reading HEIF Sequences

After opening the HEIF file as usual and obtaining a `heif_context` object, the application can check with
````c++
int heif_context_has_sequence(heif_context*)
````
whether there is an image sequence in the file. Note that a file can contain still images and a sequence at the same time.

The application can use the functions
````c
int heif_context_number_of_sequence_tracks(const struct heif_context*);
void heif_context_get_track_ids(const struct heif_context* ctx, uint32_t out_track_id_array[]);
````
to get an overview what tracks are contained in the HEIF file and then get access to a specific track with 
````c
struct heif_track* heif_context_get_track(const struct heif_context*, uint32_t id);
````

Alternatively, it can call `heif_context_get_track(ctx, 0)` with a zero ID to get the first (and usually only) visual track in the file.

It can check with
````c
heif_track_type heif_track_get_track_handler_type(struct heif_track*);
````
what kind of data the track contains. This can be an *image sequence*, a *video*, or *metadata*. Other track types (e.g. audio) are currently not supported by libheif, but the raw data can still be read to some extent with the same API as for metadata tracks.

## Timescale

Each track has a *timescale*, which specifies the clock ticks per second which are the basis for all timing values given in this track.
Note that the timescale can be different for each track and that there is also a timescale assigned to the total sequence, which can also be different than the track timescales.
When the application gets the total track duration or a sample duration, it has to divide the duration by the timescale to get the duration in seconds.

## Reading Tracks

### Visual Tracks

Decoding can optionally start by querying the track resolution with
````c
struct heif_error heif_track_get_image_resolution(heif_track*, uint16_t* out_width, uint16_t* out_height);
````
Then images can be decoded in temporal order with
````c
struct heif_error heif_track_decode_next_image(struct heif_track* track,
                                               struct heif_image** out_img,
                                               enum heif_colorspace colorspace,
                                               enum heif_chroma chroma,
                                               const struct heif_decoding_options* options);
````
The decoded image is stored in `out_img`. When the last image has been read and we are reading past the end of the sequence, the error `heif_error_End_of_sequence` is returned.

The `colorspace` and `chroma` parameters can be used to force a specific output color format. If the sequence is coded in a different color format, libheif will convert the image accordingly. When specifying `heif_colorspace_undefined` and `heif_chroma_undefined`, libheif will not convert the image but use the most convenient format. Usually, this will be the input video format, but it can also deviate from the codec format because of necessary internal processing.

The image display duration is attached to the image and can be obtained with
````c
uint32_t heif_image_get_duration(const heif_image*);
````


