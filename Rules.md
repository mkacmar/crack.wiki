<h2 id="arm-branch-protection">ARM Branch Protection (<code>arm-branch-protection</code>)</h2>

Checks for ARM branch protection (BTI + PAC combined). This enables both Branch Target Identification to validate indirect branch targets and Pointer Authentication to sign return addresses.

### Platform

ARM64 (requires ISA v8.5+)

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 12.0 | - | `-mbranch-protection=standard` |
| gcc | 10.1 | - | `-mbranch-protection=standard` |

---

<h2 id="arm-bti">ARM Branch Target Identification (<code>arm-bti</code>)</h2>

Checks for ARM Branch Target Identification (BTI). BTI marks valid indirect branch targets with landing pad instructions, causing the CPU to fault if an indirect branch lands elsewhere. This prevents attackers from redirecting indirect calls and jumps to arbitrary code.

### Platform

ARM64 (requires ISA v8.5+)

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 12.0 | - | `-mbranch-protection=bti` |
| gcc | 10.1 | - | `-mbranch-protection=bti` |

---

<h2 id="arm-mte">ARM Memory Tagging Extension (<code>arm-mte</code>)</h2>

Checks for ARM Memory Tagging Extension (MTE). MTE assigns 4-bit tags to memory regions and pointers, detecting use-after-free and buffer overflows when tags mismatch during memory access.

### Platform

ARM64 (requires ISA v8.5+)

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 12.0 | - | `-march=armv8.5-a+memtag -fsanitize=memtag` |

---

<h2 id="arm-pac">ARM Pointer Authentication (<code>arm-pac</code>)</h2>

Checks for ARM Pointer Authentication Code (PAC). PAC signs return addresses with a cryptographic key, detecting tampering when the signature is verified on function return. This prevents attackers from overwriting return addresses to hijack control flow.

### Platform

ARM64 (requires ISA v8.3+)

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 12.0 | - | `-mbranch-protection=pac-ret` |
| gcc | 10.1 | - | `-mbranch-protection=pac-ret` |

---

<h2 id="asan">Address Sanitizer (<code>asan</code>)</h2>

Checks for AddressSanitizer (ASan) instrumentation. ASan detects memory errors including buffer overflows, use-after-free, and memory leaks at runtime.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | - | `-fsanitize=address` |
| gcc | 5.1 | - | `-fsanitize=address` |

---

<h2 id="aslr">ASLR Compatibility (<code>aslr</code>)</h2>

Checks if the binary is compatible with Address Space Layout Randomization (ASLR). ASLR randomizes memory addresses at runtime, making it difficult for attackers to predict the location of code and data. This checks binary compatibility only, not system ASLR settings.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | 4.0 | `-fPIE -pie -z noexecstack` |
| gcc | 4.1 | 6.1 | `-fPIE -pie -z noexecstack` |

---

<h2 id="cfi">Control Flow Integrity (<code>cfi</code>)</h2>

Checks for Clang Control Flow Integrity (CFI) instrumentation. CFI validates that indirect calls and jumps target expected locations, preventing attackers from hijacking control flow through corrupted function pointers or vtables.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 6.0 | - | `-fsanitize=cfi -flto -fvisibility=hidden` |

---

<h2 id="fortify-source">FORTIFY_SOURCE (<code>fortify-source</code>)</h2>

Checks for FORTIFY_SOURCE buffer overflow protection. This glibc feature replaces unsafe C library functions (strcpy, memcpy, sprintf, etc.) with bounds-checked variants at compile time.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 12.0 | - | `-D_FORTIFY_SOURCE=3 -O1` |
| gcc | 12.1 | - | `-D_FORTIFY_SOURCE=3 -O1` |

---

<h2 id="full-relro">Full RELRO (<code>full-relro</code>)</h2>

Checks for full RELRO (Relocation Read-Only) protection. Full RELRO makes the Global Offset Table (GOT) read-only after initialization, preventing GOT overwrite attacks that redirect function calls to malicious code.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | 4.0 | `-Wl,-z,relro,-z,now` |
| gcc | 4.1 | 6.1 | `-Wl,-z,relro,-z,now` |

---

<h2 id="no-dlopen">Disallow dlopen (<code>no-dlopen</code>)</h2>

Checks if the shared library disallows being loaded via dlopen(). This prevents attackers from injecting the library into arbitrary processes.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | - | `-Wl,-z,nodlopen` |
| gcc | 4.1 | - | `-Wl,-z,nodlopen` |

---

<h2 id="no-dump">Core Dump Protection (<code>no-dump</code>)</h2>

Checks if the binary is excluded from core dumps. Disabling core dumps prevents sensitive data like cryptographic keys and passwords from being written to disk during crashes.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | - | `-Wl,-z,nodump` |
| gcc | 4.1 | - | `-Wl,-z,nodump` |

---

<h2 id="no-insecure-rpath">Secure RPATH (<code>no-insecure-rpath</code>)</h2>

Checks for insecure RPATH values that could enable library injection. RPATH takes precedence over system library paths, so relative paths or world-writable directories allow attackers to hijack library loading.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | - | `-Wl,-rpath,/absolute/path` |
| gcc | 4.1 | - | `-Wl,-rpath,/absolute/path` |

---

<h2 id="no-insecure-runpath">Secure RUNPATH (<code>no-insecure-runpath</code>)</h2>

Checks for insecure RUNPATH values that could enable library injection. Relative paths, empty components, or world-writable directories in RUNPATH allow attackers to place malicious libraries that get loaded instead of legitimate ones.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | 4.0 | `-Wl,--enable-new-dtags -Wl,-rpath,/absolute/path` |
| gcc | 4.1 | 6.1 | `-Wl,--enable-new-dtags -Wl,-rpath,/absolute/path` |

---

<h2 id="nx-bit">Non-Executable Stack (<code>nx-bit</code>)</h2>

Checks if the stack is marked non-executable (NX bit). This prevents stack-based buffer overflow exploits from executing shellcode placed on the stack.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 1.0 | 1.0 | `-z noexecstack` |
| gcc | 3.4 | 3.4 | `-z noexecstack` |

---

<h2 id="pie">Position Independent Executable (<code>pie</code>)</h2>

Checks if the binary is compiled as a Position Independent Executable (PIE). PIE enables full ASLR by allowing the executable to be loaded at a random base address, making return-oriented programming (ROP) attacks significantly harder.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | 4.0 | `-fPIE -pie` |
| gcc | 4.1 | 6.1 | `-fPIE -pie` |

---

<h2 id="relro">Partial RELRO (<code>relro</code>)</h2>

Checks for partial RELRO (Relocation Read-Only) protection. Partial RELRO reorders ELF sections to protect internal data structures and makes some segments read-only, but leaves the GOT writable for lazy binding.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | 3.9 | `-Wl,-z,relro` |
| gcc | 4.1 | 6.1 | `-Wl,-z,relro` |

---

<h2 id="safe-stack">SafeStack (<code>safe-stack</code>)</h2>

Checks for Clang SafeStack instrumentation. SafeStack separates the stack into a safe stack for return addresses and an unsafe stack for buffers, protecting control flow from stack buffer overflows.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.7 | - | `-fsanitize=safe-stack` |

---

<h2 id="separate-code">Separate Code Segments (<code>separate-code</code>)</h2>

Checks if code and data are in separate memory pages. This prevents code pages from being writable and data pages from being executable, reducing the attack surface for memory corruption exploits.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 6.0 | 6.0 | `-Wl,-z,separate-code` |
| gcc | 8.1 | 8.1 | `-Wl,-z,separate-code` |

---

<h2 id="stack-canary">Stack Canary Protection (<code>stack-canary</code>)</h2>

Checks for stack canary (stack protector) instrumentation. Stack canaries detect buffer overflows by placing a guard value before the return address. If the canary is corrupted, the program terminates before exploitation can occur.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.5 | 3.5 | `-fstack-protector-strong` |
| gcc | 4.9 | 4.9 | `-fstack-protector-strong` |

---

<h2 id="stack-limit">Explicit Stack Size Limit (<code>stack-limit</code>)</h2>

Checks if an explicit stack size limit is set. Defining a maximum stack size helps prevent stack exhaustion attacks.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | - | `-Wl,-z,stack-size=<bytes>` |
| gcc | 4.1 | - | `-Wl,-z,stack-size=<bytes>` |

---

<h2 id="stripped">Stripped Binary (<code>stripped</code>)</h2>

Checks if the binary has been stripped of symbol tables and debug information. Stripping removes metadata that could help attackers understand the binary's structure and identify vulnerabilities.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 1.0 | - | `-s` |
| gcc | 3.0 | - | `-s` |

---

<h2 id="ubsan">Undefined Behavior Sanitizer (<code>ubsan</code>)</h2>

Checks for Undefined Behavior Sanitizer (UBSan) instrumentation. UBSan detects undefined behavior such as integer overflows, null pointer dereferences, and misaligned accesses at runtime.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 3.4 | - | `-fsanitize=undefined` |
| gcc | 5.1 | - | `-fsanitize=undefined` |

---

<h2 id="wxorx">W^X (Write XOR Execute) (<code>wxorx</code>)</h2>

Checks that no memory region is both writable and executable. The W^X policy ensures code cannot be modified at runtime and data cannot be executed, preventing most code injection attacks.

### Platform

All architectures

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 1.0 | 1.0 | `-z noexecstack` |
| gcc | 3.4 | 3.4 | `-z noexecstack` |

---

<h2 id="x86-cet-ibt">x86 CET - Indirect Branch Tracking (<code>x86-cet-ibt</code>)</h2>

Checks for Intel Control-flow Enforcement Technology Indirect Branch Tracking (CET-IBT). IBT requires indirect branches to land on ENDBR instructions, preventing attackers from redirecting indirect calls and jumps to arbitrary code. Invalid branch targets trigger a control protection exception.

### Platform

x86, x86_64

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 10.0 | - | `-fcf-protection=full` |
| gcc | 8.1 | - | `-fcf-protection=full` |

---

<h2 id="x86-cet-shstk">x86 CET - Shadow Stack (<code>x86-cet-shstk</code>)</h2>

Checks for Intel Control-flow Enforcement Technology Shadow Stack (CET-SS). Shadow Stack maintains a hardware-protected copy of return addresses, detecting ROP attacks when the shadow and regular stacks diverge on function return.

### Platform

x86, x86_64

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 10.0 | - | `-fcf-protection=full` |
| gcc | 8.1 | - | `-fcf-protection=full` |

---

<h2 id="x86-retpoline">x86 Retpoline (<code>x86-retpoline</code>)</h2>

Checks for retpoline mitigation against Spectre v2 attacks. Retpoline replaces indirect branches with a return-based sequence that prevents speculative execution through the branch target buffer.

### Platform

x86, x86_64

### Toolchain

| Compiler | Minimal Version | Default Version | Flag |
|:---------|:----------------|:----------------|:-----|
| clang | 6.0 | - | `-mretpoline` |
| gcc | 7.3 | - | `-mindirect-branch=thunk -mfunction-return=thunk` |