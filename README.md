<p align="center">
  <img src="./assets/hero.svg" alt="Jigyanshu Thakur - Intel Alder Lake Hackintosh schematic" width="100%" />
</p>

<p align="center">
  <img src="./assets/system_strip.svg" alt="ASUS Vivobook 15 X1504ZA specification plate" width="100%" />
</p>

<p align="center">
  <img src="./assets/bench.svg" alt="Iris Xe mtlbench latency comparison" width="100%" />
</p>

<p align="center">
  <img src="./assets/stack_flow.svg" alt="OpenCore boot and driver stack" width="100%" />
</p>

---

#### Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh"><strong>ASUS-X1504ZA-AlderLake-Hackintosh</strong></a><br/>
      <sub>OpenCore <code>1.0.8</code> guide, <code>AMFIAnchor</code> local signing scripts, <code>xegfx-tune.sh</code>, and verified <code>mtlbench</code> results for macOS Tahoe <code>26.7.4</code> with Iris Xe <code>Metal 4</code> and AMFI enabled.</sub><br/><br/>
      <img src="https://img.shields.io/github/stars/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&labelColor=19191b&color=d49a6a&label=stars" alt="stars" />
      <img src="https://img.shields.io/github/forks/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&labelColor=19191b&color=46464a&label=forks" alt="forks" />
      <img src="https://img.shields.io/github/license/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh?style=flat-square&labelColor=19191b&color=46464a&label=license" alt="license" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/WTLWireless"><strong>WTLWireless</strong></a><br/>
      <sub>MediaTek MT7902, MT7921, and MT7922 Wi-Fi driver builds and testing for macOS Tahoe and Sequoia. Upstream driver by <code>watchthelight</code> (ISC).</sub><br/><br/>
      <img src="https://img.shields.io/github/stars/jigyanshu-codes/WTLWireless?style=flat-square&labelColor=19191b&color=d49a6a&label=stars" alt="stars" />
      <img src="https://img.shields.io/github/forks/jigyanshu-codes/WTLWireless?style=flat-square&labelColor=19191b&color=46464a&label=forks" alt="forks" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/SimpleMtkBtFw"><strong>SimpleMtkBtFw</strong></a><br/>
      <sub>MediaTek MT7902 USB Bluetooth firmware and patcher releases (<code>v1.1.1</code>) verified on macOS Tahoe <code>26.7.4</code>. Upstream by <code>laobamac</code> and <code>flxxxxddd</code>.</sub><br/><br/>
      <img src="https://img.shields.io/github/downloads/jigyanshu-codes/SimpleMtkBtFw/total?style=flat-square&labelColor=19191b&color=46464a&label=downloads" alt="downloads" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jigyanshu-codes/Rustcord"><strong>Rustcord</strong></a><br/>
      <sub>Rust experiments and side tooling outside the kernel stack.</sub><br/><br/>
      <img src="https://img.shields.io/badge/lang-Rust-46464a?style=flat-square&labelColor=19191b" alt="Rust" />
    </td>
  </tr>
</table>

---

#### Active Lab

| Track | State | Notes |
| :--- | :--- | :--- |
| **Iris Xe (`8086:46A8`)** | Testing | Profiling `vp_shmem` allocation stalls and full-machine freezes on `XeGfx v0.3.0` ([rodgod-rr/XeGfx-intel-drivers#23](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/23)). |
| **MT7902 AWDL / AirDrop** | Paused | Achieved `awdl0`/`llw0` bring-up and iPhone discovery in Finder; paused on an AB-BA mutex deadlock inside `IO80211Family`. |
| **X1504ZA Documentation** | Maintained | Keeping `config.plist`, MT7902 `boot-args`, and Recovery notes accurate from community issues. |

---

#### Screenshots (macOS Tahoe `26.7.4`)

<table>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/main/Screenshots/02_Graphics_Metal4.jpg" alt="System Information showing Intel Iris Xe Metal 4 and 15360 MB VRAM" />
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/main/Screenshots/05_TMOG_GPU_Utilization.jpg" alt="TMOG showing live GPU utilization on NMXAccel" />
    </td>
  </tr>
</table>

<sub>For X1504ZA or Alder Lake issues, open a ticket on <a href="https://github.com/jigyanshu-codes/ASUS-X1504ZA-AlderLake-Hackintosh/issues">ASUS-X1504ZA-AlderLake-Hackintosh</a> with your <code>config.plist</code> and verbose log.</sub>
