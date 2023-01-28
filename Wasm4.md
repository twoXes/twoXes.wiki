```web assembly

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