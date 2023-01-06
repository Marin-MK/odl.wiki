There are several ways to create a new Bitmap; you can create a Bitmap from a PNG or a JPEG file, from an array of colors, an array of bytes, from another bitmap, or you can create a blank bitmap given a certain width and height.

First of all, it is important to know that there are two types of bitmaps: "Chunky" bitmaps, and regular bitmaps. The concept of the chunky bitmap was created so that bitmaps that exceed the maximum texture size could still be created, manipulated and displayed without any extra effort from the developer. It is slower in various aspects, but you will come to know why on the page on Bitmap Manipulation and why this probably is not that big of a deal.

Since initializing a bitmap requires knowing the maximum texture size, bitmaps cannot be created before a window has been initialized, since this is when a renderer can be created (and the renderer determines the maximum texture size).

All bitmaps must be disposed or they will create a memory leak. You should get a warning in your console/STDOUT if the finalizer on a Bitmap object is run but its `Disposed` property is not set to true.

Internally, a Bitmap represents a surface, which is converted to a texture when it is not being manipulated. During the rendering step, all the renderer then has to do is access the `Texture` property of the bitmap, and it will not have to do any conversions or calculations. For how bitmaps can be manipulated and how the texture can change, see the Bitmap Manipulation page.

## Chunky Bitmap

The chunky bitmap is not necessarily a bitmap, but rather a collection of bitmaps setup in a grid. Chunky bitmaps are still of the Bitmap class, but they have the `IsChunky` flag set to true. A chunky bitmap has a specific chunk width and height, which is the maximum size of the individual bitmaps that make up the entire "image" (which in reality, is often several images stitched together during rendering). For instance, if you create a bitmap with a size of 128x128 and set the bitmap to have a chunk size of 32x32, that means that internally, the bitmap will be made up of 16 smaller 32x32 bitmaps. These bitmaps have an `InternalX` and `InternalY` value that represents the position of the bitmap in the overall chunky bitmap. Your next question is likely how you can still manipulate this chunky bitmap properly, but more detail on that will be given in the Bitmap Manipulation page.

Chunky bitmaps can only be created in one of two ways. When a bitmap is being created from file and it exceeds the maximum texture size, it will automatically split the image into several smaller images, and the chunk size of the bitmap will be equal to the maximum texture size. Alternatively, a chunky bitmap can be created by specifying a chunk size when creating a blank with a specific width and height. Note that it is not natively possible to turn an existing bitmap into a chunky bitmap, or a chunky bitmap into a non-chunky bitmap, though this is not a hard problem (unless you're past the maximum texture size, perhaps). Similarly, you cannot make a chunky bitmap when creating the bitmap from a pointer to a pixel array, or from a pixel array itself.

Note that the chunk size of a chunky bitmap is the *maximum* chunk size. If the bitmap size is not a perfect multiple of the chunk size, the last row or column of sub-bitmaps may be smaller than the specified chunk size.

## Structure

The Bitmap class has two static properties:
* `DefaultBlendMode`: Dictates in what way the underlying texture of the bitmap will be blended during rendering. This is `BlendMode.Blend` by default.
* `BitmapList`: A list of all bitmaps ever created as long as they have not been disposed. Disposing a bitmap removes it from this list.

Furthermore, Bitmap instances have the following public properties:
* `Width`: The width of the bitmap.
* `Height`: The height of the bitmap.
* `Disposed`: Whether the bitmap is disposed.
* `Font`: The font associated with the bitmap. More on this in Bitmap Manipulation and Fonts.
* `PixelPointer`: The pointer to the pixel array representing the bitmap. This is allocated and freed by SDL!
* `Locked`: Whether the bitmap is currently locked for manipulation. More on this in Bitmap Manipulation.
* `InternalBitmaps`: For chunky bitmaps, this is a list of bitmaps that make up the actual image.
* `IsChunky`: Whether the bitmap is chunky.
* `ChunkSize`: The maximum size of each chunk, if this bitmap is chunky.
* `BlendMode`: The texture blend mode of the bitmap. If not set, this is equal to `DefaultBlendMode`.
* `InternalX`: The internal X coordinate of this bitmap, if the parent bitmap is a chunky bitmap.
* `InternalY`: The internal Y coordinate of this bitmap, if the parent bitmap is a chunky bitmap.
* `RGBA8`: Whether the pixel format of this bitmap is RGBA8. (deprecated)
* `ABGR8`: Whether the pixel format of this bitmap is ABGR8, the standard. (deprecated)

There are also several private, protected, or internal properties that may be useful to know:
* `Surface`: This is a pointer to the underlying SDL_Surface.
* `SurfaceObject`: This is the SDL_Surface struct that `Surface` points to.
* `Texture`: This is a pointer to the underlying SDL_Texture.
* `Renderer`: This is the Renderer instance, which wraps the SDL_Renderer that this bitmap is a part of.
* `PixelHandle`: If the bitmap was created from a pointer, we assume the data behind that pointer is managed and not automatically being freed. By tracking the pointer with which the bitmap was created (which is identical to `PixelPointer`, only with a different data type), we can free the memory manually when disposing the bitmap.