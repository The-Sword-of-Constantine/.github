<div align="center">

<table>
  <tr>
    <td width="190" valign="middle" align="center">
      <img src="../pics/image-circle.png" alt="The Sword of Constantine" width="170" height="170" />
    </td>
    <td valign="middle">
      <h1><code>[ THE SWORD OF CONSTANTINE ]</code></h1>
      <h3><code>╔═ WINDOWS KERNEL RESEARCH UNIT ═╗</code></h3>
      <p><code>OFFENSE // DEFENSE // LOW-LEVEL SYSTEMS</code></p>
    </td>
  </tr>
</table>

<br>

</div>

<p align="center">
  <a href="https://github.com/The-Sword-of-Constantine">
    <img src="https://img.shields.io/badge/ORG-The--Sword--of--Constantine-00ff9f?style=for-the-badge&logo=github&logoColor=black" alt="Organization" />
  </a>
  <a href="https://github.com/The-Sword-of-Constantine">
    <img src="https://img.shields.io/badge/FOCUS-KERNEL%20SECURITY-ff0055?style=for-the-badge&logo=matrix&logoColor=white" alt="Research focus" />
  </a>
  <a href="https://github.com/The-Sword-of-Constantine?tab=repositories">
    <img src="https://img.shields.io/badge/STATUS-RESEARCHING-00d9ff?style=for-the-badge&logo=probot&logoColor=black" alt="Research status" />
  </a>
</p>

---

### `>_ IDENTITY / WHO WE ARE`

```text
┌─[ identity ]
│  organization  :: The Sword of Constantine
│  domain        :: Windows kernel security
│  operations    :: offensive research + defensive engineering
│  clearance     :: authorized environments only
└────────────────────────────────────────────────────
```

**The Sword of Constantine** investigates low-level systems and operating-system security boundaries. Our work spans kernel drivers, memory protection, process and thread isolation, network filtering, and data-loss prevention.

```yaml
[ OFFENSIVE ] : Windows kernel, driver, BYOVD, and security-research experiments
[ DEFENSIVE ] : Kernel-mode detection, process protection, network filtering, and DLP
[ RESEARCH  ] : Reusable kernel primitives, serialization, and security toolchains
```

---

### `>_ LOADED MODULES / CORE PROJECTS`

```text
[01] BYOVD ........... attack-surface research
[02] RMTD/RUST ........ kernel telemetry and protection
[03] CALLBACKS ........ process and object monitoring
[04] KSYNC ........... kernel synchronization primitives
[05] ZPACKER .......... serialization and IPC
[06] DNS/WFP .......... kernel network filtering
[07] ZEUS/DLP ........ data protection and access control
```

| Project | Domain | Architecture & Capabilities | Stack |
| :--- | :---: | :--- | :---: |
| **[UsingBYOVD](https://github.com/The-Sword-of-Constantine/UsingBYOVD)** | `Offensive` | C++ BYOVD security-research framework for studying Windows kernel and privilege-related attack surfaces. | `C++` |
| **[rmtrd](https://github.com/The-Sword-of-Constantine/rmtrd)** | `Defensive` | Kernel-mode research for detecting and preventing suspicious remote-thread creation. | `Rust` |
| **[Stitches](https://github.com/The-Sword-of-Constantine/Stitches)** | `Hybrid` | Kernel-security research project combining process, thread, object, and registry callbacks with MiniFilter and protection mechanisms. | `C++` |
| **[ksync](https://github.com/The-Sword-of-Constantine/ksync)** | `Infrastructure` | Rust wrappers for Windows kernel synchronization primitives such as mutexes, spin locks, events, DPCs, and timers. | `Rust` |
| **[zpacker](https://github.com/The-Sword-of-Constantine/zpacker)** | `Utility` | Dependency-free, header-only C++ serialization toolkit designed for kernel drivers and IOCTL/IPC communication. | `C++` |
| **[DNSBlocker](https://github.com/The-Sword-of-Constantine/DNSBlocker)** | `Network` | Kernel-level DNS filtering and blocking research based on Windows Filtering Platform callouts. | `C++` |
| **[Zeus-DLP-System-Demo](https://github.com/The-Sword-of-Constantine/Zeus-DLP-System-Demo)** | `Product` | Demonstration of a Data Loss Prevention system with file protection, access control, encryption concepts, and screen watermarking. | `C++` / `Minifilter` |

---

### `>_ SYSTEM PRINCIPLES`

```diff
+ We believe true security comes from absolute mastery of the lowest layers.
+ We publish research so defenders can see the real depth of the attack surface.
+ We speak with code, not PowerPoints.
+ We favor reproducible, well-documented, and responsibly disclosed research.
+ We are the ones who need the light, even as we bring it to others.
+ We need dreams, even when they seem out of reach for now.
```

---

<div align="center">

**THE SWORD OF CONSTANTINE**

`// OFFENSE FOR UNDERSTANDING // DEFENSE FOR RESILIENCE //`

<br>

<sub>⚠️ <strong>Disclaimer:</strong> Kernel drivers, proof-of-concepts, and security research published by this organization are intended only for authorized testing, academic research, and defensive engineering.</sub>

</div>
