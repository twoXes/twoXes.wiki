> At its core WebAssembly is a virtual instruction set architecture (virtual ISA).

Among the many important uses of Wasm, is the move from VM -> container -> Wasi runtime. By solving the coldstart (terrible startup times) problem (Wasm now executing code in milliseconds from zero). Wasm in general has a huge place in the future of serverless & containerized microservice application development.  

Web Assembly :spider_web: :building_construction: is a [binary](https://www.computerhope.com/jargon/b/binary.htm) instruction format for a [stack](https://www.geeksforgeeks.org/introduction-to-stack-data-structure-and-algorithm-tutorials/) based :plate_with_cutlery: [virtual machine](https://azure.microsoft.com/en-gb/resources/cloud-computing-dictionary/what-is-a-virtual-machine/). 

Wasm executes at [near native speed](https://evilmartians.com/chronicles/hands-on-webassembly-try-the-basics) in a memory safe [sandbox](https://en.wikipedia.org/wiki/Sandbox_(computer_security)) compiled in single pass [Jit](https://en.wikipedia.org/wiki/Just-in-time_compilation) or [AOT](https://en.wikipedia.org/wiki/Ahead-of-time_compilation). 

The intention is [portability](https://github.com/WebAssembly/design/blob/main/Portability.md) for many Isa, OS, and web/non-web targets :dart: .  

[Binary](https://webassembly.github.io/spec/core/binary/index.html) format is paired with a delightful [text](https://webassembly.github.io/spec/core/text/index.html) :open_book: format to encompass the Wasm souffle :custard: .

Wat uses S expressions in the lisp tradition, so a web assembly module is represented as one big tree of S-expressions. 
Functions are declared with typed parameters, typed local variables and a body. 
```assembly
(func (param i32) (param f32) (local f64)
```

In Wat parameters and local variables can be named by putting the name before the type: 

```assembly
 (func (param $p1 i32) (param $p2 f32) (local $loc f64) …)
```
and for convienence the function itself can also be named 

```assembly
  (func $add (param $number1 i32) (param $number2 i32) (result i32)
    local.get $number1
    local.get $number2
    i32.add
)
```


- [Web Assembly Website](http://webassembly.org/) | :keyboard: [code](https://github.com/webassembly)
- [WebAssembly MDN](https://developer.mozilla.org/en-US/docs/WebAssembly)
- [Web AssemblyScript 1.0 Specification](https://www.w3.org/TR/wasm-core-1/)
- [WebAssembly 2.0 Draft Specification](https://webassembly.github.io/spec/core/bikeshed/)
- [WebAssembly OpCodes](https://pengowray.github.io/wasm-ops/)
- [WebAssembly Reference Interpreter](https://github.com/WebAssembly/spec/tree/main/interpreter) - super helpful in understanding wasm source code 
- [Bytecode Alliance](https://bytecodealliance.org/)


* WebAssembly is [little endian](https://github.com/WebAssembly/design/issues/1212) and has four primary types, making [instructions](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Numeric) easy to understand (for example):

| Type |   Const(OpCode)    | Add(OpCode)    | GreaterThan | 
|:---: |     ---            |     ---        |    :---:    | 
| i32  |  i32.const (0x41)  | i32.add (0x6a) | i32.gt_s i.32gt_u |
| i64  |  i64.const ( 0x42) | i64.add (0x7c) | i64.gt_s i.64gt_u | 
| f32  |  f32.const (0x43)  | f32.add (0x92) | f32.gt |
| f64  |  f64.const (0x44)  | f64.add (0xa0) | f64.gt | 

* Integer types have signed and unsigned instructions for many operations including:

* [greater than](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Numeric/Greater_than), [less than](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Numeric/Less_than), [greater or equal](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Numeric/Greater_or_equal), [less or equal](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Numeric/Less_or_equal), [division](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Numeric/Division), [remainder](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Numeric/Remainder) and more. 

* There is a single 128 bit wide vector type representing different types of packed data.

| Id | Section | Notes |
| :---:  |  :---:    |  :---:   |
| 0  | custom  | debugging information or third-party extensions. |
| 1  |  type   | a list of each unique function signature used throughout the module. |
| 2  | import  | declares external dependencies listing module name, field name & type for each function, value or data required. |
| 3  | function | declares indexes for each function later defined in the code section, where position in the list is function’s index and value its type. |
| 4  | table   |  |
| 5  | memory  | defines the optional memory of module by defining its initial size and optionally how large it is expected to expand. |
| 6  | global  | declares any number of mutable or immutable global variables for the module. |
| 7  | export  | declares any parts of module that can be accessed by host environment, not including special start function. |
| 8  | start   | function index for modules on load, make a module an executable, initialize globals. |
| 9  | element | initialize contents of a table. |
| 10 | code    | all code for all functions in the module. |
| 11 | data    | initialize imported or local memory. |
| 12 | data count | |  

* [WebAssembly Text Format](https://developer.mozilla.org/en-US/docs/WebAssembly/Understanding_the_text_format) makes the binary form of Wasm human readable :woman_technologist: . 

* The fundamental unit of Wasm remains, the module - as a tree :deciduous_tree: of nodes, in [S-expression](https://www.cs.unm.edu/~luger/ai-final2/LISP/CH%2011_S-expressions,%20The%20Syntax%20of%20Lisp.pdf) format which is not that suprising since JIT compilaton was innovated by [McCarthy](http://www-formal.stanford.edu/jmc/recursive.pdf)  

```webAssembly

(module)

```

outputs


```
0000000: 0061 736d              ; WASM_BINARY_MAGIC 
0000004: 0100 0000              ; WASM_BINARY_VERSION
```

The Wasm binary magic which equals the string '\0asm' identifies the file as a Wasm binary.

At module instantiation, a memory object is automatically created if it is not specified (*WebAssembly.Memory*) . Internally the JS engine creates an [ArrayBuffer](https://hacks.mozilla.org/2017/06/a-cartoon-intro-to-arraybuffers-and-sharedarraybuffers/)  

Wasm technique to [speed up matrix mulitiplication 120x](https://jott.live/markdown/mm_wasm)


- [WASI](https://wasi.dev/) - The Web Assembly System Interface. Life outside the browser. Standardizes what happens in the import section of the wasm file.  
- [Web Assembly Binary Toolkit (Wabt)](https://github.com/WebAssembly/wabt)
- [AssemblyScript](https://www.assemblyscript.org/) | :keyboard: [code](https://github.com/AssemblyScript/assemblyscript) - Typescript like language for Wasm.
- [Wasmer](https://wasmer.io/) | :keyboard: [code](https://github.com/wasmerio/wasmer) - WebAssembly :running_woman: runtime.
- [WasmTime](https://wasmtime.dev/) | :keyboard: [code](https://github.com/bytecodealliance/wasmtime) - WebAssembly :running_woman: runtime.
- [WasmEdge](https://wasmedge.org/) - Wasm :running_woman: runtime for cloud :cloud: native , edge.
- [Wasm3](https://github.com/wasm3/wasm3) - Wasm :running_woman: runtime.
- [WAMR](https://github.com/bytecodealliance/wasm-micro-runtime) - WebAssembly Micro :running_woman: runtime for IoT, [confidential compute](https://github.com/Ramb0a/awesome-confidential-computing), etc.
- [Binaryen](https://github.com/WebAssembly/binaryen) a Wasm compiler often used to minimize code size through optimizations.
- [Emscripten](http://kripken.github.io/emscripten-site/) | :keyboard: [code](https://github.com/emscripten-core/emscripten) - [LLVM](https://llvm.org/) to WebAssembly compilation that takes care of simulating many system’s capabilities inside the browser. Also integrates Binaryen to optimize Wasm binary.   
- [Wasm-Pack](https://rustwasm.github.io/wasm-pack/) | :keyboard: [code](https://github.com/rustwasm/wasm-pack) - Rust :crab: + Wasm tooling 
- [Docker + Wasm](https://www.docker.com/blog/build-share-run-webassembly-apps-docker/) - docker now calls itself Docker + Wasm
- [Blazor](https://dotnet.microsoft.com/apps/aspnet/web-apps/client) - C# webDev via Wasm. 
- [Enarx](https://enarx.dev/) - Confidential Computing with Web Assembly.
- [VeraCruz](https://veracruz-project.com/)
- [Yew](https://yew.rs/) | :keyboard: [code](https://github.com/yewstack/yew) - Front End apps in Rust :crab: & Web Assembly. 
- [Perspective](https://perspective.finos.org/) | :keyboard: [code](https://github.com/finos/perspective) - Data visualization for large/streaming datasets.
- [FFMPEG Wasm](https://ffmpegwasm.netlify.app/) | :keyboard: [code](https://github.com/ffmpegwasm/ffmpeg.wasm) - FFMPEG :musical_note: in the browser.
- [Pyodide](https://pyodide.org/en/stable/)| :keyboard: [code](https://github.com/pyodide/pyodide) - Python :snake: in the browser via Wasm.
- [Jupyterlite](https://jupyterlite.readthedocs.io/en/latest/_static/lab/index.html) | :keyboard: [code](https://github.com/jupyterlite/jupyterlite) - Jupyter :ringed_planet: in the browser via pyodide/Wasm. 
- [Spin](https://developer.fermyon.com/spin/index) | :keyboard: [code](https://github.com/fermyon/spin) - Cloud microservices via Wasm. 
- [RunWasi](https://github.com/containerd/runwasi)
- [Krustlet](https://krustlet.dev/) - :zombie: [dead](https://github.com/docker/roadmap/issues/426#issuecomment-1315544410) project with lots of potential and lives on in other projects 
- [Wasm4](https://wasm4.org/) | :keyboard: [code](https://github.com/aduros/wasm4) - Retro games for Wasm. :joystick:
- [Wasi: a New Kind of System Interface](https://youtu.be/zFfwvEFvz-g) - Lin Clark cartoons + more 
- [WebAssembly and Containers](https://youtu.be/OGcm3rHg630) - Ceo of Fermyon demonstrates Wasm microservice architecture
- [Raw Wasm Demo Scene](https://www.youtube.com/watch?v=qEq3F9Z8z6w&ab_channel=WebAssemblySummit) - Tiny games :joystick: in raw wasm - the future of [demoscene](https://en.wikipedia.org/wiki/Demoscene) :interrobang:
- [Wasm + Wasi programming stream](https://youtu.be/2qV-1JhxWeE) - The best description of Wasi around :grey_question:
- (2021) [An Empirical Study of Real-World WebAssembly Binaries: Security, Languages, Use Cases](https://dlehmann.eu/publications/WasmBench-www2021.pdf)
- (2021) [The History of LISP](http://www.softwarepreservation.org/projects/LISP/)
- (2019) [Weakening Web Assembly](https://github.com/WebAssembly/spec/blob/main/papers/oopsla2019.pdf)
- (2019) [Memory Safety Preservation for WebAssembly](https://arxiv.org/abs/1910.09586)
- (2018) [How LISP Became God's Own Programming Language](https://twobithistory.org/2018/10/14/lisp.html)
- (2017) [Bringing the Web up to Speed with WebAssembly](https://github.com/WebAssembly/spec/blob/master/papers/pldi2017.pdf)
- (2002) [The Roots of LISP](http://languagelog.ldc.upenn.edu/myl/llog/jmc.pdf)
- (1996) [Structure and Interpretation of Computer Programs](https://web.mit.edu/alexmv/6.037/sicp.pdf)
- (1960) [Recursive Functions of Symbolic Expressions and Their Computation by Machine, Part I](http://www-formal.stanford.edu/jmc/recursive.pdf)

- [WebAssembly Reference Manual](https://github.com/sunfishcode/wasm-reference-manual)
- [Rust and WebAssembly](https://rustwasm.github.io/docs/book/)
- [Bytecode Alliance Announcement](https://bytecodealliance.org/articles/announcing-the-bytecode-alliance) - Lin Clark (2019)
- [Creating Web Assembly Instances w/ JS](https://hacks.mozilla.org/2017/07/creating-a-webassembly-module-instance-with-javascript/) - Lin Clark
- [Memory in Web Assembly](https://hacks.mozilla.org/2017/07/memory-in-webassembly-and-why-its-safer-than-you-think/) - Lin Clark
- [Web Assembly Table Imports](https://hacks.mozilla.org/2017/07/webassembly-table-imports-what-are-they/) - Lin Clark
- [Avoiding Race Conditions in SharedArrayBuffers](https://hacks.mozilla.org/2017/06/avoiding-race-conditions-in-sharedarraybuffers-with-atomics/)
- [Crash Course in Assembly](https://hacks.mozilla.org/2017/02/a-crash-course-in-assembly/)
- [Crash Course in Jit Compilers](https://hacks.mozilla.org/2017/02/a-crash-course-in-just-in-time-jit-compilers/)
- [Build A WebAssembly Language: Lexing](https://www.courier.com/blog/build-a-webassembly-language-lexing/)
- [Java + Wasm](https://youtu.be/MFruf7aqcbE)
