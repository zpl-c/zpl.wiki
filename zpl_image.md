This image module takes care of GIF loading, RGB <> HSV conversions, Linear <> sRGB conversions and image manipulation.

## Dependencies
* stb_image.h

# Switches
| Name | Desc |
| ---- | ---- |
| ZPL_NO_GIF | Disables GIF sub-module. |
| ZPL_NO_IMAGE_OPS | Disables image manipulation sub-module. |

# Structures

## zpli_rgb_colour_t
```c
typedef union zpli_rgb_colour_t {
    u32 colour;
    struct { u8 r, g, b;};
} zpli_rgb_colour_t;
```

## zpli_hsv_colour_t
```c
typedef struct zpli_hsv_colour_t {
    u32 colour;
    struct { u8 h, s, v; };
} zpli_hsv_colour_t;
```

## zpli_gif_result_t
A linked-list node containing the frame data and delay info.
```c
typedef struct zpli_gif_result_t {
    i32 delay;
    u8 *data;
    struct zpli_gif_result_t *next;
} zpli_gif_result_t;
```

# Methods

## zpli_rgb_lerp
Linear interpolation between 2 colours.

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
zpli_rgb_colour_t | a
zpli_rgb_colour_t | b
f32 | t

## zpli_gif_load
Loads GIF animated image.

**Takes**:

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
char const* | filename |
i32* | x | Image width
i32* | y | Image height
i32* | frames | Number of frames compositing the image

**Returns**: `zpli_gif_result_t` Pointer to the first GIF frame of the linked list.

## zpli_gif_free
|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
zpli_gif_result_t* | gif
b32 | aligned | Was the allocated memory aligned by us?

## zpli_rgb_resize

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
u32* | source 
i32 | source_w
i32 | source_h
u32* | dest
i32 | dest_w
i32 | dest_h
i32 | blur_iter | If 0, disables blur post-processing
u32* | blur_mem | Temporary buffer used by the blur process. (allocated to `dest_w*dest_h*bpp` !)

## zpli_rgb_resize

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
u32* | source 
i32 | source_w
i32 | source_h
u32* | dest
f64* | filter | Pointer to filter matrix.
i32 | filter_w
i32 | filter_h
f64 | factor
f64 | bias

## zpli_rgb_to_hsv

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
zpli_rgb_colour_t | colour

**Returns**: `zpli_hsv_colour_t`

## zpli_hsv_to_rgb

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
zpli_hsv_colour_t | colour

**Returns**: `zpli_rgb_colour_t`

# Example
```c
f64 edge_detect_filter[5][5] = {
    0,  0, -1,  0,  0,
    0,  0, -1,  0,  0,
    0,  0,  2,  0,  0,
    0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,
};

main() {
    // ... consider having loaded image `test_img`

    zpli_rgb_filter(test_img, 320, 240,
                    dest_img,
                    &edge_detect_filter[0][0], 5, 5,
                    factor, bias);

    // and you get Edge Detection filter applied!
}
```