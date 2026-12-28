*by big and scary rara — dec 2026*

---

![Yozora's rat](posts/yozora-rat.jpg)

i brought yozora's rat to stellar like a proud parent showing off their new pet.

"look! hes house trained!"

stellar staff said they dont want him. ugh so unfriendly!

![Stellar modlog ban reason](posts/stellar-modlog.png)

i explained that i really liked yozora's rat and that they had to tolerate him. unfortunately, they weren't particularly interested in negotiating custody, and i was promptly banned from the shelter.

i requested visitation rights. **denied.**

i requested joint custody. **denied.**

i asked for supervised visits. **they terminated my parental rights.**

since they wouldn't let me see the rat, i decided to spend some quality time with the next best thing: `Arc.exe`.

Arc is the anticheat owned by [ploosh](https://ploosh.dev/), who also happens to be a co-owner of Stellar.

anyway, here's what i found inside my new favourite substitute for a pet rat.

*for educational purposes, obviously.*

---

### tl;dr

`Arc.exe` (`Arc Services`, version `1.3.0.0`, linked with LLVM `lld-link`) is an anticheat and custom launcher rolled into 1. instead of just starting Fortnite as a normal child process, it **loads the entire game inside its own memory** and wraps it in a thick *massive* stack of protections:

- **0 static PE imports:** all **`271 / 271`** hidden Win32 APIs live behind custom `.vmf2` / `.vmfd` lazy import stubs (with **0 misses** once decoded)
- **a custom virtual machine:** **`39` virtualized functions** running **`~440 KB`** of encrypted bytecode across **`102` unique opcode handlers** (all `102` lifted, including `cpuid`, `rdtsc`, `syscall`, `crc32`, and `popcnt`)
- **25 tracked inline hooks + 2 live VEH handlers + live vtable/IAT patches:** watching DLL loads, threads, APCs, DirectX, HTTP proxies, instrumentation callbacks, `APlayerController::execClientTravelInternal`, and `FCurlHttpRequest::ProcessRequest`
- **anti-VM & Windows gates:** embedded `VMAware` (`39` weighted checks), testsigning/DSE, pending reboot, and vulnerable driver blocklist
- **dual TPM checks & full PCR replay:** rehashes your TCG boot log and checks it against your live hardware TPM
- **Windhawk & Authenticode signer pinning:** every encrypted blob in the verification engine decoded (no HTTPS/TLS cert pinning anywhere in `WinHttp`)
- **in-process manual PE mapping:** drops a **`181.87 MB` Fortnite `15.30` (UE `4.26.0`)** image into 1 giant `RWX` block

grab some monster before reading this :)

---

## 1. the binary (and why it has 0 imports)

opening up `Arc.exe` in memory (`8.35 MB` mapped), you immediately notice it isn't a normal Visual Studio build. the CodeView debug record literally says `"LLD PDB."` (`Arc.pdb`), meaning it was compiled and linked with **LLVM (`lld-link`)** and packed with opaque predicates and split mix MBA math to confuse decompilers.

the section layout looks like this:

```text
Arc.exe (12 sections, no Rich header, GuardFlags = 0)
├── .text     (3.15 MB)    4,025 unique functions (launcher, hooks, crypto, VMAware)
├── .rdata    (296 KB)     strings, crypto constants, 56 AOBs, encrypted Windhawk/verification pools
├── .data     (48 KB)      globals, nlohmann::json 3.12.0 RTTI, cached HW info, mapped game base
├── .pdata    (48 KB)      original unwind info for .text
├── .arcgd    (8 bytes)    discrete GPU flags (both set to 1)
├── .fptable  (256 bytes)  13/32 live MSVC CRT thunks (locked read-only)
├── .tls      (2 bytes)    TLS template (single callback forwards TLS to mapped Fortnite)
├── _RDATA    (500 bytes)  small thunk list
├── .rsrc     (179 KB)     error messages in 35 languages (55 strings each, IDs 1000..1054)
├── .reloc    (4.4 KB)     2,151 base relocations
├── .vmf2     (4.59 MB)    import stubs, 12 encrypted DLL names, custom VM, 823 unwinds
└── .vmfd     (3.2 KB)     271 import slots, 271 DLL pointers, 4 B pad, 1 spinlock
```

3 things jump out right away:

1. **no import table at all.** both `IMPORT` and `IAT` directories are completely zeroed, so static tools like PE-bear can't see a single Windows API Arc calls.
2. **relocated exception directory.** Windows unwind entries were moved out of `.pdata` into `.vmf2`: `4,849` entries total (`4,026` `.text` + `823` `.vmf2`, almost all using `UNW_FLAG_CHAININFO`). the sole duplicate unwind entry is a degenerate C++ EH4 cleanup funclet emitting both a handler-bearing record and a deduplicated handler-less copy.
3. **discrete GPU exports (`.arcgd`).** Arc exports `NvOptimusEnablement` and `AmdPowerXpressRequestHighPerformance` (plus 1 unnamed ordinal export that reads the Fortnite exe path and calls into a VM networking helper, unused by any loaded module). that's the basic trick games use to force laptops onto the dedicated GPU.

---

## 2. the import stripper (`.vmf2` & `.vmfd`)

since `Arc.exe` has 0 static imports, every Win32 call routes through `.vmf2`. scanning `.vmf2` turned up **`257` direct 19-byte stubs** plus **`9` register-loading 55-byte stubs** (`266` static stubs covering **`260`** unique `.vmfd` slots).

the remaining **`11` slots** have **no static `.vmf2` stub at all**. they're resolved and called straight from inside VM bytecode:

- **inside `WinMain`'s VM (`9` slots):** `AddDllDirectory`, `SetDefaultDllDirectories`, `SetCurrentDirectoryW`, `GetSystemDirectoryW`, `CreateSemaphoreA`, `SetSecurityInfo`, `CreateFileMappingW`, `MapViewOfFile`, `UnmapViewOfFile`
- **inside a 42-byte VEH lambda:** `RtlAddVectoredExceptionHandler`
- **inside its own small VM stub:** `GetForegroundWindow`

inside `.vmfd`, right after the `271` 64-bit import slots sit `271` parallel 32-bit DLL-name pointers, `4` bytes of alignment padding, and `1` 64-bit spinlock.

### step 1: the 12 "encrypted" DLL names

at the end of `.vmf2` sit `12` length-prefixed encrypted DLL names. the first byte of every name isn't even encrypted, and the rest just subtract `0x43 * index`:

```python
pt = bytes((ct[i] + 0x43 * i) & 0xff for i in range(length))
```

that 1 line spits out all `12` DLLs instantly:

```text
KERNEL32.dll   (154 slots)     GDI32.dll      (8 slots)
USER32.dll     ( 33 slots)     ADVAPI32.dll   (6 slots)
gdiplus.dll    ( 31 slots)     SETUPAPI.dll   (6 slots)
WS2_32.dll     ( 12 slots)     ncrypt.dll     (3 slots)
WINHTTP.dll    ( 11 slots)     tbs.dll        (2 slots)
ntdll.dll      (  4 slots)     SHELL32.dll    (1 slot)
```

### step 2: the fast path (decoding 208 live pointers)

on disk, every slot has its top bit set (`not resolved`). the first time Arc calls an API, a slow resolver looks it up, encrypts the pointer with the top bit cleared, and saves it back into `.vmfd`. every call after that takes the fast path.

folding away the fake jumps and always-true math checks (`x*(x+1)&1 == 0`, `x^2 & 7 != 3`), the whole pointer decoder is just `6` lines of python:

```python
M64 = 0xffffffffffffffff
M63 = 0x7fffffffffffffff
K1  = 0x686e436d95abc917 ^ 0x84034de

def decode_slot(slot_va, val):
    r10 = (((slot_va * K1) & M64) ^ 0xad2c87b52c120626) & M63
    rax = (((val << 0x1b) & M64) | (val >> 0x24)) & M63
    rax = ((rax ^ r10) * 0x298643fd326c064f) & M63
    r11 = (((r10 << 0x16) & M64) | (r10 >> 42)) & M63
    return (rax - r11) & M63
```

matching every decoded live address against the loaded DLL export tables recovers **`208 / 208` live APIs with 0 misses**.

### step 3: the slow path (cracking the remaining 63 APIs)

for the `63` slots not touched yet during that session, the slow path grabs the `.vmfd` spinlock and checks bit 62:

- **if bit 62 is `1`:** plain **ordinal import**. only **`1`** unresolved slot uses this path: `WS2_32.dll`'s **`WSACleanup` (ordinal `#116`)**, invoked from Arc's virtualized TCP/DNS connector. the other `11` `WS2_32.dll` slots already resolved live through the fast path.
- **if bit 62 is `0`:** walks `PEB->Ldr` (plus `ApiSetMap` v6 for `api-`/`ext-` redirects) and hashes `dll_name_lowercase + 0xff + function_name`:

```python
def vmf2_hash(dll_lower, func_name):
    def mix(h, b):
        h ^= b
        h = ((h << 0x12) | (h >> 46)) & M64
        h ^= 0x97487b21bf3b07f8
        return (h * 0x76a16c98559737a1) & M64
    h = 0xaaf0b581dacc665c
    for c in dll_lower.encode("latin1"):
        h = mix(h, c)
    h = mix(h, 0xff)
    for c in func_name.encode("latin1"):
        h = mix(h, c)
    h = ((h ^ (h >> 0x1c)) * 0xa5da274027caf8b5) & M64
    h = ((h ^ (h >> 0x1d)) * 0x396e49dc2dc58c71) & M64
    return (h ^ (h >> 0x1f)) & 0x3fffffffffffffff
```

that cracks all **`62 / 62`** remaining hashed slots (**0 misses**). total recovered import table: **`271 / 271` Win32 APIs**.

---

## 3. inside the custom `.vmf2` virtual machine

beyond hiding imports, Arc virtualizes **`39` functions** inside `.vmf2`. all **`39 / 39`** share the exact same descriptor layout and jump into one unified VM entry:

- saves callee-saved GPRs and `xmm0..xmm15`, builds a local stack frame, and zeroes `103` 64-bit context slots (and wipes them again on exit as anti-forensics)
- decodes its **`128`-byte function descriptor** (`ror64(val ^ K_A, 32) - K_B`)
- runs a direct-threaded interpreter over **`439,693` bytes (`~440 KB`)** of byte-stream-encrypted bytecode (Murmur-style permutation keyed by instruction offset + per-function seed)
- pairs `29` of the `39` functions with sparse `0xffffffff`-sentinel **RVA-to-VIP mapping tables** (that's how the VM handles control flow / exception unwinding across virtualized code)
- binds **`15` of the `39` functions** to a **caller return address** (`13` of them specifically bind to the VM's own fast native-call trampoline, so those VM-to-VM callees refuse to decrypt if called from outside `.vmf2`!)
- keeps **all `32` virtual register slots** (`16` GPRs + `16` extended/scratch slots) plus **`2` internal ALU/flag scratch slots** **affine-encrypted in memory** (`slot = ~(reg * key0 + C[i])`, with `key0 * key1 ≡ 1 mod 2^64`)

### the 102 opcode handlers (all lifted)

the `256`-entry encrypted dispatch table maps onto **`102` unique handlers** (`85` singletons + `17` multi-opcode handlers sharing `op % 17` residue classes). every single one follows clean CFG paths to dispatch or exit:

```text
ALU / shift / flags / branches   40 handlers   (add, sub, mul, xor, nor, shifts, cmp, setcc, jcc)
Data / imm / ext / move          23 handlers   (mov imm64, movzx/movsx, register moves)
Memory & addressing               11 handlers  (byte/word/dword/qword load/store, LEA)
SSE / XMM                          6 handlers  (SIMD move/math + packed sub-opcodes)
System / anti-VM                   6 handlers  (cpuid, rdtsc, syscall, gs:[0x30] TEB, gs: R/W)
Calls & imports                    4 handlers  (full 16-GPR/16-XMM native call, 6-XMM fast trampoline, import resolver)
Stack / flags / prefix / meta     10 handlers  (push/pop, pushfq/popfq, superinstruction prefixes, vmexit)
Bit / crypto                       2 handlers  (popcnt, hardware crc32)
```

it even packs **superinstruction prefixes** (tiny handlers that preload `rsi`/`r10`/`r13` from the bytecode stream to feed the very next opcode) and a dedicated `VM_RESOLVE_IMPORT` handler so virtualized functions can look up `.vmfd` APIs without leaving the VM.

### what the biggest VM functions actually do

- **`WinMain` orchestrator (`58.4 KB`, `56` VM imports):** the main hardened launcher. does privilege escalation, DLL search-path hardening (`SetDefaultDllDirectories` + `AddDllDirectory`), single-instance semaphore (`\BaseNamedObjects\ArcClient_rokzoyzmxxjqekqdqkipgkdueoybqjqo`), process DACL hardening (`SetSecurityInfo`), `3` separate file-mapping cycles, and splash redraw loops.
- **largest VM state machine (`153.6 KB`):** massive core state machine (`SetLastError` ×15, `CloseHandle` ×4).
- **virtualized TCP/DNS connector (`31.2 KB`):** runs `WSAStartup`, `getaddrinfo`, `FreeAddrInfoW`, `setsockopt`, `ioctlsocket`, `closesocket`, and `WSACleanup` (ordinal `#116`).
- **unnamed Export #1 helper (`4.35 KB`):** wraps `WSAGetLastError`, `closesocket`, and `send`.
- **background watchdog thread (`3.16 KB`):** spawned `84 ms` after startup, loops on `Sleep` + native checks, with an embedded `ud2; ret` trap.
- **zero VM calls to `tbs`, `ncrypt`, or `WinHttp`.** all TPM, CNG, and HTTPS logic stays in native `.text`.

### the central detection reporter (all 15 event IDs)

almost every anticheat hook funnels into one virtualized reporter (`4.51 KB`, **`42` calls across `32` functions**) taking `(uint32 event_type, std::string* detail, uint8 flag)`. mapping every single call site uncovered **`15` event IDs**:

| Event ID | Trigger / Source | Action |
| :---: | --- | --- |
| `0` | file / DLL Authenticode & Windhawk hash verification | report (`flag=0`) |
| `2` | `D3DCompile` / `D3D11CreateDevice` / `SwapChain` hooks | fatal (`flag=1`, syscall) |
| `3` | layered window / process / overlay telemetry | report (`flag=0`) |
| `4` | caller return address outside Fortnite `.text` (5/5 sites) | **immediate `NtTerminateProcess` syscall** |
| `5` | callback/target outside Fortnite `.text` & `Arc.exe` | **immediate `NtTerminateProcess` syscall** |
| `6` | hooked system API / module integrity checks (`RtlAddFunctionTable`, TEB stack bounds) | fatal (`flag=1`, syscall) |
| `9` | short stub `ret` + byte-sum integrity check | fatal (`flag=1`) |
| `10` | `BaseThreadInitThunk` / `OpenThread` / `GetThreadContext` | mixed (`flag=0/1`, syscall) |
| `11` | `jmp [rip+disp]` (`ff 25`) detour trampoline check | fatal (`flag=1`) |
| `15` | `"PE"` header validation check | fatal (`flag=1`) |
| `18` | fatal thread / anti-injection violation | **immediate `NtTerminateProcess` syscall** |
| `20` | dynamic event ID in integrity module | fatal (`flag=1`) |
| `22` | integrity / cert-cluster telemetry | report (`flag=0`) |
| `23` | `FlushInstructionCache` hook | fatal (`flag=1`) |
| `27` | `OpenProcess` / `GetCurrentProcess` (`[didnt die?]`) | report + syscall exit |

---

## 4. live hooks, VEH, and the Fortnite hooks

Arc keeps a **custom 25-node circular doubly-linked hook list** (each node stores `{next, prev, target, orig[5], patch[5]}` with **no `isEnabled` flag**) backed by two `64 KB` `RWX` slabs: one near `ntdll.dll` (`23` system hooks) and one right below Fortnite (`2` game hooks):

- **anti-injection & manual-map traps (`14` hooks):**
  - `LdrLoadDll`, `LdrInitializeThunk`, `KiUserApcDispatcher`, `BaseThreadInitThunk`: watches every DLL load, thread start, and APC.
  - `LoadLibraryA`, `LoadLibraryExA`, `RtlAddFunctionTable`, `FlushInstructionCache`: catches loaders mapping code or registering unwind tables.
  - `NtProtectVirtualMemory`, `NtQueryVirtualMemory`, `NtUserCreateWindowEx`: watches memory changes, scans, and overlay window creation.
  - **`NtSetInformationProcess`:** tiny `6`-instruction stub that specifically intercepts class `0x28` (`ProcessInstrumentationCallback`) and silently returns `STATUS_SUCCESS`.
  - **`GetSystemTimeAsFileTime` & `GetSystemInfo`:** sneaky anti-manual-map return-address traps. almost every C/C++ DLL calls these during CRT startup (`__security_init_cookie`), handing Arc an unbacked return address straight to the central VM reporter.
- **anti-overlay & anti-shader-cheat (`3` hooks):**
  - `D3DCompile`, `D3D11CreateDevice`, `D3D11CreateDeviceAndSwapChain`.
- **HTTP proxy killers (`2` hooks):**
  - `WinHttpGetDefaultProxyConfiguration` (**`5` instructions**) and `WinHttpGetIEProxyConfigForCurrentUser` (**`6` instructions**) zero out proxy config / force `NO_PROXY` and return `TRUE`, blocking Fiddler, Charles, and mitmproxy system proxies.
- **self-cloaking (`4` hooks + live IAT patch):**
  - `GetModuleFileNameA/W` and `GetModuleHandleExA/W`, plus a live patch on Fortnite's own IAT slot so the manually mapped game thinks it's running as a normal exe.
- **Fortnite `15.30` engine hooks (`2` nodes in the circular list):**
  - **`APlayerController::execClientTravelInternal`:** **active.** Arc intercepts travel URLs and ports directly inside Unreal Engine's native function dispatcher.
  - **`FPakPlatformFile::Mount`:** created in the hook list (`24/25` nodes are live-patched), but node `#20` actually holds its exact original bytes intact in memory during this snapshot (restored post-mount or reverted externally).
- **bonus inside the game hook slab:** Arc also emits **`15` custom JIT pointer-crypto stubs** (`rol`/`not`/`ror`) that encrypt and decrypt an internal Fortnite pointer on the fly.

### the 2 live Vectored Exception Handlers (VEH)

decoding Windows 11's `LdrpVectorHandlerList` using the process cookie revealed **2 live VEH handlers** (and `0` VCH handlers):

1. **`CLoader` fault logger (`XAPOFX1_5.dll`):** logs plugin faults (`0xc0000005`, invalid instruction, priv instruction, stack overflow, and custom fault codes).
2. **`Arc.exe` exception handler:** catches `ACCESS_VIOLATION` and `SINGLE_STEP`, traps **`Fortnite EntryPoint + 9`**, invokes an internal callback table, and starts **Tellurium init**.

---

## 5. anti-VM (VMAware), dual TPM paths, and Windows gates

### VMAware (anti-VM & anti-sandbox)

Arc embeds a heavy build of **VMAware** driven by a **`39`-entry weighted check table** (scores `20..150`) backed by `267` core functions:

- hypervisor devices, drivers, and pipes (`VBoxMiniRdrDN`, `VBoxTrayIPC`, `HGFS`, `cuckoo`, `PhysicalDrive%u`, `QEMU_VIRTUAL_DMI`)
- sandbox/analysis DLLs (`SxIn.dll`, `cmdvrt32.dll`, `cmdvrt64.dll`, `cuckoomon.dll`, `sbiedll.dll`, `vmcheck.dll`)
- Hyper-V / VBS binaries (`tcblaunch.exe`, `hvix64.exe`, `hvax64.exe`, `hvaa64.exe`, `hvam64.exe`, `hvloader.dll`, `securekernel.exe`, `skci.dll`, `hiberresume.exe`, `hiberrsm.exe`)
- `ACPI`/`SMBIOS`/`UEFI NVRAM` (`SeSystemEnvironmentPrivilege`), `SGDT`/`SIDT`, MSR/KVM interception, `SVM_EXCEPTIONS`, Wine detection, GitHub runner detection (`runnervm`), and CPU topology (`P-Core`/`E-Core`)
- CPU, motherboard, and hypervisor brand strings cached at runtime (redacted here)

### dual TPM paths & measured-boot PCR replay

Arc runs **two separate TPM subsystems**:

1. **static `tbs.dll` + `ncrypt.dll` path:** direct calls to `Tbsi_GetDeviceInfo`, `Tbsip_Submit_Command`, `BCryptExportKey`, `BCryptDestroyKey`, and `BCryptGenRandom` for attestation (paired right next to the embedded **SHA-512** Ed25519-style signing routine described below).
2. **VMAware TPM checks (scores `150` and `45`):** dynamically loads `bcrypt.dll` and `tbs.dll` (`Tbsi_Context_Create`, `Tbsi_Get_TCG_Log_Ex`, `Tbsip_Submit_Command`, `Tbsip_Context_Close`), parses **`Spec ID Event03`** from your boot TCG log, **rehashes the boot events itself** with SHA-256, and compares them against your live hardware TPM PCR registers:
   - flags emulated/software TPMs (`TPM: libtpm detected`)
   - flags tampered boot state (`TPM: Detected mismatch on hardware PCR`)
   - skips mismatches after sleep/hibernate resume
   - exempts **`LENOVO`**, **`Hewlett-Packard`**, and **`Acer`** because their TPM firmware is buggy

### Windows security gates & single-instance semaphore

Arc's localized StringTable (`1000..1054`, **`35` languages**, `55` entries each) covers kicking you for running in a VM (`1006`), testsigning/DSE off (`1007`), duplicate client (`1008`), outdated/updated build (`1012`/`1013`), pending reboot (`1019`), and disabled vulnerable driver blocklist (`1020`).

checking `.text` proved **zero** direct calls to any of those 7 IDs, zero `RegOpenKeyEx`/`RegQueryValueEx` imports, and zero `SystemCodeIntegrityInformation` syscalls. those gates run **inside `.vmf2` VM bytecode** (with the process holding a live handle to `HKLM\SYSTEM\ControlSet001\Control\Session Manager` for pending-reboot state and the single-instance semaphore `\BaseNamedObjects\ArcClient_rokzoyzmxxjqekqdqkipgkdueoybqjqo`).

---

## 6. auth, crypto stack, Windhawk detection, and Tellurium

the live auth backend is **`https://dev-auth-v1.arc-services.dev`**.

Arc reads a JSON config (`AuthURL`, `ClientID`, `Executable`, `Splash`) via **`nlohmann::json 3.12.0`** plus launch flags (`-AUTH_TYPE=exchangecode`, `-AUTH_PASSWORD=<redacted>`, `-fltoken=<redacted>`, `-caldera=<redacted JWT>`), sending headers `X-Arc-Client:`, `Content-Type: application/json`, and `Accept: application/json`:

```graph
type: flow
direction: td
title: Arc auth flow (dev-auth-v1.arc-services.dev)
Read config JSON (AuthURL, ClientID, Executable, Splash) --|fetch methods|--> Auth backend (ClientID)
Auth backend (ClientID) --|request challenge|--> Validate challenge (methodId)
Validate challenge (methodId) --|submit proof + verifier + auth|--> Consume challenge & check sessions
Consume challenge & check sessions --|session created|--> Launch Fortnite 15.30 (Tellurium redirect)
```

### crypto inventory & TLS pinning check

- **SHA-256 & HMAC-SHA256** (including a threaded implementation)
- **SHA-512** (full `K[0..79]` table): 4 callers funneling into `SHA-512(buf1[32] || buf2[32] || msg[len])` right beside `BCryptGenRandom` and TPM attestation (structurally matches Ed25519-style signing)
- **CRC32C (Castagnoli)**, **IEEE CRC32**, and **FNV-1a 64-bit**
- **X.509 / RSA / RSAES-OAEP** (`RSA1` public and `RSA2` private CNG blob magics)
- **ChaCha20 constant (`"expand 32-byte k"`):** present in `.rdata` with **zero** references anywhere (unused template residue)
- **HTTPS/TLS cert pinning:** **none in `WinHttp`.** Arc checks `INTERNET_SCHEME_HTTPS` and passes `WINHTTP_FLAG_SECURE`, with zero `WinHttpQueryOption`, `WinHttpSetOption`, `WinHttpSetStatusCallback`, or `SECURITY_FLAG_IGNORE_*` flags, and all session/request handles stay local to that single function. every `crypt32.dll` and `wintrust.dll` call in Arc is strictly for **PE Authenticode / catalog signer pinning** or **TPM EK/AK cert-store inspection**.

### every encrypted Windhawk & verification string decrypted

Arc uses compile-time SplitMix/LCG + MBA XOR loops (`2*(a|b)-(a+b)`) to encrypt 16-byte string blocks across `89` functions. emulating those loops directly decrypted **all `33 / 33` blobs** in the main verification engine (plus its shared 80-byte constant pool `L"SHA256"`, `L"SHA1"`, `L"SHA256"`, `L"%02X"`, `"Process: "`):

- **Windhawk mod-engine paths:**
  - `C:\ProgramData\Windhawk\Engine\Mods\64\`
  - `C:\Program Files\Windhawk\Engine\`
- **Authenticode & catalog signer verification strings:**
  - `"Module verification failed, File path: "`
  - `"Module verification failed (#2), mapped path: "` / `", expected path: "`
  - `"embedded wvt="`, `" signer err="`, `" ts err="`, `" | catalog"`, `" | result="`, `" sha256:"`
  - `" (leaf only)"`, `" no-chain"`, `" unpinned"`, `" expired"`, `" ts=null"`, `" signer=null"`, `" no-signers"`, `" pinned"`
  - `"hash-failed="`, `"ctx-failed"`, `" open-failed="`
- **neighboring anti-injection & spoofed-path detections:**
  - `"[didnt die?] process: %lu, access: %08lx, path: "`
  - `"C:\Windows\Resources\svchost.exe"` & `"C:\Windows\Resources\Themes\explorer.exe"`
  - `"start address: %llx"`
  - `".dll"`, `"\dxgi.dll"`, `"\d3d9.dll"`, `"\d3d11.dll"`, `" (has WX sect)"`
  - `"[2] AllocationBase: "`, `", Size: "`, `", Type: "`
  - overlay/window telemetry keys (`"Process: "` through `", Alpha: "`)

### Tellurium (live vtable redirect)

once authenticated, **Tellurium** redirects **`7` Epic Games domains** to the private server by **live-patching Fortnite's `FCurlHttpRequest::ProcessRequest` vtable slot** to point into Arc's domain matcher before tail-jumping back to the original Unreal function:

```text
ol.epicgames.com           ak.epicgames.com
ol.epicgames.net           epicgames.dev
on.epicgames.com           superawesome.com
game-social.epicgames.com
```

---

## 7. manual mapping Fortnite 15.30 (in 1 giant RWX blob)

after showing `Splash.bmp` (GDI+), Arc validates the game path, manually maps Fortnite into its own memory, and resolves Fortnite's imports itself.

because Arc wipes the `MZ` header and part of the COFF header (`PE` signature, `Machine`, `TimeDateStamp`, and symbol table fields, leaving `e_lfanew`, Optional Header, and all 9 section headers intact), a naive PE scan misses it:

```text
+-------------------------------------------------------------------+
|  Type:       MEM_PRIVATE (1 contiguous committed allocation)      |
|  Size:       181.87 MB                                            |
|  Protect:    PAGE_EXECUTE_READWRITE  <-- whole image left RWX     |
|  Header:     DOS header, PE sig, Machine & TS wiped               |
|  Build:      ++Fortnite+Release-15.30-CL-15341163                 |
|  Engine:     Unreal Engine 4.26.0 (built Feb 6 2021)              |
+-------------------------------------------------------------------+
```

there is no `FortniteClient-Win64-Shipping.exe` anywhere in the module list, yet `Arc.exe` hosts **`270` active threads** and **`164` loaded DLLs**:

- **`179`** Fortnite 15.30 threads (worker pool + game entry)
- **`36`** AMD GPU driver (`amdxx64.dll`), **`32`** `xaudio2_9.dll`, **`5`** `ucrtbase.dll` (game / Discord RPC / Logitech RGB), **`5`** `CONCRT140.dll`, **`3`** `RzChromaSDK64.dll`
- **`2` `Arc.exe` threads** (main thread + continuous VM-backed watchdog thread)
- **`2`** `ntdll` worker pool, **`2`** `libScePad.dll`, **`1`** `mswsock.dll`, **`1`** `XAPOFX1_5.dll` (`CLoader` polling thread), **`1`** `AudioSes.dll`, **`1`** `amdihk64.dll`

Arc's single **TLS callback** forwards both static and expansion TLS slots and callbacks straight into the mapped Fortnite image. Arc also carries **`56` AOB signatures** (`54` in its main scanner, which includes a `"4.27.0"` multi-version compatibility string, plus `2` in a separate module).

---

## 8. the plot twist: Stellar's `CLoader` (`XAPOFX1_5.dll`)

**`XAPOFX1_5.dll`** (`15.6 MB`) isn't DirectX audio at all. it's **`cloader.dll` (`CLoader`)**, Stellar's custom Unreal plugin loader. it embeds and maps **`21` custom UE plugins** straight into the game:

- **`MSSBckp`** (`7.7 MB`, wiped header): MetaSounds backport plugin
- **`20` `PAGE_EXECUTE_READ` plugins:** `Chooser`, `ContextualAnimation`, `ProxyTable`, `SoundLibrary`, `FortCompanionDeps`, `CosmeticCompanionsRuntime`, `CosmeticCompanionsUI`, `CosmeticShoes`, `FortCtrlRig`, `FortSwinging`, `FurBackport`, `HTTPNodes`, `KawaiiPhysics`, `MeshOverlayMaterial`, `OrdinalCheck`, `PlayerCompanionRuntime`, `StellarFX`, `StellarInventory`, `StellarSettings`, and `StellarTODM`

`CLoader` also exports **`ArcIsTrustedAddress`** (ordinal `1`), which range-checks addresses against all `21` mapped plugin ranges. exhaustive ASCII, UTF-16, and hash scanning across `Arc.exe` (including all `~440 KB` of decrypted VM bytecode) plus all `21` plugins turned up **zero** callers or references.

right next to it sits **`EOSSDK-Win64-Shipping.DLL`** (`EOSSDKProxy`, `52` RTC/core exports). it mentions `EOSSDK-Win64-Shipping-1.20.dll` in a string, though `1.20` isn't loaded in this session.

now for the funny part: `CLoader` names the **exact same Win32 APIs** Arc hooks (`GetSystemTimeAsFileTime`, `GetSystemInfo`, `LoadLibraryA/ExA/W`, `RtlAddFunctionTable`, `FlushInstructionCache`, `NtProtectVirtualMemory`, `NtQueryVirtualMemory`, `GetModuleFileNameA/W`). because those `21` plugins live in unbacked memory, calling Windows directly would trip Arc's own anticheat hooks!

so `CLoader` ships a tiny executable **`.arctr`** section:

```asm
sub rsp, 0x28
call r10
add rsp, 0x28
ret
```

it emits 22-byte thunks (`mov r10, target; mov rax, &.arctr; jmp rax`), wrapping `GetSystemTimeAsFileTime` so return-address checks see the backed `XAPOFX1_5.dll` module instead of an unbacked plugin. on top of that:

- **`CosmeticShoes`** installs **`5` active inline hooks** directly inside Fortnite's code (including `EFortItemType` checks, `STAT_McpItem_InitializeInstance`, and `OnBoundingActorEndedPlay`)
- **`5` shared unpatched original-function trampolines** hand plugins fast entrypoints to `StaticFindObject`, `StaticLoadObject`, `GUObjectArray` chunk lookup, `UObject::ProcessEvent`-family dispatch, and `UMeshNetworkComponent::ProcessEvent`
- a pair of fault-log thunks route `CosmeticCompanionsRuntime` and `FortSwinging` into `CLoader`'s `PluginFaults.log` handler
- there's even a **raw direct `NtProtectVirtualMemory` syscall stub** (`mov r10, rcx; mov eax, 0x50; syscall; ret`) sitting in executable memory, bypassing Arc's inline hook completely!

---

### final thoughts

honestly, `Arc.exe` has way more going on than most private-server anticheats. 0 static imports, a `39`-function VM, `25` hooks, VEH, dual TPM checks with boot-log PCR replay, Windhawk/Authenticode verification, proxy killers, and a whole `181.87 MB` PE mapper in one binary.

still pretty funny that a 1-line `+ 0x43 * i` cipher and a 6-line decoder undo all `271` hidden imports, and `CLoader`'s `.arctr` trampoline basically hands you a checklist of every API Arc watches..

and i still want visitation rights for yozora's rat.

hope you enjoyed the breakdown. go grab another monster :)
