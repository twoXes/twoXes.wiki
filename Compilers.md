> The end of Dennard scaling and Moore's Law and the deceleration of performance gains for standard microprocessors are not problems that must be solved but facts that, recognized, offer breathtaking opportunities. High-level, domain-specific languages and architectures, freeing architects from the chains of proprietary instruction sets, along with demand from the public for improved security, will usher in a new golden age for computer architects. Aided by open source ecosystems, agilely developed chips will convincingly demonstrate advances and thereby accelerate commercial adoption. The ISA philosophy of the general-purpose processors in these chips will likely be RISC, which has stood the test of time. Expect the same rapid improvement as in the last golden age, but this time in terms of cost, energy, and security, as well as in performance.

> The next decade will see a Cambrian explosion of novel computer architectures, meaning exciting times for computer architects in academia and in industry. [a new golden age for computer science](https://cacm.acm.org/magazines/2019/2/234352-a-new-golden-age-for-computer-architecture/abstract)

Tensor Compilers 
---

- [TVM: An End to End Machine Learning Compiler Framework](https://tvm.apache.org/)
- [MLIR: Multi-Level Intermediate Representation](https://mlir.llvm.org/)
- [XLA: Optimizing Compiler for Machine Learning](https://www.tensorflow.org/xla)
- [Halide: A Language for Fast, Portable Computation on Images and Tensors](https://halide-lang.org/)
- [Glow: Compiler for Neural Network Hardware Accelerators](https://github.com/pytorch/glow)
- [nnfusion: A Flexible and Efficient Deep Neural Network Compiler](https://github.com/microsoft/nnfusion)
- [Hummingbird: Compiling Trained ML Models into Tensor Computation](https://github.com/microsoft/hummingbird)
- [Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations](https://github.com/openai/triton)
- [AITemplate: A Python framework which renders neural network into high performance CUDA/HIP C++ code](https://github.com/facebookincubator/AITemplate)
- [Tiramisu: A Polyhedral Compiler for Expressing Fast and Portable Code](http://tiramisu-compiler.org/)
- [TensorComprehensions: Framework-Agnostic High-Performance Machine Learning Abstractions](https://facebookresearch.github.io/TensorComprehensions/)
- [PlaidML: A Platform for Making Deep Learning Work Everywhere](https://github.com/plaidml/plaidml)
- [BladeDISC: An End-to-End DynamIc Shape Compiler for Machine Learning Workloads](https://github.com/alibaba/BladeDISC)
- [TACO: The Tensor Algebra Compiler](http://tensor-compiler.org/)
- [Nebulgym: Easy-to-use Library to Accelerate AI Training](https://github.com/nebuly-ai/nebulgym)
- [Nebullvm: Easy-to-use Library to Boost AI Inference](https://github.com/nebuly-ai/nebullvm)
- [NN-512: A Compiler That Generates C99 Code for Neural Net Inference](https://nn-512.com/)
- [DaCeML: A Data-Centric Compiler for Machine Learning](https://github.com/spcl/daceml)

## MLIR 

[MLIR](https://mlir.llvm.org/) is a [compiler infrastructure](https://arxiv.org/pdf/2002.11054.pdf). It intends to enable compiler design as "a"set of modular libraries that can be combined in new ways" based on a set of principles: 

-  A handful of abstractions—types, operations and attributes, which are the most common in IRs—should be used to express everything else, allowing fewer and more consistent abstractions that are easy to comprehend, extend and adopt.
- The system should support **progressive lowering**, i.e. from the higher-level representation down to the lowest-level, with the lowering being performed in small steps along multiple abstraction levels. Compiler passes can be roughly categorized into four roles. The system should allow for mixing and matching these roles at the granularity of a single operation rather than sequencing passes on the full compilation unit.
* optimizing transformations,
* enabling transformations
* lowering 
* cleanup.

The goal is to make it very cheap to define and introduce new abstraction levels, and provide “in the box” infrastructure to solve common compiler engineering problems by: 

- standardizing the Static Single Assignment (SSA)-based IR data structures
- providing a declarative system for defining IR dialects
-  providing a wide range of common infrastructure

To understand MLIR code, you must be familiar with the [LLVM language reference](https://llvm.org/docs/LangRef.html) it is based upon.  

- Global identifiers (functions, global variables) begin with the '@'
- Local identifiers (register names, types) begin with the '%'
- Unnamed values are represented as unsigned numeric value with their prefix. ( %12, @2, %44)

```llvm
 %result = mul i32 %X, 8 ; multiply local variable X by 8 (5x8=40) 
```

```llvm
%0 = add i32 %X, %X           ; yields i32:%0 (5+5=10)
%1 = add i32 %0, %0           ; yields i32:%1 (10+10=20)
%result = add i32 %1, %1      ; (20+20=40)
```

- [LinAlg Dialect](https://mlir.llvm.org/docs/Dialects/Linalg/)
- [Affine Dialect](https://mlir.llvm.org/docs/Dialects/Affine/)
- [Tensor Dialect](https://mlir.llvm.org/docs/Dialects/TensorOps/)
- [EnzymeAD](https://github.com/EnzymeAD/Enzyme) - Auto Differentiation via MLIR
- [PlaidMl](https://www.intel.com/content/www/us/en/artificial-intelligence/plaidml.html) | :keyboard: [code](https://github.com/plaidml/plaidml)

# Assembly

### NES 6502 Memory Mapping 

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

#### NES BoilerPlate for each cartridge 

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
## x86

## Why OxAA55?

> "The 0xAA55 signature is the last two bytes of the first sector of your bootdisk (bootsector/Master Boot Record/MBR). If it is 0xAA55, then the BIOS will try booting the system. If it's not found (it garbled or 0x0000), you'll get an error message from your BIOS that it didn't find a bootable disk (or the system tries booting the next disk).

> This signature is represented (in binary) as 0b1010101001010101. The alternating bit pattern was thought to be a protection against certain failures (drive or controller). Of course, this is an i386ism (also present on amd64 I believe). Lots of other architectures may take different approaches." [link](https://stackoverflow.com/questions/1125025/what-is-the-role-of-magic-number-in-boot-loading-in-linux)


AA55 is a signature because  in decimal it is an alternating bit pattern:

```
1010101001010101

```

Also potentially identifies if system is little-or big endian because it will
read either as AA55 or 55AA

x86 example(little-endian)

```
 e9 fd ff 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 aa
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa
```

## RISCV

Most RiscV boards start at 0x8000_0000

RiscV calls CPU cores HARTS(harware threads)


## Papers

(2023) [TensorIR: An Abstraction for Automatic Tensorized Program Optimization](https://arxiv.org/abs/2207.04296) - a compiler abstraction for optimizing programs with tensor computation primitives. Generalizes loop nest representation to automatically optimize deep learning models for given tensor computation primitives delivering experimental performance that is competitive to state-of-art hand-optimized systems.

(2022) [Composable and Modular Code Generation in MLIR: A Structured and Retargetable Approach to Tensor Compiler Construction](https://arxiv.org/abs/2202.03293)

(2022) [One-shot tuner for deep learning compilers](https://dl.acm.org/doi/abs/10.1145/3497776.3517774)

(2022) [Autoscheduling for sparse tensor algebra with an asymptotic cost model](https://dl.acm.org/doi/abs/10.1145/3519939.3523442) 

(2022) [Bolt: Bridging the Gap between Auto-tuners and Hardware-native Performance](https://proceedings.mlsys.org/paper/2022/hash/38b3eff8baf56627478ec76a704e9b52-Abstract.html) 

(2022) [A Full-Stack Search Technique for Domain Optimized Deep Learning Accelerators](https://dl.acm.org/doi/10.1145/3503222.3507767)

(2022) [Exocompilation for Productive Programming of Hardware Accelerators](https://dl.acm.org/doi/pdf/10.1145/3519939.3523446)

(2022) [DaCeML: A Data-Centric Compiler for Machine Learning](https://arxiv.org/abs/2110.10802)

(2022) [FreeTensor: A Free-Form DSL with Holistic Optimizations for Irregular Tensor Programs](https://dl.acm.org/doi/10.1145/3519939.3523448)

(2022) [Roller: Fast and Efficient Tensor Compilation for Deep Learning](https://www.usenix.org/conference/osdi22/presentation/zhu)

(2022) [AStitch: Enabling a New Multi-dimensional Optimization Space for Memory-Intensive ML Training and Inference on Modern SIMT Architectures](https://dl.acm.org/doi/10.1145/3503222.3507723)

(2022) [SparseTIR: Composable Abstractions for Sparse Compilation in Deep Learning](https://arxiv.org/abs/2207.04606)

(2022) [SparseLNR: Accelerating Sparse Tensor Computations Using Loop Nest Restructuring](https://dl.acm.org/doi/pdf/10.1145/3524059.3532386)

(2022) [SparTA: Deep-Learning Model Sparsity via Tensor-with-Sparsity-Attribute](https://www.usenix.org/conference/osdi22/presentation/zheng-ningxin)

(2022) [Compiler Support for Sparse Tensor Computations in MLIR](https://arxiv.org/abs/2202.04305) 

(2022) [Composable and Modular Code Generation in MLIR: A Structured and Retargetable Approach to Tensor Compiler Construction](https://arxiv.org/pdf/2202.03293.pdf)

(2022) [Verified tensor-program optimization via high-level scheduling rewrites](https://dl.acm.org/doi/10.1145/3498717) 

(2022) [DietCode: Automatic Optimization for Dynamic Tensor Programs](https://proceedings.mlsys.org/paper/2022/hash/fa7cdfad1a5aaf8370ebeda47a1ff1c3-Abstract.html) 

(2022) [The CoRa Tensor Compiler: Compilation for Ragged Tensors with Minimal Padding](https://arxiv.org/abs/2110.10221) 

(2022) [SpDISTAL: Compiling Distributed Sparse Tensor Computations](https://arxiv.org/abs/2207.13901) 

(2022) [Alpa: Automating Inter- and Intra-Operator Parallelism for Distributed Deep Learning](https://arxiv.org/abs/2201.12023) 

(2022) [Unity: Accelerating DNN Training Through Joint Optimization of Algebraic Transformations and Parallelization](https://www.usenix.org/conference/osdi22/presentation/unger) 

(2022) [Synthesizing Optimal Parallelism Placement and Reduction Strategies on Hierarchical Systems for Deep Learning](https://arxiv.org/abs/2110.10548) 

(2022) [DISTAL: The Distributed Tensor Algebra Compiler](https://arxiv.org/abs/2203.08069)

(2022) [Breaking the Computation and Communication Abstraction Barrier in Distributed Machine Learning Workloads](https://arxiv.org/abs/2105.05720) 

(2021) [GSPMD: General and Scalable Parallelization for ML Computation Graphs](https://arxiv.org/abs/2105.04663) 

(2021) [OneFlow: Redesign the Distributed Deep Learning Framework from Scratch](https://arxiv.org/abs/2110.15032)

(2021) [Nimble: Efficiently Compiling Dynamic Neural Networks for Model Inference](https://arxiv.org/abs/2006.03031) 

(2021) [DISC: A Dynamic Shape Compiler for Machine Learning Workloads](https://arxiv.org/abs/2103.05288) 

(2021) [Cortex: A Compiler for Recursive Deep Learning Models](https://arxiv.org/abs/2011.01383)

(2021) [Pure Tensor Program Rewriting via Access Patterns (Representation Pearl)](https://arxiv.org/abs/2105.09377)

(2021) [Equality Saturation for Tensor Graph Superoptimization](https://arxiv.org/abs/2101.01332)

(2021) [MLIR: Scaling Compiler Infrastructure for Domain Specific Computation](https://ieeexplore.ieee.org/document/9370308)

(2021) [PET: Optimizing Tensor Programs with Partially Equivalent Transformations and Automated Corrections](https://www.usenix.org/conference/osdi21/presentation/wang)

(2021) [A comprehensive study of deep learning compiler bugs](https://dl.acm.org/doi/abs/10.1145/3468264.3468591)

(2021) [Lorien: Efficient Deep Learning Workloads Delivery](https://dl.acm.org/doi/abs/10.1145/3472883.3486973)

(2021) [Value Learning for Throughput Optimization of Deep Neural Networks](https://proceedings.mlsys.org/paper/2021/hash/73278a4a86960eeb576a8fd4c9ec6997-Abstract.html) 

(2021) [TenSet: A Large-scale Program Performance Dataset for Learned Tensor Compilers](https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/a684eceee76fc522773286a895bc8436-Abstract-round1.html)

(2021) [A Flexible Approach to Autotuning Multi-Pass Machine Learning Compilers](https://mangpo.net/papers/xla-autotuning-pact2021.pdf) 

(2021) [DeepCuts: A deep learning optimization framework for versatile GPU workloads](https://pldi21.sigplan.org/details/pldi-2021-papers/13/DeepCuts-A-Deep-Learning-Optimization-Framework-for-Versatile-GPU-Workloads)

(2021) [Polygeist: Raising C to Polyhedral MLIR](https://papers.wsmoses.com/Polygeist_PACT.pdf) - a new compilation flow that connects the MLIR compilerinfrastructure to polyhedral optimization tools. Outperforms Polly. 

(2021) [Tensors: An abstraction for general data processing](http://www.vldb.org/pvldb/vol14/p1797-koutsoukos.pdf) - Explores Tensor Computation Runtimes (pytorch, Tensorflow, etc) support for non-ML data processing applications. Resulting machine code for use case often outperforms custom-built C++ and CUDA kernels.

(2020) [The Deep Learning Compiler: A Comprehensive Survey](https://arxiv.org/abs/2002.03794) - detailed analysis on the design of multi-level IRs and commonly adopted optimization techniques

(2020) [A Tensor Compiler for Unified Machine Learning Prediction Serving](https://www.usenix.org/conference/osdi20/presentation/nakandala)

(2020) [Ansor: Generating High-Performance Tensor Programs for Deep Learning](https://arxiv.org/abs/2006.06762) 

(2020) [Schedule Synthesis for Halide Pipelines on GPUs](https://dl.acm.org/doi/fullHtml/10.1145/3406117) 

(2020) [FlexTensor: An Automatic Schedule Exploration and Optimization Framework for Tensor Computation on Heterogeneous System](https://dl.acm.org/doi/abs/10.1145/3373376.3378508) 

(2020) [ProTuner: Tuning Programs with Monte Carlo Tree Search](https://arxiv.org/abs/2005.13685) 

(2020) [AdaTune: Adaptive tensor program compilation made efficient](https://www.microsoft.com/en-us/research/uploads/prod/2020/10/nips20adatune.pdf) 

(2020) [Optimizing the Memory Hierarchy by Compositing Automatic Transformations on Computations and Data](https://www.microarch.org/micro53/papers/738300a427.pdf) 

(2020) [Chameleon: Adaptive Code Optimization for Expedited Deep Neural Network Compilation](https://openreview.net/forum?id=rygG4AVFvH)

(2020) [A Sparse Iteration Space Transformation Framework for Sparse Tensor Algebra](http://tensor-compiler.org/senanayake-oopsla20-taco-scheduling.pdf) 

(2020) [Rammer: Enabling Holistic Deep Learning Compiler Optimizations with rTasks](https://www.usenix.org/conference/osdi20/presentation/ma)

(2020) [MLIR: A Compiler Infrastructure for the End of Moore’s Law](https://arxiv.org/pdf/2002.11054.pdf)

(2019) [An In-depth Comparison of Compilers for DeepNeural Networks on Hardware](https://ieeexplore.ieee.org/document/8782480)

(2019) [TASO: The Tensor Algebra SuperOptimizer for Deep Learning](https://dl.acm.org/doi/abs/10.1145/3341301.3359630)

(2019) [Stateful Dataflow Multigraphs: A Data-Centric Model for Performance Portability on Heterogeneous Architectures](https://arxiv.org/abs/1902.10345)

(2019) [Tiramisu: A polyhedral compiler for expressing fast and portable code](https://arxiv.org/abs/1804.10694)

(2019) [Triton: an intermediate language and compiler for tiled neural network computations](https://dl.acm.org/doi/abs/10.1145/3315508.3329973)

(2019) [Relay: A High-Level Compiler for Deep Learning](https://arxiv.org/abs/1904.08368)

(2019) [Learning to Optimize Halide with Tree Search and Random Programs](https://halide-lang.org/papers/autoscheduler2019.html) 

(2019) [Beyond Data and Model Parallelism for Deep Neural Networks](https://proceedings.mlsys.org/paper/2019/hash/c74d97b01eae257e44aa9d5bade97baf-Abstract.html)

(2018) [Learning to Optimize Tensor Programs](https://arxiv.org/abs/1805.08166) 

(2018) [TVM: An Automated End-to-End Optimizing Compiler for Deep Learning](https://www.usenix.org/conference/osdi18/presentation/chen)

(2018) [Tensor Comprehensions: Framework-Agnostic High-Performance Machine Learning Abstractions](https://arxiv.org/abs/1802.04730)

(2018) [Intel nGraph: An Intermediate Representation, Compiler, and Executor for Deep Learning](https://arxiv.org/abs/1801.08058)

(2018) [Glow: Graph Lowering Compiler Techniques for Neural Networks](https://arxiv.org/abs/1805.00907) 

(2018) [DLVM: A modern compiler infrastructure for deep learning systems](https://arxiv.org/abs/1711.03016) 

(2018) [Diesel: DSL for linear algebra and neural net computations on GPUs](https://dl.acm.org/doi/abs/10.1145/3211346.3211354)

(2017) [The Tensor Algebra Compiler](https://dl.acm.org/doi/abs/10.1145/3133901)

(2016) [Distributed Halide](https://dl.acm.org/doi/abs/10.1145/3016078.2851157)

(2013) [Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation in Image Processing Pipelines](https://dl.acm.org/doi/10.1145/2491956.2462176)

(2004)[Code Generation in the Polyhedral Model Is Easier Than You Think](https://hal.archives-ouvertes.fr/hal-00017260/document)

(1988) [Global value numbers and redundant computations](https://dl.acm.org/doi/10.1145/73560.73562) - The origins of [Single Static Assignment](https://en.wikipedia.org/wiki/Static_single-assignment_form)

- [CodeGen Dialiect Overview](https://discourse.llvm.org/t/codegen-dialect-overview/2723)
- [Compilers and IRs](https://www.lei.chat/posts/compilers-and-irs-llvm-ir-spirv-and-mlir/)