```text
     ██╗██╗ ██████╗██╗   ██╗ █████╗ ███╗   ██╗███████╗██╗  ██╗██╗   ██╗
     ██║██║██╔════╝╚██╗ ██╔╝██╔══██╗████╗  ██║██╔════╝██║  ██║██║   ██║
     ██║██║██║  ███╗╚████╔╝ ███████║██╔██╗ ██║███████╗███████║██║   ██║
██   ██║██║██║   ██║ ╚██╔╝  ██╔══██║██║╚██╗██║╚════██║██╔══██║██║   ██║
╚█████╔╝██║╚██████╔╝  ██║   ██║  ██║██║ ╚████║███████║██║  ██║╚██████╔╝
 ╚════╝ ╚═╝ ╚═════╝   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝ ╚═════╝
```

### Jigyanshu Thakur (`jigyanshu-codes`)

Hackintosh builder, macOS driver tester & systems tinkerer from India.  
Making unsupported 12th-Gen Alder Lake laptops and MediaTek Wi-Fi/BT cards behave like real Macs.

![Profile Views](https://komarev.com/ghpvc/?username=jigyanshu-codes&style=flat-square&color=58a6ff&label=VIEWS)
![Followers](https://img.shields.io/github/followers/jigyanshu-codes?style=flat-square&color=2ea043&label=FOLLOWERS)
![Stars](https://img.shields.io/github/stars/jigyanshu-codes?style=flat-square&color=d29922&label=STARS)
![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.7.4-0d1117?style=flat-square&logo=apple&logoColor=white)

---

### Featured Repositories

| Repository | What It Is |
| :--- | :--- |
| **[ASUS-X1504ZA-AlderLake-Hackintosh](https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh)** | Complete OpenCore `1.0.8` guide, `AMFIAnchor` signing scripts, `xegfx-tune.sh`, and `mtlbench` benchmarks for ASUS Vivobook 15 (`X1504ZA`, i5-1235U) on **macOS Tahoe `26.7.4`** with **Iris Xe `Metal 4`** & **AMFI ON**. |
| **[WTLWireless](https://github.com/jigyanshu-codes/WTLWireless)** | Mirror/builds of MediaTek MT7902, MT7921, MT7922 Wi-Fi driver for macOS Tahoe & Sequoia (upstream: `watchthelight`). |
| **[SimpleMtkBtFw](https://github.com/jigyanshu-codes/SimpleMtkBtFw)** | MediaTek MT7902 USB Bluetooth firmware & patcher releases (`v1.1.1`) verified on macOS Tahoe (upstream: `laobamac` / `flxxxxddd`). |
| **[Rustcord](https://github.com/jigyanshu-codes/Rustcord)** | Rust experiments & tooling. |

---

### Current Daily Driver

```yaml
Laptop:    ASUS Vivobook 15 (X1504ZA) | Dual Boot: macOS Tahoe 26.7.4 + Windows 11
CPU:       Intel Core i5-1235U (2 P-Cores + 8 E-Cores) | IntelHybridCores 0.5.1 (15W/28W)
GPU:       Intel Iris Xe (8086:46A8) | 15360 MB VRAM | Native Metal 4 (XeGfx v0.3.0)
Security:  AMFI ON via AMFIAnchor 0.1.2 (full macOS 26 TCC / mic support)
Wireless:  MediaTek MT7902 (Wi-Fi: WTLWireless 0.15.0 | BT: SimpleMtkBtFw 1.1.1)
RAM / SSD: 20 GB DDR4 3200 MHz | 512 GB Samsung PM9B1 NVMe (TRIM enabled)
Boot:      OpenCore 1.0.8 | Custom 10-port USB map | Realtek ALC256 (SimpleHDA)
```

---

### Toolbox

![C++](https://img.shields.io/badge/C%2B%2B-0d1117?style=flat-square&logo=cplusplus&logoColor=00599C)
![Rust](https://img.shields.io/badge/Rust-0d1117?style=flat-square&logo=rust&logoColor=orange)
![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=3776AB)
![Shell](https://img.shields.io/badge/Shell-0d1117?style=flat-square&logo=gnubash&logoColor=4EAA25)
![macOS](https://img.shields.io/badge/macOS%20IOKit-0d1117?style=flat-square&logo=apple&logoColor=white)
![OpenCore](https://img.shields.io/badge/OpenCore-0d1117?style=flat-square&logo=hackthebox&logoColor=2ea043)
![Git](https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=F05032)

---

### GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=jigyanshu-codes&show_icons=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jigyanshu-codes&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=58a6ff" alt="Top Languages" />
</p>

---

### Currently Exploring

- Helping test & debug **Intel Iris Xe `Metal 4`** (`XeGfx`) on Alder Lake (`8086:46A8`)
- Experimenting with **MT7902 AWDL / AirDrop** on macOS Tahoe (paused on `IO80211Family` mutex deadlock)
- Writing clean, reproducible OpenCore guides so others don't repeat the same panics

> *Need help with an ASUS Vivobook / Alder Lake Hackintosh? Open an issue on [ASUS-X1504ZA-AlderLake-Hackintosh](https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/issues) with your `config.plist` and verbose log.*
