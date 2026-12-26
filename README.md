<a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh">
  <img src="./assets/hero.svg" alt="Jigyanshu Thakur - Intel Alder Lake-U CAD floorplan schematic" width="100%" />
</a>

<br/>

#### Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh"><strong>ASUS-X1504ZA-AlderLake-Hackintosh</strong></a><br/>
      <sub>OpenCore <code>1.0.8</code> guide, <code>AMFIAnchor</code> signing scripts, <code>xegfx-tune.sh</code>, and verified benchmarks for macOS Tahoe <code>26.7.4</code> with Iris Xe <code>Metal 4</code> and AMFI enabled.</sub><br/><br/>
      <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/stargazers"><img src="https://img.shields.io/github/stars/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&labelColor=19191b&color=d49a6a&label=stars" alt="stars" /></a>
      <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/network/members"><img src="https://img.shields.io/github/forks/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&labelColor=19191b&color=46464a&label=forks" alt="forks" /></a>
      <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/blob/main/LICENSE"><img src="https://img.shields.io/github/license/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&labelColor=19191b&color=46464a&label=license" alt="license" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/WTLWireless"><strong>WTLWireless</strong></a><br/>
      <sub>MediaTek MT7902, MT7921, and MT7922 Wi-Fi driver builds and testing for macOS Tahoe and Sequoia. Upstream driver by <code>watchthelight</code> (ISC).</sub><br/><br/>
      <a href="https://github.com/jigyanshu-codes/WTLWireless/stargazers"><img src="https://img.shields.io/github/stars/jigyanshu-codes/WTLWireless?style=flat-square&labelColor=19191b&color=d49a6a&label=stars" alt="stars" /></a>
      <a href="https://github.com/jigyanshu-codes/WTLWireless/network/members"><img src="https://img.shields.io/github/forks/jigyanshu-codes/WTLWireless?style=flat-square&labelColor=19191b&color=46464a&label=forks" alt="forks" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/SimpleMtkBtFw"><strong>SimpleMtkBtFw</strong></a><br/>
      <sub>MediaTek MT7902 USB Bluetooth firmware and patcher releases (<code>v1.1.1</code>) verified on macOS Tahoe <code>26.7.4</code>. Upstream by <code>laobamac</code> and <code>flxxxxddd</code>.</sub><br/><br/>
      <a href="https://github.com/jigyanshu-codes/SimpleMtkBtFw/releases"><img src="https://img.shields.io/github/downloads/jigyanshu-codes/SimpleMtkBtFw/total?style=flat-square&labelColor=19191b&color=46464a&label=downloads" alt="downloads" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/Rustcord"><strong>Rustcord</strong></a><br/>
      <sub>Rust experiments and side tooling outside the kernel stack.</sub><br/><br/>
      <a href="https://github.com/jigyanshu-codes/Rustcord"><img src="https://img.shields.io/badge/lang-Rust-46464a?style=flat-square&labelColor=19191b" alt="Rust" /></a>
    </td>
  </tr>
</table>

---

#### Daily Driver &amp; Driver Stack

Everything below is real selectable text and links straight to the source repository or release.

| # | Subsystem | Hardware / Build | Active Driver / Kext |
| :--- | :--- | :--- | :--- |
| `01` | Operating system | macOS Tahoe `26.7.4` (`25G429`) · Windows 11 dual boot | [OpenCore `1.0.8`](https://github.com/acidanthera/OpenCorePkg) |
| `02` | Processor | Intel Core `i5-1235U` (`2P + 8E`, `hw.logicalcpu: 10`) | [`IntelHybridCores 0.5.1`](https://github.com/rodgod-rr/XeGfx-intel-drivers) (`mode 4`, `15 W / 28 W`) |
| `03` | Graphics | Intel Iris Xe (`8086:46A8`), `15360 MB`, native `Metal 4` | [`XeGfx v0.3.0`](https://github.com/rodgod-rr/XeGfx-intel-drivers) + [`XeGfxWebKit 1.0.0`](https://github.com/rodgod-rr/XeGfx-intel-drivers) |
| `04` | Security / TCC | AMFI enabled (`mic`, camera, screen prompts working) | [`AMFIAnchor 0.1.2`](https://github.com/b00t0x/AMFIAnchor) + [`AMFIPass 1.4.1`](https://github.com/dortania/OpenCore-Legacy-Patcher) |
| `05` | Wi-Fi | MediaTek MT7902 PCIe (`14C3:7902`) | [`WTLWireless 0.15.0`](https://github.com/jigyanshu-codes/WTLWireless) (`WTLWirelessNative`) |
| `06` | Bluetooth | MediaTek MT7902 USB (`13D3:3579`) | [`SimpleMtkBtFw v1.1.1`](https://github.com/jigyanshu-codes/SimpleMtkBtFw/releases/tag/v1.1.1) + [`BlueToolFixup`](https://github.com/acidanthera/BrcmPatchRAM) |
| `07` | Audio &amp; Input | Realtek `ALC256` · `ASUP1200` I2C trackpad · 10 USB | [`SimpleHDA`](https://github.com/laobamac/SimpleHDA) (`alcid=41`) · [`VoodooI2C`](https://github.com/VoodooI2C/VoodooI2C) · [`UTBMap`](https://github.com/USBToolBox/kext) |
| `08` | Smoothness &amp; NVMe | 20 GB DDR4-3200 · 512 GB Samsung PM9B1 (`TRIM: Yes`) | [`CASyncFix 0.9.0`](https://github.com/trungkiengrxer/CASyncFix) · [`SharedCacheWire 0.1.1`](https://github.com/trungkiengrxer/SharedCacheWire) · [`NVMeFix`](https://github.com/acidanthera/NVMeFix) |

**Boot chain:** [`OpenCore 1.0.8`](https://github.com/acidanthera/OpenCorePkg) → [`Lilu`](https://github.com/acidanthera/Lilu) → [`CASyncFix 0.9.0`](https://github.com/trungkiengrxer/CASyncFix) → [`AMFIAnchor 0.1.2`](https://github.com/b00t0x/AMFIAnchor) → [`XeGfx v0.3.0`](https://github.com/rodgod-rr/XeGfx-intel-drivers) → [`IntelHybridCores 0.5.1`](https://github.com/rodgod-rr/XeGfx-intel-drivers) → [`SharedCacheWire 0.1.1`](https://github.com/trungkiengrxer/SharedCacheWire)

---

#### Verified Iris Xe Benchmarks

<a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh#verified-benchmarks-mtlbench-progression">
  <img src="./assets/bench.svg" alt="Iris Xe mtlbench latency comparison" width="100%" />
</a>

<details>
<summary><strong>Inspect full <code>mtlbench</code> table (<code>v0.1.4</code> to <code>v0.3.0 + xe-live</code>)</strong></summary>

<br/>

| Configuration | `draw` avg | `blit` avg | `clear` avg | `eb lookup` | `eb submit` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `XeGfx v0.1.4` (defaults) | `6.72 ms` | N/A | N/A | N/A | N/A |
| `XeGfx v0.1.6` (`1200 MHz`, `512 MB` pool) | `4.09 ms` | `2.95 ms` | `11.22 ms` | `293 us` | `72 us` |
| `XeGfx v0.2.1-2` + `IHC 0.5.1` (`mode 2`) | `3.24 ms` | `2.99 ms` | `4.22 ms` | `208 us` | `58 us` |
| `XeGfx v0.3.0` + `IHC 0.5.1` (`28 W`, `mode 4`) | `3.71 ms` | `1.67 ms` | `5.75 ms` | N/A | N/A |
| **`XeGfx v0.3.0 + xe-live`** (`28 W`, `mode 4`) | **`3.04 ms`** | **`1.61 ms`** | **`2.44 ms`** | **`106 us`** | **`84 us`** |

</details>

<details>
<summary><strong>Copy active <code>boot-args</code> &amp; <code>xegfx-tune.sh</code> values</strong></summary>

<br/>

```text
-vi2c-force-polling revpatch=sbvmm,cpuname -amfipassbeta TSC_sync_margin=0 -cputsclock -btlfxboardid -btlfxallowanyaddr -smbtcompatoff alcid=41 -nvmefoff mtk7902=1 mtkfe=native mtknativeif=1 -xegfxteste xegfxboot=1 -v debug=0x100 keepsyms=1
```

```bash
# Locked tuning (scripts live in ASUS-X1504ZA-AlderLake-Hackintosh/Utilities/amfianchor/)
sudo sysctl -w debug.xegfx_freq_min=1200
sudo sysctl -w debug.xegfx_vm_pool=512
sudo sysctl -w debug.hc_pl1=15,28
sudo sysctl -w debug.hc_mode=4
sudo sysctl -w debug.hc_boost=0
```

</details>

<details>
<summary><strong>Copy <code>XeGfx</code> dual boot-guard reset command</strong></summary>

<br/>

If a fast reboot (< 2 min) or crash drops Iris Xe into unaccelerated fallback (`debug.xegfx_stage: 0`):

```bash
sudo nvram -d xegfx-boot-starts && sudo nvram -d 7C436110-AB2A-4BBB-A880-FE41995C9F82:xeintelfb-starts
```

</details>

---

#### Active Lab

| Track | State | Notes |
| :--- | :--- | :--- |
| **Iris Xe (`8086:46A8`)** | Testing | Profiling `vp_shmem` allocation stalls and full-machine freezes on `XeGfx v0.3.0` ([rodgod-rr/XeGfx-intel-drivers#23](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/23)). |
| **MT7902 AWDL / AirDrop** | Paused | See breakdown below. |
| **X1504ZA Guide** | Maintained | Open issues &amp; hardware reports welcome on [ASUS-X1504ZA-AlderLake-Hackintosh/issues](https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/issues). |

<details>
<summary><strong>Expand MT7902 AWDL / AirDrop lab notes</strong></summary>

<br/>

- **Reached:** `awdl0` / `llw0` creation, `0` MCU coredump crashes (`0xf0`), real Apple channel `149` AWDL RX/sync (`533/541` hits), and **iPhone appearing in Finder AirDrop**.
- **Blocked by:** AB-BA kernel mutex deadlock inside Apple `IO80211Family` captured in `configd-2026-12-25-223922.ips` (triggers `configd` watchdog timeout).
- **Current state:** Daily setup runs clean `WTLWireless 0.15.0` without `mtkawdl=1`.

</details>

---

#### Proof Screenshots (click to open full resolution)

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/blob/main/Screenshots/02_Graphics_Metal4.jpg">
        <img src="https://raw.githubusercontent.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/main/Screenshots/02_Graphics_Metal4.jpg" alt="System Information showing Intel Iris Xe Metal 4 and 15360 MB VRAM" />
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/blob/main/Screenshots/05_TMOG_GPU_Utilization.jpg">
        <img src="https://raw.githubusercontent.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/main/Screenshots/05_TMOG_GPU_Utilization.jpg" alt="TMOG showing live GPU utilization on NMXAccel" />
      </a>
    </td>
  </tr>
</table>
