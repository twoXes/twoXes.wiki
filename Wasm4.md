Wasm4 makes 160x160 4 color pallette games with a max cart memory of 58976KB as defined in [runtime.c](https://github.com/aduros/wasm4/blob/main/runtimes/native/src/runtime.c):
```c
#define WIDTH 160
#define HEIGHT 160

typedef struct {
    uint8_t _padding[4];
    uint32_t palette[4];
    uint8_t drawColors[2];
    uint8_t gamepads[4];
    int16_t mouseX;
    int16_t mouseY;
    uint8_t mouseButtons;
    uint8_t systemFlags;
    uint8_t _reserved[128];
    uint8_t framebuffer[WIDTH*HEIGHT>>2];
    uint8_t _user[58976];
} Memory
```

Taking Wasm4s demo SNAKE cartridge we can learn about the structure of a wasm4 program.

It begins with the usual section 01 - type declarations, with what seems like only two types - i32, i64: 
```assembly
(module
 (type $i32_i32_=>_none (func (param i32 i32)))
 (type $i32_=>_none (func (param i32)))
 (type $i32_i32_=>_i32 (func (param i32 i32) (result i32)))
 (type $i32_=>_i32 (func (param i32) (result i32)))
 (type $i32_i32_i32_=>_none (func (param i32 i32 i32)))
 (type $none_=>_none (func))
 (type $i32_i32_i32_i32_=>_none (func (param i32 i32 i32 i32)))
 (type $none_=>_i32 (func (result i32)))
 (type $i32_i32_i32_=>_i32 (func (param i32 i32 i32) (result i32)))
 (type $i64_=>_i64 (func (param i64) (result i64)))
 (type $none_=>_f64 (func (result f64)))
 (type $i32_i32_i32_i32_i32_i32_=>_none (func (param i32 i32 i32 i32 i32 i32)))
 (type $i32_i32_i32_i32_i32_i32_i32_i32_i32_=>_none (func (param i32 i32 i32 i32 i32 i32 i32 i32 i32)))
```
Then imports (from the runtime.h file????):

```assembly
 (import "env" "memory" (memory $0 1 1))
 (import "env" "tone" (func $wasm4/tone (param i32 i32 i32 i32)))
 (import "env" "blit" (func $wasm4/blit (param i32 i32 i32 i32 i32 i32)))
 (import "env" "textUtf16" (func $wasm4/textUtf16 (param i32 i32 i32 i32)))
 (import "env" "rect" (func $wasm4/rect (param i32 i32 i32 i32)))
 (import "env" "blitSub" (func $wasm4/blitSub (param i32 i32 i32 i32 i32 i32 i32 i32 i32)))
 (import "env" "line" (func $wasm4/line (param i32 i32 i32 i32)))
 (import "env" "hline" (func $wasm4/hline (param i32 i32 i32)))
 (import "env" "vline" (func $wasm4/vline (param i32 i32 i32)))
 (import "env" "oval" (func $wasm4/oval (param i32 i32 i32 i32)))
 (import "env" "diskr" (func $wasm4/diskr (param i32 i32) (result i32)))
 (import "env" "diskw" (func $wasm4/diskw (param i32 i32) (result i32)))
 (import "env" "traceUtf16" (func $wasm4/traceUtf16 (param i32 i32)))
```
But then wasm sections [3,4,5] (functions, table and memory) are skipped. Perhaps memory is skipped because in `main.c` we have: 
```c
    uint8_t* memory = w4_wasmInit();
    w4_runtimeInit(memory, &disk);
```
which leads us back to [runtime.c](https://github.com/aduros/wasm4/blob/main/runtimes/native/src/runtime.c) which declares:
```c
void w4_runtimeInit (uint8_t* memoryBytes, w4_Disk* diskBytes) {
    memory = (Memory*)memoryBytes;
    disk = diskBytes;
    firstFrame = true;

    // Set memory to initial state
    memset(memory, 0, 1 << 16);
    w4_write32LE(&memory->palette[0], 0xe0f8cf);
    w4_write32LE(&memory->palette[1], 0x86c06c);
    w4_write32LE(&memory->palette[2], 0x306850);
    w4_write32LE(&memory->palette[3], 0x071821);
    memory->drawColors[0] = 0x03;
    memory->drawColors[1] = 0x12;
    w4_write16LE(&memory->mouseX, 0x7fff);
    w4_write16LE(&memory->mouseY, 0x7fff);

    w4_apuInit();
    w4_framebufferInit(&memory->drawColors, memory->framebuffer);
}
```
a memory mapping as we have seen in the Memory struct with the inital state declaring the palette and the audio & frameBuffer initialized. 

Instead back in SNAKE we have section 6 - globals:

```assembly
(global $wasm4/SCREEN_SIZE i32 (i32.const 160))
 (global $wasm4/PALETTE i32 (i32.const 4))
 (global $wasm4/DRAW_COLORS i32 (i32.const 20))
 (global $wasm4/GAMEPAD1 i32 (i32.const 22))
 (global $wasm4/GAMEPAD2 i32 (i32.const 23))
 (global $wasm4/GAMEPAD3 i32 (i32.const 24))
 (global $wasm4/GAMEPAD4 i32 (i32.const 25))
 (global $wasm4/MOUSE_X i32 (i32.const 26))
 (global $wasm4/MOUSE_Y i32 (i32.const 28))
 (global $wasm4/MOUSE_BUTTONS i32 (i32.const 30))
 (global $wasm4/SYSTEM_FLAGS i32 (i32.const 31))
 (global $wasm4/NETPLAY i32 (i32.const 32))
 (global $wasm4/FRAMEBUFFER i32 (i32.const 160))
 (global $wasm4/BUTTON_1 i32 (i32.const 1))
 (global $wasm4/BUTTON_2 i32 (i32.const 2))
 (global $wasm4/BUTTON_LEFT i32 (i32.const 16))
 (global $wasm4/BUTTON_RIGHT i32 (i32.const 32))
 (global $wasm4/BUTTON_UP i32 (i32.const 64))
 (global $wasm4/BUTTON_DOWN i32 (i32.const 128))
 (global $wasm4/MOUSE_LEFT i32 (i32.const 1))
 (global $wasm4/MOUSE_RIGHT i32 (i32.const 2))
 (global $wasm4/MOUSE_MIDDLE i32 (i32.const 4))
 (global $wasm4/SYSTEM_PRESERVE_FRAMEBUFFER i32 (i32.const 1))
 (global $wasm4/SYSTEM_HIDE_GAMEPAD_OVERLAY i32 (i32.const 2))
 (global $wasm4/BLIT_1BPP i32 (i32.const 0))
 (global $wasm4/BLIT_2BPP i32 (i32.const 1))
 (global $wasm4/BLIT_FLIP_X i32 (i32.const 2))
 (global $wasm4/BLIT_FLIP_Y i32 (i32.const 4))
 (global $wasm4/BLIT_ROTATE i32 (i32.const 8))
 (global $wasm4/TONE_PULSE1 i32 (i32.const 0))
 (global $wasm4/TONE_PULSE2 i32 (i32.const 1))
 (global $wasm4/TONE_TRIANGLE i32 (i32.const 2))
 (global $wasm4/TONE_NOISE i32 (i32.const 3))
 (global $wasm4/TONE_MODE1 i32 (i32.const 0))
 (global $wasm4/TONE_MODE2 i32 (i32.const 4))
 (global $wasm4/TONE_MODE3 i32 (i32.const 8))
 (global $wasm4/TONE_MODE4 i32 (i32.const 12))
 (global $wasm4/TONE_PAN_LEFT i32 (i32.const 16))
 (global $wasm4/TONE_PAN_RIGHT i32 (i32.const 32))
 (global $~lib/rt/itcms/total (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/threshold (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/state (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/visitCount (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/pinSpace (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/iter (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/toSpace (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/white (mut i32) (i32.const 0))
 (global $~lib/rt/itcms/fromSpace (mut i32) (i32.const 0))
 (global $~lib/rt/tlsf/ROOT (mut i32) (i32.const 0))
 (global $main/Direction.NONE (mut i32) (i32.const 0))
 (global $~lib/math/random_seeded (mut i32) (i32.const 0))
 (global $~lib/math/random_state0_64 (mut i64) (i64.const 0))
 (global $~lib/math/random_state1_64 (mut i64) (i64.const 0))
 (global $~lib/math/random_state0_32 (mut i32) (i32.const 0))
 (global $main/game (mut i32) (i32.const 0))
 (global $main/Direction.RIGHT (mut i32) (i32.const 0))
 (global $main/Direction.LEFT (mut i32) (i32.const 0))
 (global $main/Direction.UP (mut i32) (i32.const 0))
 (global $main/Direction.DOWN (mut i32) (i32.const 0))
 (global $~lib/memory/__stack_pointer (mut i32) (i32.const 23460))
```

 
* [Wasm4 Playground](https://grantshandy.github.io/wasm4-playground/)

- [One Slime Army](https://github.com/ibillingsley/wasm4-gamejam) - Zig
- [Assemblio](https://github.com/luehmann/assemblio) - Zig
- [Rolling Hills](https://github.com/samhattangady/rolling_hills) - Zig
- [Strikeforce](https://github.com/iszn11/wasm4-jam2) - Zig
- [ZoopZoop Adventures](https://github.com/Gertkeno/ZoopZoopAdventuresSeven) - Zig
- [ZxZ](https://github.com/drcz/ZxZ) - C
- [Lime Volleyball](https://github.com/aduros/lime-volleyball) -  C
- [AntCopter](https://github.com/edubart/antcopter) - Lua
- [Meteroids](https://github.com/jzeiber/wasm4-meteoroids) - C

![image](https://user-images.githubusercontent.com/64801585/214732072-5740f963-522c-49a8-80e1-d785f7c2effd.png)

2bpp (literally two bits per pixel), two bitplanes are used to account for the increase in color (as $03 = #04 = %00000011). Essentially, each byte represents a row, and to get the color index, we have to combine the two. 0 and 0 = transparent in the SNES' case, 0 and 1 = green, so on and so forth.



| Gamepad Bit | Button |
|-- | -- |
| 0 | BUTTON_1 (1)| 
| 1 | BUTTON_2 (2)|
| 2 | Unused |
| 3 | Unused |
| 4 | BUTTON_LEFT (16) | 
| 5 | BUTTON_RIGHT (32)|
| 6 | BUTTON_UP (64)|
| 7 | BUTTON_DOWN (128)|