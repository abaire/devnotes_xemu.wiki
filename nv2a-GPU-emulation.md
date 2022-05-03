Other resources:
[envytools](https://github.com/envytools/envytools)
[nxdk_pgraph_tests](https://github.com/abaire/nxdk_pgraph_tests/wiki)

Files of interest:

* [pgraph](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/pgraph.c) - responsible for processing nv2a pushbuffer commands and translating them into OpenGL.
* [shaders](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/shaders.c), [vsh](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/vsh.c), [psh](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/psh.c) - Responsible for emulating the fixed function and programmable shader pipelines. `shaders.c` covers common setup, `vsh.c` is the vertex shader, `psh` is the pixel/fragment shader (the color combiners). See [this page](https://github.com/abaire/nxdk_pgraph_tests/wiki/nv2a-pixel-shaders-(combiner-stages)) for some info on the color combiners.

***
## Surfaces and GL uploading/downloading
* The nv2a acts on surfaces, regions of contiguous memory space that may be used for geometry, textures, framebuffers, etc...
* xemu maps these to appropriate OpenGL devices


[SurfaceBinding](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/nv2a_int.h#L133)
Maps a surface (`vram_addr`) to an OpenGL texture (`gl_buffer`). 

It also tracks various states to perform lazy updates:
* `bool cleared` - a `NV097_CLEAR_SURFACE` command has been applied to this surface and it has not yet been [marked as dirty](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L4441) due to a subsequent draw.
* `int frame_time`
* `int draw_time`
* `bool draw_dirty`
* `bool download_pending`
* `bool upload_pending`


