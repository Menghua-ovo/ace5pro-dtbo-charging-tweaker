<div align="center">

<h1>Ace 5 Pro DTBO Charging Tweaker</h1>

<p><b>English · <a href="README_CN.md">简体中文</a></b></p>

<p><b>Menghua-ovo · Early Charging-Only DTBO Tweaker for OnePlus Ace 5 Pro (v1.0.0 · Archived / EOL)</b></p>

<p>
  <img src="https://img.shields.io/badge/Status-Archived%20(EOL)-6e7681?style=flat-square" alt="Archived" />
  <img src="https://img.shields.io/badge/Device-OnePlus%20Ace%205%20Pro-eb0028?style=flat-square&logo=oneplus&logoColor=white" alt="Device" />
  <a href="https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker"><img src="https://img.shields.io/badge/Superseded%20By-Tempo%20DTBO-0ea8a6?style=flat-square&logo=github&logoColor=white" alt="Tempo DTBO" /></a>
  <a href="https://qm.qq.com/q/8QIkbbEARG"><img src="https://img.shields.io/badge/Project%20MHT%20QQ%20Community-1139289736-12B7F5?style=flat-square&logo=qq&logoColor=white" alt="QQ Community: Project MHT (1139289736)" /></a>
</p>

</div>

---

> [!WARNING]
> **⚠️ Archived (End-of-Life) | Fully Superseded by [Tempo DTBO (`ace5pro-dtbo-tweaker`)](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker)**
>
> For modifying Ace 5 Pro (`PKR110`) DTBO to unlock 5A PPS, 7A public UFCS, or dual-mode refresh-rate overclocking (≤144 Hz / 218 Hz), please use [**Tempo DTBO (`ace5pro-dtbo-tweaker`)**](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker). For **partition-free 55W PPS** with closed-loop thermal protection, use [**Menghua Tempo (`menghua-tempo`)**](https://github.com/Menghua-ovo/menghua-tempo). **Never relock your Bootloader after flashing a modified DTBO.**

> [!CAUTION]
> **Known Unfixed Bug in This Archive (`v1.0.0`)**
>
> This legacy release hardcoded DTBO fragment indices (`pps@79` / `ufcs@75` / `cpa@75` / `svc@74`). On **ColorOS 15**, fragment numbers are shifted by `+6` (`@85` / `@81` / `@81` / `@80`), causing charging patches to be silently skipped on ColorOS 15 (ColorOS 16/17 unaffected; no display OC support). This bug is completely fixed via name-based node lookup in [**Tempo DTBO**](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker/releases/latest).

---

## Related Projects (Menghua Tempo Ecosystem)

| Repository | Scope & Role | Notes / Coexistence |
| :--- | :--- | :--- |
| [**`menghua-tempo`**](https://github.com/Menghua-ovo/menghua-tempo) | **Primary Suite** · Menghua Tempo | All-in-one OPLUS/OnePlus charging & system tuning module (tailored for Ace 5 Pro); built-in no-DTBO 55W PPS (Hook G) |
| [**`ace5pro-dtbo-tweaker`**](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker) | **Offline DTBO Tool** · Tempo DTBO | **Successor (recommended)**: Full charging + dual-mode display OC (≤144 Hz / 218 Hz), ColorOS 15–17 auto node lookup, AVB-safe; **never relock BL** |
| [**`ace5pro-lz4kds-zram`**](https://github.com/Menghua-ovo/ace5pro-lz4kds-zram) | **Standalone ZRAM** · `v1.1.1` | Pure-source GPL-2.0 `LZ4KDS + SDDC` KSU `preinit` module for Ace 5 Pro (ColorOS 15–17); mutually exclusive with Menghua Tempo built-in (`rc=7` yield) |
| [**`ace5pro-pps5a-ko`**](https://github.com/Menghua-ovo/ace5pro-pps5a-ko) | **Research Archive** (EOL · `v0.4`) | Early reversible 5A PPS kernel PoC for stock 3A DTBO |
| [`Ace5Pro-Touch-Module`](https://github.com/Menghua-ovo/Ace5Pro-Touch-Module) | **Archived** (EOL · `V1.1.1`) | Early standalone touch sampling rate module, merged into `menghua-tempo` |
| [**`ace5pro-dtbo-charging-tweaker`**](https://github.com/Menghua-ovo/ace5pro-dtbo-charging-tweaker) (this repo) | **Archived** (EOL · `v1.0.0`) | Early charging-only DTBO tweaker, superseded by `ace5pro-dtbo-tweaker` |

---

## Historical Notes (`v1.0.0` Archive)

Early offline on-device DTBO charging tweaker for OnePlus Ace 5 Pro (`PKR110`): unlocks 55W PPS (3000→5000 mA, OCP 4400→6400), 7A UFCS (3000→7000 mA, OCP 5400→7500), and SuperVOOC steps (4.5A→6.0A) with Conservative/Default/Aggressive/Custom presets, AVB-safe `vbmeta` relocation (`align_up(total, 4096)`), and built-in Zip64 OTA `payload.bin` extraction.

- Technical docs: [AVB.md](AVB.md) · [COMPAT.md](COMPAT.md)
- Gradle-free build: `powershell -File build.ps1` → `dist/ace5pro-dtbo-charging-tweaker-v1.0.0.apk`

## Credits, Support & Disclaimer

- **Credits**: Coolapk [@方丶黎](https://www.coolapk.com/u/方丶黎) (original Ace 5 Pro DTBO tool), [@Zeroedx](https://github.com/zeroedx) ([Payload-Dumper-Compose](https://github.com/zeroedx/Payload-Dumper-Compose)), AOSP (`update_engine` / `avbtool`), XZ for Java (Public Domain), Apache Commons Compress/IO (Apache-2.0).
- **Maintainer & Community**: GitHub [**@Menghua-ovo**](https://github.com/Menghua-ovo) / Coolapk [**@使一颗心免于哀伤_**](https://www.coolapk.com/u/2890594) · QQ Group [**Project MHT · Menghua Modding Community**](https://qm.qq.com/q/8QIkbbEARG) (`1139289736`, multi-project open-source & Android modding group). Please file issues at [**`ace5pro-dtbo-tweaker`**](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker).
- **Disclaimer**: Flashing DTBO carries brick risk; **never relock Bootloader with a modified DTBO**. Provided free **"AS-IS"** under [GNU GPL-2.0](./LICENSE) without warranty.
