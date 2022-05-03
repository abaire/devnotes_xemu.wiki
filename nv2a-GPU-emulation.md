Other resources:
[envytools](https://github.com/envytools/envytools)
[nxdk_pgraph_tests](https://github.com/abaire/nxdk_pgraph_tests/wiki)

Files of interest:

* [pgraph](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/pgraph.c) - responsible for processing nv2a pushbuffer commands and translating them into OpenGL.
* [shaders](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/shaders.c), [vsh](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/vsh.c), [psh](https://github.com/mborgerson/xemu/blob/master/hw/xbox/nv2a/psh.c) - Responsible for emulating the fixed function and programmable shader pipelines. `shaders.c` covers common setup, `vsh.c` is the vertex shader, `psh` is the pixel/fragment shader (the color combiners). See [this page](https://github.com/abaire/nxdk_pgraph_tests/wiki/nv2a-pixel-shaders-(combiner-stages)) for some info on the color combiners.
