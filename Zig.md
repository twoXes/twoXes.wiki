# Strings 

```zig
pub fn main() !void {
const stdout = std.io.getStdOut().writer();

var text = "ny giants"; 
try stdout.print("{any}\n", .{text});

-------------------------------------
:> [9:0]u8@20d815
```


