# Kirby 64 Code and Asset Structure

## Decompiled Assets

### How N64 ROMs are structured

N64 ROMs are split into various segments of the static ROM image file, which can be swapped into and out of console RAM dynamically. Since the default boot process for the N64 only copies the first 1MB of RAM off the console, this must be populated with low-level functions and a system for loading and unloading overlays of additional code.

Overlays are segments of the ROM data which can be loaded in a memory-bank-like setup to swap in or out code based on the game state. They can be written over an arbitrary span of consecutive RAM (via DMA swapping?), and the core game_tick function in the Kirby 64 codebase uses a game state object to dynamically swap in and out different sets of overlays.

Overlays ovl1 and ovl2 are always loaded, and constitute the core "engine" of Kirby 64. Other overlays can be loaded and unloaded dynamically, but overlays may interfere with existing code if they are loaded simultaneously. This is the main method used for loading and unloading code for different levels or game scenes.

Example: Overlays 3 and 4 cover some of the same segments, so they cannot be loaded; however, overlays 3, 7, and 11 do not, so they can be loaded simultaneously into different sections of memory.

### Memory Map
The memory map is defined in kirby64.yaml, and controls how the ROM is compiled from static assets. Segments are defined to a specific span of memory, the type of memory (code vs bin vs header), and whether they are static or overlay segments, as well as which subsegments must be loaded.

#### Segments
We have 3 static segments and 20 overlay segments (ovl1 through ovl20). Here's what each one does!

##### Header (0x0000 to 0x003F)
Dummy header area; contains a static header identifying the ROM name and size.

##### Boot (0x0040 to 0x1000)
Boot sector; contains a static binary image which the N64 uses to find the Entry Point of the program.

##### Main
The main segment is always loaded; it contains vital low-level code for starting the game and provides the core libraries that the rest of the game engine uses to function.

- entry [hasm] - The Entry Point for the N64 program. Finds and runs the `cboot` function.
- main/main.c - The N64 program's entry point. Creates the core threads of the game engine:
    - gIdleThread (thread1_idle()) (1)
    - ??? (2)
    - gSchedThread (scThreadMain()) (3)
    - gAudioThread (auThreadMain()) (4)
    - gGameThread (thread5_game()) (5)
    - gControllerThread (contMain()) (6)
- main/sched.c - Task scheduler
- main/dma.c - Direct Memory Access (bulk copying)
- main/contpad.c - Control Pad interface
- main/gtl.c - Graphic Tesselation(?) Library (3D)
- main/memory_layer.c - Memory Layer (pool allocs)
- main/vi.c - Video Interface
- main/rdp_reset.c - Renderer Display Port reset
- main/object_manager.c - Handles GObj game objects
- main/object_helpers.c - Handles sleep/pause/resume of GObjs
- main/anim.c - Skeletal animation routines
- main/render.c - Viewport rendering routines (camera/UI)
- main/math.c - Math routines
- main/lbvector.c - Vector implementation
- main/lbmatrix.c - Matrix implementation
- main/audio.c - Audio routines
- [padding]
- main/fault.c - Error handling
- libn_audio (library) - Core N64 Audio library
- libultra_rom (library) - Core N64 HID library code
- main/n_aspMain (textbin) - Nintendo ASP content (audio signal processing? maybe static audio samples?)
- Various data spans:
    - main/gspF3DEX2_fifo
    - main/gspL3DEX2_fifo
    - main/gspS2DEX2_fifo
    - main/main.c (.data)
    - mainseg.2
    - main/rdp_reset.c (.data)
    - main/object_manager.c (.data)
    - mainseg.2.0
    - main/math.c (.data)
    - main/sintable
    - main/audio
    - main/fault.c (.data)
    - mainseg.2.2
- libultra_rom (library) - Core N64 HID library .data
- Various rodata (read-only data) spans:
    - main/main.c (.rodata)
    - main/sched.c (.rodata)
    - main/dma.c (.rodata)
    - main/contpad.c (.rodata)
    - main/gtl.c (.rodata)
    - main/memory_layer.c (.rodata)
    - main/object_manager.c (.rodata)
    - main/object_helpers.c (.rodata)
    - main/anim.c (.rodata)
    - main/render.c (.rodata)
    - main/math.c (.rodata)
    - main/lbmatrix.c (.rodata)
    - mainseg.0.1
    - main/audio.c (.rodata)
    - main/fault.c (.rodata)
    - mainseg.1
    - mainseg.2
    - Various libultra_rom (library) entries
    - main/n_aspMain
    - main/gspF3DEX2_fifo
    - main/gspL3DEX2_fifo
    - main/gspS2DEX2_fifo
- Various VRAM .bss segments

##### Ovl1 (0x0043790)
Overlay 1 contains the bulk of the main game functions, utilities, sprite utils, level names, etc.


