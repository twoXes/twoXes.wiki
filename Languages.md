# Zig 

Examples of a string in Zig being a null-terminated string literal. ([3:0] - the zero is the null termination. 

```zig
const std = @import("std");

pub fn main() !void {
const stdout = std.io.getStdOut().writer();

var text01 = "zig"; 
try stdout.print("{any}\n", .{text01});
------------------------------------
:> [3:0]u8@20dae6
```

Example of a dereference with .* operator, creates a new copy of the string created as an array. 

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
var text01 = "zig";
text01[0] = 'f';
--------------------------------------
:> <source>:33:5: error: cannot assign to constant
```

```zig
var text02 = "zig".*;
text02[0] = 'f';
try stdout.print("{any}\n", .{text02});
--------------------------------------
:> { 102, 105, 103 }
```

```zig
const text03 = [_]u8{'z','i','g'};
text03[0] = 'f';
try stdout.print("{any}\n", .{text03});
------------------------------------
:> <source>:30:6: error: cannot assign to constant
```

```zig
var ziggy = "ziggy";
var triggy = ziggy.*;

try stdout.print("{any}\n", .{ziggy});
try stdout.print("{any}\n", .{triggy});
------------------------------------
:> [5:0]u8@20d9d5
:> {  122, 105, 103, 103, 121 }
```

# C++

.h extension is now reserved for C headers only. New headers have no extension and are in the std namespace. 

C++ uses single quotation marks for a character and double quotation marks for a string





