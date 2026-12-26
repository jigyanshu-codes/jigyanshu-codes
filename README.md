<p align="center">
  <img src="./assets/header.svg" alt="Jigyanshu Thakur - Hackintosh &amp; Systems Profile" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/jigyanshu-codes"><img src="https://komarev.com/ghpvc/?username=jigyanshu-codes&style=for-the-badge&color=0ea5e9&label=PROFILE+VIEWS" alt="Profile Views" /></a>
  <a href="https://github.com/jigyanshu-codes?tab=followers"><img src="https://img.shields.io/github/followers/jigyanshu-codes?style=for-the-badge&color=22c55e&label=FOLLOWERS" alt="Followers" /></a>
  <a href="https://github.com/jigyanshu-codes?tab=repositories"><img src="https://img.shields.io/github/stars/jigyanshu-codes?style=for-the-badge&color=a855f7&label=TOTAL+STARS" alt="Total Stars" /></a>
  <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh"><img src="https://img.shields.io/badge/macOS-Tahoe%2026.7.4-0d1117?style=for-the-badge&logo=apple&logoColor=white" alt="macOS Tahoe 26.7.4" /></a>
</p>

<p align="center">
  <b>Making unsupported 12th-Gen Alder Lake laptops &amp; MediaTek Wi-Fi/BT cards behave like real Macs.</b><br/>
  <sub>Hardware tester, OpenCore maintainer, and systems tinkerer from India.</sub>
</p>

---

### Daily Driver Rig

<p align="center">
  <img src="./assets/system_info.svg" alt="ASUS Vivobook 15 X1504ZA specs" width="100%" />
</p>

---

### Verified Iris Xe `Metal 4` Progression

<p align="center">
  <img src="./assets/benchmarks.svg" alt="Iris Xe mtlbench progression chart" width="100%" />
</p>

<p align="center">
  <sub>Additional verified wins on <code>XeGfx v0.3.0 + xe-live</code>: <b>16x lower IRQ spin latency</b> (742 µs to 46 µs) · <b>98x fewer alloc misses</b> · <b>~21.9% idle WindowServer CPU</b></sub>
</p>

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh">ASUS-X1504ZA-AlderLake-Hackintosh</a></h3>
      <p>Complete OpenCore <code>1.0.8</code> guide, <code>AMFIAnchor</code> signing toolkit, <code>xegfx-tune.sh</code>, and real benchmarks for <b>macOS Tahoe 26.7.4</b> with Iris Xe <code>Metal 4</code> &amp; <b>AMFI ON</b>.</p>
      <img src="https://img.shields.io/github/stars/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&color=facc15" alt="stars" />
      <img src="https://img.shields.io/github/forks/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&color=38bdf8" alt="forks" />
      <img src="https://img.shields.io/github/license/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&color=22c55e" alt="license" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/jigyanshu-codes/WTLWireless">WTLWireless</a></h3>
      <p>MediaTek MT7902 / MT7921 / MT7922 Wi-Fi driver builds &amp; testing for macOS Tahoe &amp; Sequoia.<br/><sub>Upstream driver by <b>watchthelight</b> (ISC).</sub></p>
      <img src="https://img.shields.io/github/stars/jigyanshu-codes/WTLWireless?style=flat-square&color=facc15" alt="stars" />
      <img src="https://img.shields.io/github/forks/jigyanshu-codes/WTLWireless?style=flat-square&color=38bdf8" alt="forks" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/jigyanshu-codes/SimpleMtkBtFw">SimpleMtkBtFw</a></h3>
      <p>MediaTek MT7902 USB Bluetooth firmware &amp; patcher releases (<code>v1.1.1</code>) verified on macOS Tahoe 26.7.4.<br/><sub>Upstream by <b>laobamac</b> &amp; <b>flxxxxddd</b>.</sub></p>
      <img src="https://img.shields.io/github/downloads/jigyanshu-codes/SimpleMtkBtFw/total?style=flat-square&color=a855f7" alt="downloads" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/jigyanshu-codes/Rustcord">Rustcord</a></h3>
      <p>Lightweight Rust experiments &amp; tooling outside the kernel world.</p>
      <img src="https://img.shields.io/badge/Language-Rust-f97316?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
    </td>
  </tr>
</table>

---

### Currently Building &amp; Testing

| Track | Status | Focus |
| :--- | :---: | :--- |
| **Intel Iris Xe (`XeGfx`)** | `ACTIVE` | Testing `v0.3.0` on Alder Lake `8086:46A8`, profiling `vp_shmem` stalls ([rodgod-rr/XeGfx-intel-drivers#23](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/23)) |
| **MT7902 AWDL / AirDrop** | `PAUSED` | Achieved real `awdl0`/`llw0` &amp; iPhone discovery; paused on `IO80211Family` AB-BA mutex deadlock |
| **OpenCore X1504ZA Guide** | `MAINTAINED` | Keeping docs, `config.plist`, and community issues clean &amp; reproducible |

---

### Stack

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-0d1117?style=for-the-badge&logo=cplusplus&logoColor=38bdf8" alt="C++" />
  <img src="https://img.shields.io/badge/Rust-0d1117?style=for-the-badge&logo=rust&logoColor=f97316" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=facc15" alt="Python" />
  <img src="https://img.shields.io/badge/Shell-0d1117?style=for-the-badge&logo=gnubash&logoColor=4ade80" alt="Shell" />
  <img src="https://img.shields.io/badge/macOS%20IOKit-0d1117?style=for-the-badge&logo=apple&logoColor=e2e8f0" alt="macOS IOKit" />
  <img src="https://img.shields.io/badge/OpenCore-0d1117?style=for-the-badge&logo=hackthebox&logoColor=a855f7" alt="OpenCore" />
</p>

<p align="center">
  <sub>Need help with an ASUS Vivobook / Alder Lake Hackintosh? Open an issue on <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/issues">ASUS-X1504ZA-AlderLake-Hackintosh</a> with your <code>config.plist</code> and verbose log.</sub>
</p>
