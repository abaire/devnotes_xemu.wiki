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

[Surface](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/nv2a_int.h#L114) models an xbox surface within the guest.




[SurfaceBinding](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/nv2a_int.h#L133)
Maps a surface (`vram_addr`) to an OpenGL texture (`gl_buffer`). 

It also tracks various states to perform lazy updates:
* `bool cleared` - a `NV097_CLEAR_SURFACE` command has been applied to this surface and it has not yet been marked as dirty via [pgraph_set_surface_dirty](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L4441) due to a subsequent draw.
* `int frame_time` - the pgraph state contains a simple counter of the number of `FLIP_INCREMENT_WRITE` events as `frame_time` and the surface maintains a copy of the last `frame_time` at which it was populated via [pgraph_populate_surface_binding_entry](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L5633), marked dirty via [pgraph_set_surface_dirty](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L4441), retrieved via [nv2a_get_framebuffer_surface](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L5024) (in the case of the framebuffer surface), or updated from a GL object via [pgraph_update_surface](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L5727)
* `int draw_time` - the pgraph state contains a counter of the number of [pgraph_update_surface](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L5727) calls made with `upload` enabled as `draw_time`. The surface binding tracks the last `draw_time` at which is was populated via [pgraph_populate_surface_binding_entry](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L5633), updated via [pgraph_update_surface](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L5727), or rendered to a GL texture inside of [pgraph_bind_textures](https://github.com/mborgerson/xemu/blob/c2e0067538fa5d24e57effce1adca172db6e8117/hw/xbox/nv2a/pgraph.c#L6055)
* `bool draw_dirty`
* `bool download_pending`
* `bool upload_pending`


