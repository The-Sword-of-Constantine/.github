<div align="center">

# **THE SWORD OF CONSTANTINE**
#### `// KERNEL-LEVEL // OFFENSIVE & DEFENSIVE // RESEARCH UNIT //`

</div>


<p>
  <a href="https://github.com/The-Sword-of-Constantine">
    <img src="https://img.shields.io/badge/ORG-The--Sword--of--Constantine-00ff9f?style=for-the-badge&logo=github&logoColor=black" alt="ORG" />
  </a>
  <a href="https://github.com/The-Sword-of-Constantine">
    <img src="https://img.shields.io/badge/FOCUS-Windows%20Kernel%20%7C%20BYOVD%20%7C%20EDR%20Bypass%20%7C%20DLP-ff0055?style=for-the-badge" alt="Focus" />
  </a>
</p>

</div>

---

### `>_` WHO_WE_ARE

We are a collective of researchers and hackers obsessed with the depths of the **Windows Kernel**.  
We don't play on the surface. We dive straight into **Ring-0** — manipulating drivers, physical memory, threads, and OS protection mechanisms.

> **The Sword of Constantine** — Named after the legendary blade. Capable of both cutting through defenses and forging impenetrable walls.

```yaml
[ OFFENSIVE ] : Weaponizing legitimately signed drivers (BYOVD) to bypass DSE / PPL / EDR
[ DEFENSIVE ] : Kernel-mode remote thread interception, process protection & Data Leak Prevention (DLP)
[ RESEARCH  ] : Building reusable kernel synchronization primitives & toolchains from the ground up
```

---

### `>_` CORE_ARSENAL

### `>_` CORE_ARSENAL

| Project | Domain | Architecture & Capabilities | Stack |
| :--- | :---: | :--- | :---: |
| **[UsingBYOVD](https://github.com)** | `Offensive` | Full-featured BYOVD research framework. Privilege escalation, physical memory R/W, PPL control, EDR/AV termination, unsigned driver mapping & LSASS dump. | `C++` |
| **[rmtrd](https://github.com)** | `Defensive` | Kernel-mode detection and prevention of malicious thread creation. Intercepts `CreateRemoteThread` / `ZwCreateThreadEx` injections in real time. | `Rust` |
| **[Stitches](https://github.com)** | `Hybrid` | "Frankenstein" research project — integrates APC early-bird injection, process/thread/object/registry callbacks, MiniFilter & process protection. | `C++` |
| **[ksync](https://github.com)** | `Infra` | Pure Rust wrappers for Windows kernel synchronization primitives (`FastMutex`, `SpinLock`, `Event`, `DPC`, `Timer`, etc.). | `Rust` |
| **[zpacker](https://github.com)** | `Utility` | Lightweight, dependency-free, header-only C++ serialization toolkit engineered for kernel drivers and IOCTL / IPC communication. | `C++` |
| **[DNSBlocker](https://github.com)** | `Network` | Kernel-level DNS traffic filtering and blocking driver built upon Windows Filtering Platform (WFP) Callouts. | `C++` |
| **[Zeus-DLP-System-Demo](https://github.com)** | `Product` | Enterprise Data Loss Prevention (DLP) system demo featuring transparent file encryption, granular access control & screen watermarking. | `Minifilter` |

---

### `>_` PHILOSOPHY

```diff
+ We believe true security comes from absolute mastery of the lowest layers.
+ We publish research so defenders can see the real depth of the attack surface.
+ We speak with code, not PowerPoints.
- We don't sell silver bullets. We forge real weapons and shields.
```

---

<div align="center">

**THE SWORD OF CONSTANTINE**  
`// THE SWORD NEVER SLEEPS // KERNEL NEVER DIES //`

<br>

<sub>⚠️ **DISCLAIMER:** All kernel drivers, PoCs, and security research published by this unit are strictly intended for authorized red-teaming, academic research, and defensive engineering.</sub>

</div>

