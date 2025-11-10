# Raw notes taken during the development of https://github.com/xemu-project/xemu/pull/2514


## xemu nv2a interesting threads

* Application main
  * [xemu.c main](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1314)
  * After initializing state and kicking off all threads repeatedly calls [sdl2_gl_refresh](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1022)
    * Calls [nv2a_get_framebuffer_surface](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L357)
      * [locks the PGRAPHState->renderer_lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L363) 
      * calls the active renderer's `get_framebuffer_surface` callback to get the contents of the active framebuffer binding.
        * For GL, this is [pgraph_gl_get_framebuffer_surface](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L406)
          * [locks the pfifo lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L411)
          * uses [pgraph_gl_surface_get_within](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L417) to get the SurfaceBinding within the VGA region.
          * Assuming the binding is for a valid color buffer:
            * [PGRAPHState sync_complete event is cleared](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L433)
            * [PGRAPHState sync_pending state is set](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L434)
            * [pfifo_kick is called](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L435)
            * [pfifo.lock is released](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L436)
            * [the thread waits on PGRAPHState sync_complete](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/gl/display.c#L437)
      * [unlocks the PGRAPHState->renderer_lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L369) 
    * [Locks the main loop](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1055)
    * [Locks the BQL](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1056)
    * polls for SDL2 events like input
    * Renders the UI
    * [Unlocks the BQL](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1066)
    * [Unlocks the main loop](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1067)
    * [Releases the framebuffer surface using](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1070C5-L1070C37) [nv2a_release_framebuffer_surface](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L374)
      * [Locks the renderer_lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L378)
      * [Broadcasts the framebuffer_released event](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L380)
      * [Unlocks the renderer_lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L381)
    * [Locks the main loop](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1074)
    * [Locks the BQL](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1075)
    * [Calls](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1076C5-L1076C22) console.c's [graphic_hw_update](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/console.c#L136)
      * This calls into [nv2a_vga_gfx_update](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/nv2a.c#L175)
        * Which calls [vga_update_display](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/display/vga.c#L1785)
          * [Which flushes the mmio buffer](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/display/vga.c#L1791)
          * [Depending on the configured graphic_mode](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/display/vga.c#L1807) this may [call vga_draw_graphic](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/display/vga.c#L1812C13-L1812C29)
          * [vga_draw_graphic](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/display/vga.c#L1478) 
            * creates a DisplaySurface if needed
            * potentially updates the vga.vram MemoryRegion
            * etc…
        * Sets the PCRTC VBLANK interrupt as pending and calls [nv2a_update_irq](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/nv2a.c#L25)
      * [Then calls](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/console.c#L147) [graphic_hw_update_done](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/console.c#L129)
        * [This executes any pending coroutines](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/console.c#L132) in the QemuConsole dump_queue
    * [Unlocks the BQL](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1080)
    * [Unlocks the main loop](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1081)
    * [Sleeps/spins to cap framerate at 60 fps](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1086) before returning
* qemu_main
  * Launched from [xemu.c](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1382)
  * Threadproc is [call_qemu_main](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/ui/xemu.c#L1245) which calls into the function pointer [qemu_main](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/system/main.c#L45) which is set to [qemu_default_main](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/system/main.c#L35) by default. 
    * This calls [qemu_main_loop](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/system/runstate.c#L830) which repeatedly calls [main_loop_wait](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L642) 
      * main_loop_wait calls [os_host_main_loop_wait](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L355) 
        * [acquires the default thread context](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L364)
        * [Unlocks the BQL](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L368) with bql_unlock
        * [Unlocks the replay mutex](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L369) with replay_mutex_unlock
        * [Unlocks the xbox main loop mutex](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L372) with qemu_mutex_unlock_main_loop
        * [polls gpollfds->data file descriptors](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L374)
        * [Locks the main loop](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L376) with qemu_mutex_lock_main_loop
        * [replay_mutex_lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L379C5-L379C23)
        * [bql_lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L380C5-L380C16)
        * calls [glib_pollfds_poll](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L339)
        * [releases the default thread context](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/util/main-loop.c#L384C5-L384C27)
* CPU0/TCG
  * [tcg_accel_ops_init](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/accel/tcg/tcg-accel-ops.c#L199)
  * [mttcg_start_vcpu_thread](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/accel/tcg/tcg-accel-ops-mttcg.c#L133)
  * [mttcg_cpu_thread_fn](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/accel/tcg/tcg-accel-ops-mttcg.c#L65)
  * Deadlock condition:
      * MMIO can result in calls to [memory_region_dispatch_write](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/system/memory.c#L1522)
        * … to [memory_region_write_accessor](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/system/memory.c#L480)
          * In the case of APU access, this leads to
            * vp_write => fe_method => voice_lock
              * qemu_spin_lock [while holding the BQL from cputlb](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/accel/tcg/cputlb.c#L2538) 
              * mcpx.apu_thread is holding the spin lock and [waiting on the bql in prepare_mmio_access](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/system/physmem.c#L2820) called from … [voice_get_mask](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/mcpx/apu/vp/vp.c#L99)
              * qemu_main is waiting on the BQL in os_host_main_loop_wait
* pfifo
  * Spawned in [nv2a_init_memory](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/nv2a.c#L217)
  * [pfifo_thread](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L452)
    * [grabs the pfifo lock](http://qemu_spin_unlock/)
    * repeatedly
      * [pgraph_process_pending](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L3169)
        * Lots of lock interaction
      * [pfifo_run_pusher](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L251)
        * Repeatedly processes pushbuffer entries and calls [pfifo_run_puller](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L149)
          * For context object configuration (PGRAPH method 0)
            * [Unlocks the pfifo.lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L188)
            * [Locks pgraph.lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L189)
            * Calls [pgraph_context_switch](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L180) which potentially
              * [sets waiting_for_context_switch to true](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L200)
              * [Unlocks pgraph.lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L201)
              * [bql_lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L202)
              * Sets NV_PGRAPH_INTR_CONTEXT_SWITCH as pending and calls nv2a_update_irq
              * [bql_unlock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L205)
              * [Locks graph.lock again](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L206)
            * Potentially calls [pgraph_method](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L621) to process the command
              * For 0x97 commands, looks up the handler from pgraph_kelvin_methods and invokes them. This is where graph.c DEF_METHODs are processed
            * [Unlocks pgraph.lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L201)
            * [Locks pfifo.lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L202)
          * For typical PGRAPH methods
            * [Unlocks the pfifo lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L223)
            * [Locks the pgraph lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L224)
            * Calls [pgraph_method](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pgraph/pgraph.c#L621) to process the command
              * For 0x97 commands, looks up the handler from pgraph_kelvin_methods and invokes them. This is where graph.c DEF_METHODs are processed
            * [Unlocks the pgraph lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L232)
            * [Locks the pfifo lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L233)
      * pgraph_process_pending_reports(d);
      * [if fifo_kick is false](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L472)
        * [Broadcasts pfifo.fifo_idle_cond](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L473)
        * [Releases pfifo.lock, waits for pfifo.fifo_cond to be signaled, and reacquires pfifo.lock](https://github.com/xemu-project/xemu/blob/db8d27b9f4a5f04352aa240e1cb223c7d1f126ea/hw/xbox/nv2a/pfifo.c#L476C13-L476C27)
* DMA threads
