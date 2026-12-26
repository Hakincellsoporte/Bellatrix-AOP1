# Bellatrix AOP1 — Android Exploit Chain Analysis

> **Security Research** — Analysis of a kernel-level exploit binary targeting MediaTek and Unisoc SoCs  
> **Date:** December 2026  
> **Status:** Complete

---

## Abstract

Analysis of **Bellatrix AOP1 Agent**, an ARM64 ELF binary designed to run on Android devices via ADB. The binary achieves kernel-level privilege escalation on MediaTek MT6768 SoCs using `vmsplice`/`splice` pipe-based kernel exploitation, injects a custom kernel module to disable SELinux, extracts hardware cryptographic keys from the SoC, and re-signs bootloader partitions — all from an unprivileged ADB shell session (uid=2000) without requiring prior root access.

---

## Table of Contents

- [Key Findings](#key-findings)
- [Binary Identification](#binary-identification)
- [Execution Flow](#execution-flow)
- [ADB Command Chain](#adb-command-chain)
- [Privilege Escalation Chain](#privilege-escalation-chain)
- [Internal Strings](#internal-strings)
- [Encrypted Payload](#encrypted-payload)
- [Supported Chipsets](#supported-chipsets)
- [IOCs](#iocs-indicators-of-compromise)
- [Mitigations](#mitigations)

---

## Key Findings

| Finding | Detail |
|---------|--------|
| **Exploit type** | Kernel privilege escalation via `vmsplice`/`splice` pipe manipulation |
| **Initial access** | ADB shell (uid=2000, no root required) |
| **Final privilege** | uid=0 (root) + Ring 0 (kernel module) |
| **Target SoC** | MediaTek MT6768 (Helio G85) + Unisoc/Spreadtrum |
| **Payload** | 96KB encrypted kernel module (`.aegis_ko`) embedded in `.rodata` |
| **Encryption** | Custom algorithm (entropy 7.78–7.85, no standard crypto signatures) |
| **Anti-forensics** | Full cleanup of all exploit artifacts post-execution |
| **Persistence** | Re-signs bootloader partitions (LK, trustos, Seccfg, uboot) |

---

## Binary Identification

```
Codename    : Bellatrix AOP1 Agent
Size        : 218,864 bytes
Format      : ELF 64-bit LSB executable, ARM aarch64
Linker      : /system/bin/linker64
Entry point : 0x220AC
Sections    : 25
Target      : Android / MediaTek MT6768 + Unisoc
```

### ELF Sections

| Section | Size | Purpose |
|---------|------|---------|
| `.text` | 86.6 KB | Executable code |
| `.rodata` | 102.8 KB | Read-only data (contains encrypted .aegis_ko payload) |
| `.integrity` | 264 bytes | Self-integrity verification |

---

## Execution Flow

```
┌─────────────────────────────────────────────────────────┐
│  HOST (Windows application)                             │
│                                                         │
│  1. Detect device via ADB                               │
│  2. Read model + chipset via getprop                    │
│  3. Kill third-party apps (lock agents, updaters)       │
│  4. Push Bellatrix binary to /data/local/tmp/           │
│  5. chmod +x and execute                                │
│  6. Poll debug.aop1.* properties for result             │
│  7. Cleanup all temp files                              │
│                                                         │
│         ┌──── ADB over USB ────┐                        │
└─────────┤                      ├────────────────────────┘
          │                      │
┌─────────▼──────────────────────▼────────────────────────┐
│  ANDROID DEVICE (Bellatrix runs autonomously)           │
│                                                         │
│  Phase 1 ─ Kernel Exploit (vmsplice/splice)             │
│             uid=2000 → uid=0                            │
│                                                         │
│  Phase 2 ─ Kernel Module Injection (.aegis_ko)          │
│             SELinux disabled, SoC hardware exposed      │
│                                                         │
│  Phase 3 ─ HW Key Extraction from SoC                  │
│                                                         │
│  Phase 4 ─ Partition Re-signing                         │
│             trustos / LK_A / LK_B / Seccfg /           │
│             uboot_a / uboot_b                           │
│                                                         │
│  Phase 5 ─ Set result properties + delete all traces    │
└─────────────────────────────────────────────────────────┘
```

---

## ADB Command Chain

Complete sequence of ADB commands used to deploy and execute the binary:

```bash
# 1. Clean previous session files
adb shell rm -f /data/local/tmp/aop1_client_diag.txt \
                /data/local/tmp/aop1_factory_diag.txt \
                /data/local/tmp/aop1_frp_diag.txt

# 2. Force-stop all third-party applications
adb shell pm list packages -3 | cut -d: -f2 | \
  while read p; do am force-stop $p >/dev/null 2>&1; done

# 3. Deploy binary with obfuscated name
adb push bellatrix_x6840.bin /data/local/tmp/.<8_hex_chars>
adb shell chmod +x /data/local/tmp/.<8_hex_chars>

# 4. Prepare assets directory
adb shell rm -rf /data/local/tmp/.aegis_assets 2>/dev/null; true

# 5. Execute
adb shell /data/local/tmp/.<8_hex_chars>

# 6. Poll for completion
adb shell getprop debug.aop1.frp              # 0 = success
adb shell getprop debug.aop1.paytrigger_after  # 0 = success

# 7. Cleanup
adb shell rm -f /data/local/tmp/.<8_hex_chars> \
                /data/local/tmp/.dfa1e
```

### Result Properties

| Property | Value | Meaning |
|----------|-------|---------|
| `debug.aop1.frp` | `0` | FRP disabled |
| `debug.aop1.paytrigger_after` | `0` | Lock agent disabled |
| `debug.aop1.unlock` | `1` | Unlock complete |

### Device Properties Read Before Execution

```
ro.product.model                ro.hardware.chipname
ro.product.manufacturer         ro.build.version.release
ro.build.version.sdk            ro.build.version.security_patch
ro.board.platform               ro.product.cpu.abi
ro.mediatek.platform            ro.soc.model
ro.boot.hardware                ro.boot.hardware.sku
/proc/device-tree/compatible
```

---

## Privilege Escalation Chain

```
uid=2000 (ADB shell, unprivileged)
    │
    ▼
┌───────────────────────────────────────┐
│ Stage 1: vmsplice + splice           │
│                                       │
│ Manipulates kernel pipe buffers to    │
│ write to read-only memory pages.      │
│ Overwrites kernel credentials.        │
│                                       │
│ Result: uid=0 (root)                  │
└───────────────┬───────────────────────┘
                │
                ▼
┌───────────────────────────────────────┐
│ Stage 2: insmod .aegis_ko           │
│                                       │
│ Decrypts 96KB payload from .rodata    │
│ Writes to /data/local/tmp/.aegis_ko   │
│ Loads as kernel module (Ring 0)       │
│ Disables SELinux enforcement          │
│ Opens direct access to SoC hardware   │
└───────────────┬───────────────────────┘
                │
                ▼
┌───────────────────────────────────────┐
│ Stage 3: HW Key Dump                │
│                                       │
│ Reads cryptographic keys from SoC     │
│ via /dev/mem or ioctl to MediaTek     │
│ security driver.                      │
│ Keys are unique per physical chip.    │
└───────────────┬───────────────────────┘
                │
                ▼
┌───────────────────────────────────────┐
│ Stage 4: Partition Re-signing        │
│                                       │
│ Uses dumped HW keys to re-sign:       │
│  • trustos    • LK_A    • LK_B       │
│  • Seccfg     • uboot_a • uboot_b    │
│                                       │
│ Bypasses Android Verified Boot (AVB)  │
└───────────────┬───────────────────────┘
                │
                ▼
┌───────────────────────────────────────┐
│ Stage 5: Report + Cleanup            │
│                                       │
│ __system_property_set:                │
│   debug.aop1.frp = 0                 │
│   debug.aop1.paytrigger_after = 0    │
│   debug.aop1.unlock = 1             │
│                                       │
│ rm -rf:                               │
│   .aegis_ko / .aegis_assets /        │
│   .dfa1 / .dfa1i / ko_diag.txt       │
└───────────────────────────────────────┘
```

---

## Internal Strings

### Execution Progress Messages

```
Dumping HWKeys : OK
Signing trustos : OK
Signing LK_A : OK
Signing Seccfg : OK
Signing uboot_a : OK
Signing uboot_b : OK
Signing LK_B : OK
Userdata Original Size : %llu MB
Userdata Final Size : %llu MB
```

### File Paths Used on Device

```
/data/local/tmp/.aegis_ko          # Kernel module
/data/local/tmp/.aegis_assets      # Auxiliary assets
/data/local/tmp/.dfa1              # Temp file
/data/local/tmp/.dfa1i             # Temp file
/data/local/tmp/ko_diag.txt        # Module diagnostics
```

### System APIs Invoked

```
__system_property_set       # Sets debug.aop1.* result properties
__system_property_get       # Reads device properties
vmsplice / splice           # Kernel exploit syscalls
syscall                     # Direct kernel calls
insmod / modprobe           # Kernel module loading
/dev/binder                 # Android IPC
reboot                      # Device reboot capability
```

### Report Format String

```
%s|%s|%s|%s|%s|%llu|%llu|%d|%d
```

Fields: `platform | model | serial | IMEI | chip | userdata_original_MB | userdata_final_MB | result_code | flags`

### Boot-Related Strings

```
splloader / preloader / DFBOOT_MODE / DFBOOT_PATH / UPDATA / AEC1
```

---

## Encrypted Payload

The `.aegis_ko` kernel module is stored encrypted inside the binary's `.rodata` section:

| Property | Value |
|----------|-------|
| **Offset** | `0x28F0` to `0x1A8F0` |
| **Size** | ~96 KB |
| **Entropy** | 7.78 – 7.85 (near-random) |
| **Standard headers** | None found (no AES, RC4, ChaCha, zlib) |
| **Embedded ELF** | None — `\x7fELF` magic not found after offset 0 |
| **Zlib signatures** | 6 found, all failed to decompress |

**Conclusion:** The payload uses a custom encryption algorithm. The module is decrypted at runtime, written to disk, loaded via `insmod`, and immediately deleted.

---

## Supported Chipsets

### MediaTek

| Identifier | Chipset |
|-----------|---------|
| `mt6`, `mt8` | General MediaTek |
| `t606` | Helio G25 |
| `t612` | Helio G35 |
| `t619` | Helio G25 variant |
| `t725` | Helio G85 / G99 |

### Unisoc / Spreadtrum

| Identifier | Platform |
|-----------|----------|
| `sprd`, `unisoc`, `spreadtrum` | General Unisoc |
| `sp98`, `sc98`, `s986` | Spreadtrum SC series |

### Why It's Chip-Specific

1. Kernel exploit offsets are unique per SoC and kernel version
2. Hardware keys are unique per physical chip
3. The `.aegis_ko` module uses chip-specific memory addresses
4. Verifies `ro.mediatek.platform` before executing
5. Exits cleanly on chip mismatch — no crash, no damage

---

## IOCs (Indicators of Compromise)

### File System

| Path | Type |
|------|------|
| `/data/local/tmp/.aegis_ko` | Kernel module (deleted post-use) |
| `/data/local/tmp/.aegis_assets/` | Assets directory (deleted post-use) |
| `/data/local/tmp/.<8_hex>` | Main binary (random name, deleted) |
| `/data/local/tmp/.dfa1*` | Temporary files |
| `/data/local/tmp/aop1_*_diag.txt` | Diagnostic logs |
| `/data/local/tmp/ko_diag.txt` | Module diagnostics |

### System Properties

```
debug.aop1.frp = 0
debug.aop1.paytrigger_after = 0
debug.aop1.unlock = 1
```

### Behavioral

- `vmsplice`/`splice` syscalls from a userspace process in `/data/local/tmp/`
- `insmod` called from `/data/local/tmp/`
- Mass `force-stop` of all third-party packages
- Dot-prefixed files appearing and vanishing in `/data/local/tmp/`
- Rapid read of multiple `ro.*` properties followed by kernel module load

---

## Mitigations

| Attack Stage | Mitigation |
|-------------|------------|
| ADB access | Disable USB debugging in production; enforce ADB host authorization |
| vmsplice/splice | Kernel security patches; monitor pipe subsystem CVEs |
| Module loading | Restrict `CAP_SYS_MODULE`; enforce kernel module signature verification |
| /dev/mem access | `CONFIG_STRICT_DEVMEM=y` in kernel config |
| SELinux bypass | Hardware-backed enforcement via TEE |
| Property manipulation | SELinux policies restricting `debug.*` namespace from shell |
| Partition re-signing | Hardware-fused secure boot keys; anti-rollback counters |

---

## Disclaimer

This analysis was performed for **educational and security research purposes**. No exploit code, kernel modules, or bypass tools are distributed in this repository. The documentation is intended to help security researchers understand real-world Android exploit chains and assist chipset vendors in improving device security.

---

## References

- [Android Security Bulletins](https://source.android.com/docs/security/bulletin)
- [MediaTek Security Advisory](https://corp.mediatek.com/security-bulletin)
- [Linux Kernel — pipe subsystem vulnerabilities](https://cve.mitre.org/)
- [Android Verified Boot (AVB)](https://source.android.com/docs/security/features/verifiedboot)
- [SELinux on Android](https://source.android.com/docs/security/features/selinux)
