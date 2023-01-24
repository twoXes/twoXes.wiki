# Strings 

```zig
const std = @import("std");

pub fn main() !void {
const stdout = std.io.getStdOut().writer();

var text = "zig"; 
try stdout.print("{any}\n", .{text});

-------------------------------------
:> [3:0]u8@20dae6
```

```zig
var text = "zig".*;
try stdout.print("{any}\n", .{text});

-------------------------------------
:>  {122, 105, 103 }
```

```zig
const text = [_]u8{'z','i','g'};
try stdout.print("{any}\n", .{text});

--------------------------------------
:>  {122, 105, 103 }
```



