# BC-250 Unofficial Community Guide

**Turn a ~$100–175 mining board into a Linux gaming PC.**

![Linux only](https://img.shields.io/badge/OS-Linux_only-1793d1?style=flat-square&logo=linux&logoColor=white)
![Docs 00-14](https://img.shields.io/badge/docs-00--14-success?style=flat-square)
![Community maintained](https://img.shields.io/badge/maintained_by-community-orange?style=flat-square)

Cut-down PS5 "Oberon" APU · 6→8 Zen 2 cores · 24→40 RDNA 2 CUs · 16 GB GDDR6 shared

[Discord](https://discord.gg/8eZfFWhczz) · [GitHub](https://github.com/katzzero/bc250-unofficial-community-guide) · [Changelog](changelog.md) · [Contribute](CONTRIBUTING.md)

> **Update cadence:** monthly from December 2026 onward, due to operational costs. The export cursor is incremental, so no messages are lost between cycles.

---

## Start here

1. **[00 — From Zero to Gaming](00-from-zero-to-gaming.md)** — purchase → assembly → BIOS flash → OS install → first game running (~2 h).
2. **Read the critical warnings below** before buying parts.
3. **Stuck?** → **[10 — Troubleshooting](10-troubleshooting.md)**.

> **Is this guide for you?** Yes if you're comfortable in Linux (or willing to learn) and want maximum performance per dollar on a tinkering project. No if you need Windows, plug-and-play setup, or warranty support.

## The guide

| # | Page | Topic |
|---|------|-------|
| 00 | [From Zero to Gaming](00-from-zero-to-gaming.md) | Complete setup walkthrough |
| 01 | [Hardware Specifications](01-hardware-specs.md) | Board specs, APU details, connectors, pinouts |
| 02 | [BIOS & Firmware](02-bios-and-firmware.md) | Flashing, VRAM config, 40 CU unlock |
| 03 | [Power Supply](03-power-supply-guide.md) | PSU options with verified specs |
| 04 | [Cooling](04-cooling-guide.md) | Heatsink mods, fans, thermal pads |
| 05 | [OS Installation](05-os-installation.md) | CachyOS (recommended), Bazzite, Fedora, Arch, Debian, Ubuntu |
| 06 | [GPU Governor](06-gpu-governor.md) | Install, tuning, overclocking |
| 07 | [Game Benchmarks](07-game-benchmarks.md) | 60+ community-tested games with FPS data |
| 08 | [Display & Audio](08-display-and-audio.md) | DP/HDMI, audio, VRR, multi-monitor |
| 09 | [WiFi & Peripherals](09-wifi-and-peripherals.md) | WiFi/BT adapters, SSDs, USB accessories |
| 10 | [Troubleshooting](10-troubleshooting.md) | Error reference, fixes, debugging commands |
| 11 | [Community & Resources](11-community-and-resources.md) | Discord, repos, timeline, YouTube coverage |
| 12 | [AI Inference & LLMs](12-ai-inference.md) | llama.cpp, Ollama, Stable Diffusion, ROCm |
| 13 | [Case Mods & Enclosures](13-case-mods.md) | 3D-printable cases, commercial sources |
| 14 | [Reddit Community](14-reddit.md) | r/BC250Gaming roundup |

## Critical warnings

1. **Linux only** — no official Windows GPU driver (an experimental one exists, see [05](05-os-installation.md#windows-11-experimental)).
2. **Always clear CMOS after a BIOS flash** — settings won't stick otherwise.
3. **Disable IOMMU in BIOS** — it is broken and causes display failures.
4. **Kernel:** avoid 6.15.0–6.15.6 and 6.17.8–6.17.10 (see [05 → Kernel Support Matrix](05-os-installation.md#kernel-support-matrix-canonical--as-of-2026-09-03)).
5. **Governor:** never set GPU voltage below 700 mV (GPU locks to 1500 MHz).
6. **Never use 6-pin→8-pin PCIe adapters** (fire hazard) and **never use Smokeless_UMAF** (can permanently damage the board).
7. **Don't lose the 4 nylon washers** under the heatsink screws (missing = 90–100 °C idle).
8. **VRAM has no temperature sensor** — cool the backplate actively.

## Quick specs

<details>
<summary>APU, memory, I/O and power (click to expand)</summary>

| Spec | Value |
|------|-------|
| **APU** | AMD BC-250 "Cyan Skillfish" — cut-down PS5 Oberon |
| **CPU** | 6× Zen 2 (@ ~3.5 GHz, up to 8 unlockable via SMU BIOS shim) |
| **GPU** | 24 RDNA 2 CUs (up to 40 unlockable), 1500–2300 MHz |
| **Memory** | 16 GB GDDR6 shared — 14 Gbps, 256-bit, ~448 GB/s |
| **Storage** | 1× M.2 2280 (PCIe 2.0 x2 — ~1 GB/s max, don't overspend) |
| **Display** | 1× DisplayPort 1.4 (no HDMI — passive adapter ~$5) |
| **Network** | 1× Gigabit Ethernet (no WiFi — USB adapter needed) |
| **USB** | 2× USB 3.0 + 2× USB 2.0 |
| **TDP** | 220 W typical, 235 W peak gaming, 250–320 W FurMark |
| **OS** | Linux only — CachyOS (recommended), Bazzite, Fedora 43+, Arch, Debian |

</details>

## Latest updates

<!-- LATEST:START -->
- **December 21, 2026** — 12: full step-by-step local AI server section (12)
- **December 21, 2026** — Update cadence moves to monthly (operational costs)
- **December 21, 2026** — Dec 15-21 export cycle: VCN fuse map, Nagi tester.39v7-v9, Moraine v0.9, llama.cpp-bc250 (01,02,03,04,05,06,07,10,11,12,14,README)
<!-- LATEST:END -->

Full history: [Changelog](changelog.md).

## Join the community

- **[BC250 Community Discord](https://discord.gg/8eZfFWhczz)** — the hub: setup help, benchmarks, WIP research.
- **[r/BC250Gaming](https://www.reddit.com/r/BC250Gaming/)** — builds, deals and quick help on Reddit.
- **[elektricM/amd-bc250-docs](https://elektricm.github.io/amd-bc250-docs/)** — the long-standing reference documentation.

---

*Unofficial community guide. Not endorsed by AMD. Prices change often — verify before buying.*
