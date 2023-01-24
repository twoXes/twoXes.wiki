# Strings 

```zig
const std = @import("std");

pub fn main() !void {
const stdout = std.io.getStdOut().writer();

var text = "ny giants"; 
try stdout.print("{any}\n", .{text});

-------------------------------------
:> [9:0]u8@20d815
```

```zig
var text1 = "ny giants".*;
try stdout.print("{any}\n", .{text1});

-------------------------------------
:> { 110, 121, 32, 103, 105, 97, 110, 116, 115 }
```



