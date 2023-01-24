# Strings 

```zig
const std = @import("std");

pub fn main() !void {
const stdout = std.io.getStdOut().writer();

var text01 = "zig"; 
try stdout.print("{any}\n", .{text01});

-------------------------------------
:> [3:0]u8@20dae6
```

```zig
var text02 = "zig".*;
try stdout.print("{any}\n", .{text02});

-------------------------------------
:>  {122, 105, 103 }
```

```zig
const text03 = [_]u8{'z','i','g'};
try stdout.print("{any}\n", .{text03});

--------------------------------------
:>  {122, 105, 103 }
```

```zig
text01[0] = 'f';

--------------------------------------
:> <source>:33:5: error: cannot assign to constant
```
```zig
text02[0] = 'f';
try stdout.print("{any}\n", .{text02});

--------------------------------------
:> { 102, 105, 103 }
```

```zig
text03[0] = 'f';
try stdout.print("{any}\n", .{text03});

------------------------------------
:> <source>:30:6: error: cannot assign to constant
```




