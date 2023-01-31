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
The control pad in Wasm4 is represented in a single bit. 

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

| Direction | Hex | Binary | Number |
|   ---     | --- |   ---  |   ---  |
|   left    | 0x10 | 00010000 | 16 |
|right button | 0x20 | 00100000 | 32 |  
| up        | 0x40 | 01000000 | 64 |
| down      | 0x80 | 10000000 | 128 | 
 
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
- [Good example of Wat in tic tac toe game](https://github.com/alexdovzhanyn/WebAssembly_TicTacToe/tree/master/priv/wat)

![image](https://user-images.githubusercontent.com/64801585/214732072-5740f963-522c-49a8-80e1-d785f7c2effd.png)

2bpp (literally two bits per pixel), two bitplanes are used to account for the increase in color (as $03 = #04 = %00000011). Essentially, each byte represents a row, and to get the color index, we have to combine the two. 0 and 0 = transparent in the SNES' case, 0 and 1 = green, so on and so forth.


NES 6502
---

Wasm4 has many similarities to NES programming so we can learn from both: 

NES 6502 Memory Mapping 

|  From |   To  | 	Contains | 
| ----- | ----- | --------  | 
| $0000 | $07FF | NES 2k RAM |
| $0800 |	$1FFF |	Copy of above RAM |
| $2000 |	$2007 |	PPU Registers | 
| $2008 | $3FFF | Copy of PPU |
| $4000 |	$4017 |	APU and I/O Ports |
| $4018 |	$4020 |	Unused |
| $4020 |	$5FFF |	Cartridge Ram/Rom |
| $6000 |	$7FFF |	Battery backed up RAM
| $8000 |	$FFF9 |	ROM |
| $FFFA |	$FFFB |	NMI interrupt (Vblank) |
| $FFFC |	$FFFD |	Reset Vector |
| $FFFE |	$FFFF |	IRQ/BRK vector | 

	PPU Registers 

|   Name   | Address |   Bits     |     Note | 
| -------- | ------- | ---------  | ------------ |
| PPUCTRL  | $2000   | VPHB SINN  | NMI enable (V), PPU master/slave (P), sprite height (H), background tile select (B), sprite tile select (S), increment mode (I), nametable select (NN) |
| PPUMask  | $2001   | BGTs bMmG  | color emphasis (BGR), sprite enable (s),background enable (b), sprite left column enable (M), background left column enable (m), greyscale (G) |
| PPStatus | $2002   | VS0- ----  |   vblank (V), sprite 0 hit (S), sprite overflow (O); read resets write pair for $2005/$2006 |         
| OAMADDR  | $2003   | aaaa aaaa  | OAM read/write address | 
| OAMDATA  | $2004   | dddd dddd  | OAM data read/write | 
| PPScroll | $2005   | xxxx xxxx  | scroll position - two writes: x scroll, y scroll | 
| PPUADDR  | $2006   | aaaa aaaa  | PPU read/write address (two writes: most significant bite, least significant bite) | 
| PPUDATA  | $2007   | dddd dddd  | PPU data read/write |
| OAMDMA   | $4014   | aaaa aaaa  | OAM DMA high address | 

	VRAM Registers

| From  | To    | Contains |
| ----- | ----- | -------------- |
| $0000 |	$0FFF |	Pattern Table 0 |
| $1000 |	$1FFF |	Pattern Table 1 |
| $2000 |	$23BF |	NameTable 0 (32x30) |
| $23C0 |	$23FF |	Attribute Table 0 |
| $2400 |	$27BF |	NameTable 1 (32x30) |
| $27C0 |	$27FF | Attribute Table 1 |
| $2800 | $2BBF |	NameTable 2 (32x30) (Extra Ram Only) |
| $2BC0 |	$2BFF | Attribute Table 2 (Extra Ram Only) |
| $2C00 |	$2FBF |	NameTable 3 (32x30) (Extra Ram Only) |
| $2FC0 |	$2FFF |	Attribute Table 3 (Extra Ram Only) |
| $3000 |	$3EFF |	Copy of $2000-$2EFF |
| $3F00 | $3F1F | Palette definitions |
| $3F20 |	$3FFF |	Copies of $3F00-$3F1F | 

A nametable is a 1024 byte area of memory used by the PPU to lay out
backgrounds.
  * Each nametable byte controls one 8x8 pixel cell.
  * Each nametable has 30 rows of 32 tiles for 960 bytes ($3C0)  

ZeroPage = first 255 bites (FF)

## NES BoilerPlate for each cartridge 

```
;---------NES HEADER ----------------

  .inesprg 1 ; ines program code 1 bank of 16kb 
  .ineschr 1 ; ines character mode 1 x 8kb character bank
  .inesmap 0 ; ines map - mappers are the config of cartridge
  .inesmir 1 ; background mirroring
    * 0 = horizontal (1942)
    * 1 = vertical (Super Mario Bros) 
    * 2 = Single screen - no scrolling (Tetris)
    * 3 = Four Screen - Games that use all 4 nametable screens  

;-------------------------------------
;-------------------------------------
;---------Bank 0---------------------

    * Bank Switching allows swapping cartridge memory map into NES address

.bank 0
.org $C000 ; one of the standard start of rom address | also $8000

RESET SUBROUTINE:
  SEI ; SEI (set interupt) disables interupt requests (IRQ) - CLI (clear interupt) enables interupts 
  CLD ; disable 6502 decimal mode - not used in NES (clear decimal)  
  LDX #$40  ; load the number 64 into X
  STX $4017 ; store $40 in r  register $4017 - disable sound? (why 64?)  
  LDX #$FF ; load 255 into x accumulator
  TXS ; transfer x to the stack pointer - sets up the stack 
  INX ; now x = 0; because INcrementX from #FF(255) is not #$100(256) but $00 
  STX $2000 ; store x  in address $2000 - the PPU is big-endian= disable NMI
  STX $2001 ; store x in address $2001
  STX $4010 ; store in in $4010 which is the DMC (audio sampling?) interupt

vblankwait01: ; two vblank waiting periods to make sure memory is cleared for ppu
  BIT $2002 ; bigend of $2002 is vblank of  ppu - BLT acts as & which skips
  BPL vblankwait01 ; branch on plus 

clearmemory:
  LDA #$00
  STA $0000, x
  STA $0100, x
  STA $0200, x 
  STA $0400, x
  STA $0500, x
  STA $0600, x
  STA $0700, x
  LDA #$FE
  STA $0300, x
  INX
  BNE clearmemory ; branch on not equal 

vblankwait02: ; second wait for vblank (two cycles for ppu ready) 
  BIT $2002
  BPL vblankwait02

ForeverLoop:
  JMP ForeverLoop ; loop for screen refresh 60fps by NMI 

```  