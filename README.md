<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=transparent&height=115&section=header&text=FLURIN%20MATTEO&fontSize=58&fontColor=ffffff&fontAlignY=58" width="100%"/>
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=16&duration=1&pause=999999&color=38BDF8&center=true&vCenter=true&multiline=false&width=880&height=32&lines=LOW-LEVEL+SYSTEMS+%2F%2F+REVERSE+ENGINEERING+%2F%2F+ZERMATT%2C+CH" alt="Subtitle" />
  </a>
  <br/>
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=17&duration=2300&pause=600&color=10B981&center=true&vCenter=true&multiline=false&width=880&height=38&lines=%5Broot%40zermatt-node%5D%23+.%2Fwhoami+--verbose;Gr%C3%BCezi!+20yo+Systems+Hacker+%26+CS+Undergrad+%40+HES-SO+Valais+%F0%9F%87%A8%F0%9F%87%AD;Writing+zero-copy+Rust%2C+eBPF%2FXDP+filters+%26+CUDA+kernels+%E2%9A%A1;Reversing+ELFs+in+Ghidra+by+night+%7C+Freeriding+Zermatt+by+day+%F0%9F%8F%94%EF%B8%8F" alt="Typing SVG" />
  </a>
</div>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=FlurinMatteo&label=PROFILE+VIEWS&color=0284c7&style=for-the-badge" />
  <img src="https://img.shields.io/badge/LOC-Zermatt_%2F_Sierre_CH-0f172a?style=for-the-badge&logo=alpinelinux&logoColor=38bdf8" />
  <img src="https://img.shields.io/badge/UNI-HES--SO_Valais_(BSc_CS)-1e293b?style=for-the-badge&logo=academia&logoColor=38bdf8" />
  <img src="https://img.shields.io/badge/PGP-0x9F4B2C8E-0f172a?style=for-the-badge&logo=gnuprivacyguard&logoColor=10b981" />
</p>

<br/>

<div align="center">

### `0x01` // SYSTEM TELEMETRY & LIVE KERNEL HUD

<table align="center">
  <tr>
    <td width="58%" valign="top">
<pre>
flurin@matterhorn-workstation
─────────────────────────────
OS:          Arch Linux x86_64 (6.11-zen) + NixOS
WM / Shell:  Hyprland (Wayland) • zsh + tmux + Neovim
Education:   BSc Computer Science @ HES-SO Valais
Coordinates: 46.0207° N, 7.7491° E — Zermatt (1,620m)
Languages:   Walliserdeutsch • Deutsch • EN • FR
Focus:       Kernel Dev, eBPF/XDP, Rust, RevEng
Hardware:    ThinkPad X1 Carbon + Ryzen 9 / RTX 4090
</pre>
    </td>
    <td width="42%" valign="top">
<pre>
[KERNEL TELEMETRY // AS13030]
─────────────────────────────
● Uplink:   Init7 10Gbps Fiber
● Tunnel:   WireGuard (1.2ms RTT)
● XDP Drop: 14.8 Mpps line-rate
● Storage:  io_uring NVMe RAID0
● Compiler: rustc 1.84 / clang 19
● Status:   ROOT [Zermatt Node]
</pre>
    </td>
  </tr>
</table>

</div>

---

<div align="center">

### `0x02` // TECHNICAL ARSENAL & LOW-LEVEL STACK

<img src="https://skillicons.dev/icons?i=rust,cpp,c,go,py,ts,bash,lua,linux,arch,nix,docker,kubernetes,postgres,redis,neovim,git,prometheus&perline=9&theme=dark" />

<br/><br/>

<table align="center">
  <tr>
    <th width="24%">Layer</th>
    <th width="46%">Core Technologies & Protocols</th>
    <th width="30%">Specialization</th>
  </tr>
  <tr>
    <td><b>⚡ Systems & Kernel</b></td>
    <td><code>Rust</code> · <code>C++20</code> · <code>C11</code> · <code>x86_64/ARM64 ASM</code> · <code>eBPF</code> · <code>io_uring</code></td>
    <td>Lock-free concurrency, custom allocators, Linux kernel modules</td>
  </tr>
  <tr>
    <td><b>🛡️ Security & RevEng</b></td>
    <td><code>Ghidra</code> · <code>GDB/pwndbg</code> · <code>Radare2</code> · <code>WireGuard</code> · <code>LLVM</code></td>
    <td>Binary exploitation, fuzzing (AFL++), network packet inspection</td>
  </tr>
  <tr>
    <td><b>🌐 Distributed & Edge</b></td>
    <td><code>Go</code> · <code>gRPC</code> · <code>Protobuf</code> · <code>Raft</code> · <code>MQTT</code> · <code>LoRaWAN</code></td>
    <td>Sub-ms telemetry pipelines, consensus engines, mesh networks</td>
  </tr>
  <tr>
    <td><b>🚀 Compute & Infra</b></td>
    <td><code>CUDA</code> · <code>Nix Flakes</code> · <code>Kubernetes</code> · <code>Docker</code> · <code>Terraform</code></td>
    <td>GPU point-cloud acceleration, declarative reproducible clusters</td>
  </tr>
</table>

</div>

---

<div align="center">

### `0x03` // FLAGSHIP ENGINEERING & RESEARCH PROJECTS

</div>

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <h3>🏔️ <a href="https://github.com/FlurinMatteo/matterhorn-lidar-slam">matterhorn-lidar-slam</a></h3>
      <p><code>C++20</code> <code>CUDA</code> <code>ROS2</code> <code>Eigen3</code></p>
      <p>Real-time 3D LiDAR-Inertial Odometry & SLAM engine built for autonomous search-and-rescue UAVs operating in zero-visibility alpine whiteouts around Zermatt.</p>
      <ul>
        <li>Custom CUDA voxel-grid downsampling running at <b>120 FPS</b> on Jetson Orin</li>
        <li>🏆 <b>1st Place</b> — <i>Valais Alpine Robotics & Tech Hackathon</i></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🚆 <a href="https://github.com/FlurinMatteo/mgb-sbb-transit-engine">mgb-sbb-transit-engine</a></h3>
      <p><code>Rust</code> <code>Tokio</code> <code>Protobuf</code> <code>gRPC</code></p>
      <p>Zero-allocation GTFS-RT rail telemetry ingestion daemon & delay prediction engine for the Matterhorn Gotthard Bahn (Visp–Zermatt) and SBB network.</p>
      <ul>
        <li>Processes <b>48,000+ protobuf events/sec</b> with &lt;1.4ms p99 latency</li>
        <li>Built to never miss my 07:14 morning lecture train to Sierre</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ <a href="https://github.com/FlurinMatteo/zero-copy-kv-store">zero-copy-kv-store</a></h3>
      <p><code>Rust</code> <code>io_uring</code> <code>Raft</code> <code>SIMD</code></p>
      <p>Distributed, crash-safe LSM-tree storage engine written from scratch using Linux <code>io_uring</code> async syscalls and SIMD-accelerated Bloom filters.</p>
      <ul>
        <li><b>1.2M ops/sec</b> sustained write throughput on NVMe RAID</li>
        <li>Built as an honors project for Operating Systems & Storage</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧬 <a href="https://github.com/FlurinMatteo/ebpf-net-sentinel">ebpf-net-sentinel</a></h3>
      <p><code>C</code> <code>eBPF / XDP</code> <code>Rust (Aya)</code> <code>Prometheus</code></p>
      <p>Kernel-space XDP packet filter and DDoS mitigation firewall capable of dropping malformed TCP/UDP floods directly at the NIC driver level.</p>
      <ul>
        <li>Line-rate packet inspection at <b>14.8 Mpps</b> before sk_buff allocation</li>
        <li>Live terminal TUI dashboard built with <code>ratatui</code></li>
      </ul>
    </td>
  </tr>
</table>

---

<div align="center">

### `0x04` // ALPINE HOMELAB & INFRASTRUCTURE TOPOLOGY

*Self-hosted bare-metal cluster out of Zermatt over symmetric Swiss fiber (`10 Gbps Init7`), peered via WireGuard mesh to Sierre:*

<table align="center">
  <tr>
    <td>
<pre>
                       [ Init7 10G Fiber (AS13030) ]
                                     │
                        ┌────────────▼────────────┐
                        │  OPNsense + eBPF XDP    │  &lt;-- WireGuard Mesh (10.88.0.0/24)
                        └────────────┬────────────┘
             ┌───────────────────────┼───────────────────────┐
             ▼                       ▼                       ▼
  ┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐
  │   node-01 (gpu)     │ │   node-02 (k3s)     │ │   edge-lora-gw      │
  │ Ryzen 9 7950X       │ │ Intel Xeon E-2388G  │ │ Raspberry Pi 5 +    │
  │ RTX 4090 24GB       │ │ 128GB ECC / 8TB ZFS │ │ SX1302 LoRaWAN      │
  │ CUDA / LLM / SLAM   │ │ GitLab / Prometheus │ │ Mattertal Weather   │
  └─────────────────────┘ └─────────────────────┘ └─────────────────────┘
</pre>
    </td>
  </tr>
</table>

</div>

---

<div align="center">

### `0x05` // SECURITY, CTFs & OPEN SOURCE

</div>

* 🚩 **CTF Player (`SwissCyber` / `Polygl0ts`):** Focusing on **pwn (heap/stack exploitation)**, **reverse engineering**, and **cryptography** challenges.
* 🛠️ **Dotfiles & Ricing:** Check out [`FlurinMatteo/dotfiles`](https://github.com/FlurinMatteo/dotfiles) for declarative Nix Flakes, Hyprland shaders, and sub-30ms startup Neovim config.
* 🔐 **Secure Contact:** Open a discussion/issue or verify PGP fingerprint `0x9F4B2C8E` • *Always down to talk kernels, Rust, or backcountry lines in Zermatt.*

---

<div align="center">

### `0x06` // CONTRIBUTION TELEMETRY

<img src="https://raw.githubusercontent.com/FlurinMatteo/FlurinMatteo/output/github-contribution-grid-snake-dark.svg" alt="Snake animation" width="100%" />

</div>
