# CutieDeng — Low-Level Systems, Compilers & Language-Level Virtualization

I am a systems and compiler engineer building toward a **general-purpose language-level virtual machine** that refuses the usual compromises: **browser-grade execution of arbitrary code with strict host protection, universal programmability, and peak native performance**—with the broader goal of bringing peak computing performance to everyday households and developers alike.

Most of my work lives right where languages, compilers, memory managers, cryptography, and raw machine instructions collide—using aggressive, AI-assisted ("vibe-coded") prototyping to test radical architectures fast, while keeping correctness locked down by static layer checks, differential test suites, and multi-round adversarial review.

My core work centers on two repositories: [`CutieDeng/racket`](https://github.com/CutieDeng/racket.git) and [`CutieDeng/eoc-practice`](https://github.com/CutieDeng/eoc-practice).

## What I Build

- **Language-level virtualization**: Deterministic per-task memory accounting, region-based GC boundaries, and pausable resource limits inside a shared runtime.
- **Instruction-stream toolchains & binary inspection**: Forward assembly pipelines with graph-coloring regalloc and customizable scheduling, paired with XED-driven x86-64 disassembly for inspecting emitted machine code and binaries.
- **Compiler parity & IR engineering**: Multi-target compiler pipelines and differential optimization alignment against production GCC (`12.5` / `15.2`).
- **Crypto, transport & dual-backend runtimes**: Pure-Racket TLS concurrency, optional C TLS 1.3 / QUIC, cryptographic kernels, PRNG streams, and C/Scheme runtime hardening across macOS arm64, Linux x86-64/aarch64, and 32-bit i386.
- **HotSpot JVM & data-structure layout engineering**: Rewriting core Java collections inside HotSpot (`Object` layout, GC folding across 6 collectors, C2 escape-analysis local forms, and bulk-copy intrinsics) plus bytecode-level Servlet filter-chain fusion.

## Core Repositories

### 1. [`CutieDeng/racket`](https://github.com/CutieDeng/racket.git) — Language-Level Virtualization & Runtime Fork

Active fork of upstream Racket `v9.3` (integration branch `v9.3-dev`), extending the runtime across memory management, code generation, isolation boundaries, crypto/transport, and dual-backend tooling.

#### Memory Management & Boot-Image Virtualization
- **Model B memory regions (`feat/region-gc`)**: Replaces reachability-only custodian accounting with tree-structured **segment-ownership regions** (`region-gc.architecture.md`). Usage reads are `O(1)` (segment count × segment size) and limits trigger deterministically on segment allocation.
  - *Anti-escape transfer rule*: During major GC, ordinary objects referenced only by other regions transfer oldest-first, while **region 0 (host) never claims sandboxed data**—so untrusted code can't hide allocations on host objects to escape its limit.
  - *Parameterized minor-style collection*: Collects generation 0 plus the target region subtree's old segments using per-region remembered sets built on Chez's card-marking write barrier (`gc-011r` / `gc-ocdr`). Measured on Linux x86-64 (`2 GB` host, `64 MB` region): **~9.4 ms** pause vs. **~670–703 ms** full major GC.
  - *Cross-platform reach*: Validated on macOS arm64, Linux x86-64, Linux aarch64, and 32-bit i386 (fixing continuation-splitting remembered-set and parked-cursor bugs uncovered on 32-bit builds). Also tracks `phantom-bytes` and reclaims closed custodian regions.
- **Boot-image & `vfasl` loading**: Memory-mapped boot files, AArch64 position-independent literal pools & deduplicated GOT vspace (`adrp;ldr`), single-copy code space on Apple Silicon, opt-in Linux zero-copy pages (`PLT_VFASL_CODE_ZC`), startup GC window, and old-gen birth for FASL outputs.

#### Compilation, Instruction Streams & Binary Disassembly
- **`rktasm` (`racket/src/rktasm`) — forward compiler + reverse disassembler**:
  - *Forward pipeline*: Parses S-expression or GNU assembly → validates operands & ABIs (`aapcs64`, `leaf`, `naked`, ARM MRS-driven encodings & named system registers) → builds CFG & use-def → runs graph-coloring register allocation with spill handling, lightweight customizable instruction scheduling (`pipeline/sched-model.rkt`, `schedule.rkt`), callee-save/restore verification, and dual GNU/Apple syntax emission (plus DWARF/CFI metadata, x86-64 ABI modeling, and `.inline` aligned to `.call` semantics).
  - *Reverse disassembly*: Intel XED-driven x86-64 instruction decoder and LLVM-style disassembler (`feat/rktasm-x86-decode`; `1,742,788` instructions compared against LLVM with 100% length match) plus closed x86 operand grammars for auditing generated machine code and binaries.
- **Local `set!` elimination (`feat/local-set-elim`)**: Opt-in (`PLT_LINKLET_LOCAL_SET`) `schemify` pass turning local `set!` into rebinding with cross-definition `capture-free` analysis and continuation-capture soundness checks; unique linklet local naming.
- **JIT status**: *No custom JIT.* BC JIT remains unchanged from upstream `v9.3` (aside from intmap property visibility), and CS delegates machine-code generation to Chez Scheme.

#### Virtualization & Isolation Boundaries
- **Namespace & Places**: Builds on Racket's native module/namespace/inspector isolation and share-nothing `place` runtimes while hardening cross-place boundaries—fixing BC `place.c` `strip_chaperones` cycles, `SCHEME_BOXP`, `equal-always` hash preservation, and direct `pvector` transfer rules.
- **Sandbox & runtime limits (`feat/mem-pause`, `cve.md`)**: Adds pausable memory limits and treats non-local continuations (`call/cc` / composable continuations vs. `dynamic-wind`), place-local vs. shared globals, FFI GC-movability, async `break` shielding during teardown, and limit-triggered aborts as first-class runtime safety boundaries.

#### DSL, Startup & Persistent Data Structures
- **`tstring` template DSL** (`pkgs/tstring`, `pkgs/racket-tstring`): Reads interactions through a streaming **rewriting input port**, keeping datum boundaries, blocking, and source locations owned by the stock reader.
- **Expander & startup pack**: Relocatable `share/startup.pack` (v5, relative roots; **~14 ms** faster startup, 15/15 A/B runs) and opt-in `.zo` vfasl images (`PLT_LINKLET_VFASL`).
- **Data structures**: Native `pvector` (first-class syntax, FASL encoding, `pvector-apply` / `pvector-lambda`, packed measure/level words), CS/BC `#intmap`, `sek` transient builders with re-entry guards, `swisstable`, and `intset`/`ipmap`/`graph`/`omap`/`intbits`.

#### Crypto, Transport & Dual-Backend Hardening
- **TLS & concurrency**: Hardened the pure-Racket TLS driver under parallel thread pools and async breaks (`106` `--drdr` assertions), fixing re-entrant double-encryption, EOF/handshake deadlocks, and weak-memory-order races with atomic `box-cas!` snapshots. Also ships optional C TLS 1.3 (`rkttls`) and QUIC (`net/quic`).
- **Crypto & PRNG**: Fixed x86-64 P-256 squaring carry loss in `rktcrypto` (`4,189,948` structured + random cases, 0 mismatches) and hardened `rktrandom` (`14,661` CS/BC byte-identical assertions).
- **BC runtime parity**: Fixed `print.c` cycle and key-drift `chaperone-hash` null-dereference crashes on BC `racket3m`.

#### Experimental Vibe Coding, Kept Honest
Aggressive AI-assisted iteration in a C/Scheme/assembly runtime collapses fast if you just patch edge cases forever. Three rules keep this fork solid:

1. **Machine-checked layering**: `region-structure-check.rkt` enforces pure calculation vs. stateful component vs. driver boundaries (**0 violations** after refactor vs. **262** before).
2. **Targeted multi-suite gate (`gate/gate.rkt`)**: Covers `clib`, `crypto`, `rktasm`, `core-cs`, `core-bc`, `rt`, and `kernels-x86`, with **36 standalone regression tests** routed directly from changed source paths.
3. **Invariant rewrites over patch loops**: When review ledgers (`reviews/*.md`) flag non-converging patch chains (`alpha-m-replan-2026-12-07.md`), the design gets rewritten around a tighter invariant:
   - Lock-based O(n) table compaction → **incremental atomic rehashing** (fixed `k` buckets per call).
   - Duplicate hand-written boundary scanner (`tstring`) → **streaming transform port** over the stock reader.
   - Ad-hoc `.inline` rename exception lists (`rktasm`) → **copy-by-default into fresh virtual registers** with coalescing proven by the interference graph.

### 2. [`CutieDeng/eoc-practice`](https://github.com/CutieDeng/eoc-practice) — Compiler & GCC Parity Workbench

Zero-dependency Racket compiler lab (`beta` branch) structured as `kernel` / `driver` / `component` / `pipeline` / `frontend`:

- **Multi-target IR pipelines**: Java bytecode (`JVM IR → CFG → SSA → RVSDG`), AArch64 (IR, interpreter, register allocation), and an x86 teaching pipeline on immutable, serializable `#:prefab` IR structs (`racket/pvector`, `racket/intmap`, `racket/intbits`, `racket/graph`).
- **Differential GCC parity**: Ports and validates GIMPLE/IPA passes (VN, DOM threading, `modref`, `phiopt`, `ivopts`, early SRA, DSE byte tracking, `objsz`, `waccess`, `ifcombine`, `cselim`, `reassoc`) against **GCC 12.5** and **GCC 15.2** on real-world C files (`progress.md`: **34,927 passing suite checks**).
- **Executable `match.pd` engine (`gcc-match/`)**: Reader, lowered decision-tree generator, and runtime interpreter (`353/680` patterns for GCC 12.5, `477/934` for GCC 15.2).

### 3. OpenJDK 21 / HotSpot Runtime Extensions *(local research branches)*

#### `java.util.FastArrayList` (`-XX:+UseFastArrayList`, branch `feat/flat-arraylist-local`)
An experimental HotSpot rewrite that fuses `ArrayList` and its backing `Object[]` into a single self-buffered object—eliminating a pointer dereference, an allocation, and an object header:

- **Single-object layout & identity-preserving forwarding**: Uses an independent VM-managed layout (`InstanceKlass::has_independent_layout`: `size@12`, packed `capAndForward@16`, inline element slots from `@24`). On growth, elements move to a larger `FastArrayList` and the old object forwards via the high-32-bit pointer while preserving identity (`==`, `identityHashCode`, locks).
- **GC forwarding-fold across 6 collectors (`FastListFolding`)**: Serial, Parallel, G1 (young/mixed/full), ZGC (generational & non-generational), and Shenandoah fold forwarded lists during relocation/evacuation, restoring single-hop access. Enforces a capacity-aware safety invariant (`trimToSize` memory-safety fix).
- **C2 local form & bulk-copy intrinsics (`FastListLocalForm`)**: Splits C2-compiled `new ArrayList()` into a fixed header (`FastArrayList$Local`) + non-forwarding buffer so existing escape analysis / scalar replacement eliminates the header (recompiling without it if EA fails). Adds `copyOut0`/`copyIn0`/`copyOutChecked0` and coupled alloc+copy for `toArray()` / copy-constructors (`toArray` 10k: `18.3/6.9 → 1.79/1.31`; copy-ctor 10k: `36.9/11.3 → 1.62/1.43`; `addAll` 100–10k: `0.48–0.60`).
- **Verified gains & honest status**: Across **190 JMH microbenchmarks × 2 collectors** (3-round median), geometric-mean on/off ratio is **Parallel `0.8431` / G1 `0.8454`** (~**16% faster overall**; `Ctor` `0.750 / 0.756`, `Short` `0.820 / 0.775`, `Bulk` `0.869 / 0.886`). Custom correctness suites pass across 6 collectors × interp/C1/C2/`-Xcomp` alongside in-tree jtreg tests. Documented as an experimental prototype—noting `Nested.sizes` grown-state indirection (`2.17 / 1.69`), rejected experiments (`FastListCondCardMark` net regression, deprecated `slot[0]` forwarding race, allocation prefetch), and API/JEP gaps.

#### Servlet `Filter.doFilter` Chain Fusion (`filter-fusion`)
- Reads filter bytecode via ASM → builds a custom SSA IR & operator graph → folds/inlines downstream calls → emits a guarded fused class eliminating megamorphic `doFilter` dispatch and per-layer stack frames (with an experimental, default-off HotSpot `is_fusion_trusted` private-access gate modeled on `ACCESS_VM_ANNOTATIONS`), showing measurable gains on Arm-architecture chip platforms (`LightChainBench`: `3.6×` at `N=3`, `3.1×` at `N=8`, `5.4×` at `N=16`; `35/35` tests passing).

## 中文简介

系统与编译器工程师，长期目标是打造面向一切通用目的的**语言级虚拟机**：像浏览器一样安全地执行任意代码并严格保护宿主机，同时追求极致性能上限，在安全性、通用性与性能三者之间做到不妥协，**将极致计算性能赋能千家万户**。

核心工作集中在 [`CutieDeng/racket`](https://github.com/CutieDeng/racket.git) 与 [`CutieDeng/eoc-practice`](https://github.com/CutieDeng/eoc-practice)：

- **`CutieDeng/racket`（`v9.3-dev`）**：在语言运行时底层激进开展实验性 AI 辅助（vibe coding）重构——涵盖**内存与启动虚拟化**（Model B 树形分区 GC，`O(1)` 计费、分区 0 不认领防逃逸、`2 GB` 宿主下 `64 MB` 分区停顿约 `9.4 ms` vs 全局 major `670–703 ms`；`vfasl`/PIC/GOT 与零拷贝实验）、**指令流工具链与逆向反汇编**（`rktasm` 正向图着色与可配置轻量调度 + Intel XED 驱动 x86-64 解码器，1,742,788 条指令长度 100% 对齐 LLVM）、**隔离边界与密码学/传输**（`feat/mem-pause`、BC `place.c`/`print.c` 加固、TLS 并发修复、`rkttls`、`net/quic`、`rktcrypto`、`rktrandom`）、**DSL 与数据结构**（`tstring` 转换端口、`startup.pack` v5、`pvector`/`#intmap`/`sek`/`swisstable`），并由 `region-structure-check.rkt`（262 → 0）、`gate/gate.rkt` 门禁及不变式重写保障工程收敛。未自研 JIT，沿用上游 namespace/place 模型。
- **`CutieDeng/eoc-practice`**：零第三方依赖的 Racket 编译器实验平台，覆盖 JVM IR/RVSDG、AArch64 后端，并与 **GCC 12.5 / 15.2** 逐阶段差分对齐（含 `match.pd` 解释器）。
- **OpenJDK 21 / HotSpot 扩展（本地实验分支）**：重写 `java.util.FastArrayList`，把 `ArrayList` 与 `Object[]` 合并为单对象内联布局（`size@12`、`capAndForward@16`、槽位 `@24` 起），支持 6 种 GC（Serial/Parallel/G1/ZGC 分代与非分代/Shenandoah）折叠转发、C2 本地形式标量替换（`FastListLocalForm`）及批量拷贝 intrinsic；190 格 JMH 几何平均 **Parallel `0.8431` / G1 `0.8454`**（整体快约 **16%**）。另有 Servlet `Filter` 责任链 SSA 字节码融合，在 Arm 架构芯片平台上有一定收益（`LightChainBench` `N=3/8/16` 加速 **3.1×–5.4×**）。

## Contact & Mirrors

- Email: `computodeo@gmail.com`
- GitHub: `CutieDeng` ([`CutieDeng/racket`](https://github.com/CutieDeng/racket.git), [`CutieDeng/eoc-practice`](https://github.com/CutieDeng/eoc-practice))
