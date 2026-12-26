### Jigyanshu Thakur

India · Hackintosh tooling, macOS driver testing, and systems tinkering.

Mostly documenting and testing **12th-Gen Alder Lake** (`i5-1235U`, Iris Xe `8086:46A8`) and **MediaTek MT7902** (`14C3:7902`) on **macOS Tahoe `26.7.4`**.

---

#### Projects

- **[ASUS-X1504ZA-AlderLake-Hackintosh](https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh)**  
  OpenCore `1.0.8` guide, `AMFIAnchor` local signing scripts, `xegfx-tune.sh`, and `mtlbench` results for the ASUS Vivobook 15 (`X1504ZA`) running macOS Tahoe `26.7.4` with Iris Xe `Metal 4` and AMFI enabled.
- **[WTLWireless](https://github.com/jigyanshu-codes/WTLWireless)**  
  MediaTek MT7902 / MT7921 / MT7922 Wi-Fi driver builds and testing for macOS Tahoe and Sequoia (upstream: `watchthelight`).
- **[SimpleMtkBtFw](https://github.com/jigyanshu-codes/SimpleMtkBtFw)**  
  MediaTek MT7902 USB Bluetooth firmware and patcher releases (`v1.1.1`) tested on macOS Tahoe `26.7.4` (upstream: `laobamac`, `flxxxxddd`).
- **[Rustcord](https://github.com/jigyanshu-codes/Rustcord)**  
  Rust experiments.

---

#### Machine

```text
model     ASUS Vivobook 15 (X1504ZA)
os        macOS Tahoe 26.7.4 (25G429) / Windows 11
cpu       Intel Core i5-1235U (2P + 8E), IntelHybridCores 0.5.1
gpu       Intel Iris Xe (8086:46A8), XeGfx v0.3.0, Metal 4, 15360 MB
amfi      on (AMFIAnchor 0.1.2)
wireless  MediaTek MT7902 (WTLWireless 0.15.0 + SimpleMtkBtFw 1.1.1)
memory    20 GB DDR4 3200 MHz
storage   512 GB Samsung PM9B1 NVMe (-nvmefoff, TRIM on)
boot      OpenCore 1.0.8
```

---

#### Notes & Active Work

- **Iris Xe (`8086:46A8`):** Testing `XeGfx v0.3.0` on Alder Lake and tracking `vp_shmem` allocation stalls in [rodgod-rr/XeGfx-intel-drivers#23](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/23). Benchmarks live in the [X1504ZA README](https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh#verified-benchmarks-mtlbench-progression).
- **MT7902 AWDL / AirDrop:** Reached `awdl0`/`llw0` bring-up and iPhone discovery in AirDrop; currently paused on an AB-BA mutex deadlock inside `IO80211Family`.

---

<sub>For X1504ZA or Alder Lake issues, open a ticket on [ASUS-X1504ZA-AlderLake-Hackintosh](https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/issues) with your `config.plist` and verbose log.</sub>
