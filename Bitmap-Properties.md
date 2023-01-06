The Bitmap class has two static properties:
* `DefaultBlendMode`: Dictates in what way the underlying texture of the bitmap will be blended during rendering. This is `BlendMode.Blend` by default.
* `BitmapList`: A list of all bitmaps ever created as long as they have not been disposed. Disposing a bitmap removes it from this list.

Furthermore, Bitmap instances have the following public properties:
* `Width`: The width of the bitmap.
* `Height`: The height of the bitmap.
* `Disposed`: Whether the bitmap is disposed.
* `Font`: The font associated with the bitmap. More on this in [Bitmap Manipulation](../wiki/Bitmap-Manipulation) and [Fonts](../wiki/Fonts).
* `PixelPointer`: The pointer to the pixel array representing the bitmap. This is allocated and freed by SDL!
* `Locked`: Whether the bitmap is currently locked for manipulation. More on this in [Bitmap Manipulation](../wiki/Bitmap-Manipulation).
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