<div align="center">

<h1>Ace 5 Pro DTBO Charging Tweaker</h1>

<p><b><a href="README.md">English</a> · 简体中文</b></p>

<p><b>Menghua-ovo · 一加 Ace 5 Pro 早期仅充电 DTBO 修改工具（v1.0.0 · 已归档 / 停止更新）</b></p>

<p>
  <img src="https://img.shields.io/badge/Status-Archived%20%C2%B7%20%E5%B7%B2%E5%BD%92%E6%A1%A3%E5%81%9C%E6%9B%B4-6e7681?style=flat-square" alt="Archived" />
  <img src="https://img.shields.io/badge/Device-OnePlus%20Ace%205%20Pro-eb0028?style=flat-square&logo=oneplus&logoColor=white" alt="Device" />
  <a href="https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker"><img src="https://img.shields.io/badge/%E5%B7%B2%E7%94%B1%E6%96%B0%E4%BB%93%E6%8E%A5%E6%9B%BF-%E8%90%A4%E5%BE%8B%20DTBO%20v2.0.0-0ea8a6?style=flat-square&logo=github&logoColor=white" alt="萤律 DTBO v2.0.0" /></a>
  <a href="https://qm.qq.com/q/8QIkbbEARG"><img src="https://img.shields.io/badge/%E6%A2%A6%E5%8D%8E%E8%90%A4%E5%BE%8B%C2%B7%E7%8E%A9%E6%9C%BA%E4%BA%A4%E6%B5%81%E7%BE%A4-1139289736-12B7F5?style=flat-square&logo=qq&logoColor=white" alt="QQ 群：梦华萤律 · 玩机开源交流群（1139289736）" /></a>
</p>

</div>

---

> [!WARNING]
> **⚠️ 本仓库已归档（停止更新）｜已由新版 [萤律 DTBO（`ace5pro-dtbo-tweaker`）](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker) 全面接替**
>
> 需要修改一加 Ace 5 Pro（`PKR110`）DTBO 解锁 5A PPS、公版 UFCS 7A 或双模式刷新率超频（标准 `≤144Hz` 免守护 / 超限 `218Hz`）请前往 [**萤律 DTBO（`v2.0.0`）**](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker)；若只需**免改分区**使用 55W PPS 与闭环控充，请直接使用主力模块 [**梦华萤律（`Menghua-ovo/menghua-tempo`）**](https://github.com/Menghua-ovo/menghua-tempo)（`V3.5.0`）。**刷入修改版 DTBO 后严禁回锁 Bootloader**。

> [!CAUTION]
> **已知问题（本归档版未修复）**
>
> 本版把四条充电节点的路径写死成 DTBO fragment 编号（`pps@79` / `ufcs@75` / `cpa@75` / `svc@74`）。实测 **ColorOS 15** 的编号整体偏移 `+6`（`@85` / `@81` / `@81` / `@80`），因此在本版上 **ColorOS 15 的充电改动会被静默跳过**——界面仍显示生成成功，但实际没改到（ColorOS 16 / 17 不受影响；本版无刷新率超频功能）。
>
> 该问题已在 [**萤律 DTBO** `ace5pro-dtbo-tweaker`](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker/releases/latest) 通过按节点名自动定位彻底修复，请务必改用新仓库版本。

---

## 关联项目（梦华萤律 & Ace 5 Pro 生态导航）

欧加系与一加 Ace 5 Pro（`PKR110`）系列 6 个开源仓库生态分工一览（选谁不踩坑）：

| 仓库 | 定位与版本 | 说明 / 协作与互斥规则 |
| :--- | :--- | :--- |
| [**`menghua-tempo`（梦华萤律）**](https://github.com/Menghua-ovo/menghua-tempo) | **综合主入口** · `V3.5.0`（「萤律」APK `V2.5.3`） | **本模块继承仓（推荐首选）**：欧加系 5-KMI 充电管理与系统调校模块（一加 Ace 5 Pro 旗舰深度定制），原「梦华工具箱」；已完整包含全局/按应用触控采样率自动切换（全系欧加通用）与 `24811` 防断触 XML（`PKR110`），并提供恒压控充、免 DTBO 55W PPS、真健康透视、高刷恢复、解容、音量与专属内置 `lz4kds` |
| [**`ace5pro-dtbo-tweaker`（萤律 DTBO）**](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker) | **离线分区工坊** · `v2.0.0` | **本工具继承仓（推荐升级）**：一加 Ace 5 Pro 硬件级修改 DTBO：解锁 5A PPS、公版 UFCS 7A、SuperVOOC 阶梯与双模式刷新率超频（标准 `≤144Hz` 免守护 / 超限 `218Hz`）；免禁 AVB、支持 OTA 直提。**刷后严禁回锁 BL** |
| [**`ace5pro-lz4kds-zram`**](https://github.com/Menghua-ovo/ace5pro-lz4kds-zram) | **独立 ZRAM 侧载仓** · `v1.1.1` | 一加 Ace 5 Pro 纯源码 CI 编译 GPL-2.0 `LZ4KDS + SDDC` KSU `preinit` 模块（ColorOS 15–17 双变体 CRC 自动选包）；与梦华萤律内置方案二选一（`rc=7` 自动让渡） |
| [**`ace5pro-pps5a-ko`**](https://github.com/Menghua-ovo/ace5pro-pps5a-ko) | **研究归档**（停更 · `v0.4`） | 原厂 3A DTBO 免改分区 5A PPS 早期 25 项可逆写入 PoC 实证归档（日常请直接用梦华萤律内置方案） |
| [`Ace5Pro-Touch-Module`](https://github.com/Menghua-ovo/Ace5Pro-Touch-Module) | **历史归档**（停更 · `V1.1.1`） | 早期独立触控采样率模块，全部功能已并入主力模块 **梦华萤律** `menghua-tempo` |
| [**`ace5pro-dtbo-charging-tweaker`**](https://github.com/Menghua-ovo/ace5pro-dtbo-charging-tweaker)（本仓） | **历史归档**（停更 · `v1.0.0`） | 早期仅充电 DTBO 修改工具，已由新版 **萤律 DTBO** `ace5pro-dtbo-tweaker` 全面接替 |

---

## 历史说明（v1.0.0 存档）

一加 Ace 5 Pro (PKR110) 的早期 DTBO 修改工具：解锁 PPS 55W / UFCS 7A / SuperVOOC 提速，免禁用 AVB，支持从 OTA 系统包提取 dtbo。在手机上直接生成并刷入改好的 DTBO，全程本地处理，不联网，不上传任何数据。

### 功能

#### 充电

| 协议 | 改动 | 触发条件 |
| :--- | :--- | :--- |
| **PPS** | 阶梯 3000 → 5000 mA 起手（约 55W）；`curr_max_ma` 5000；过流阈值 4400 → 6400 | 插 PPS 头（`chgtype=8`） |
| **UFCS** | 阶梯 3000 → 7000 mA 起手（约 7A）；过流阈值 5400 → 7500 | 插 UFCS 头（`chgtype=15`） |
| **SuperVOOC** | 阶梯 4.5A → 6.0A（8 项，三档温度全保留） | 插官方超级闪充头（`chgtype=14`） |

四档策略：**保守 / 默认 / 激进 / 自定义**。自定义可以逐段填电流、恒压转折点、终止电压、温控门槛偏移，以及 SVC 三段起手电流。

详细参数收在「充电策略 → 详细充电策略调整」里，点开展开，默认收起。

#### 免禁 AVB

每次生成都会把 vbmeta 重新摆到 `align_up(total, 4096)` 并同步 AVB footer。只要 `AVB0` magic 完好，bootloader 就能解析，不需要安装任何「禁用 AVB」模块（详见 [AVB.md](AVB.md)）。

#### 从 OTA 系统包提取

可以直接选 **完整 OTA 包的 `payload.bin`** 或 **OTA 整包 `.zip`**，程序会解析清单并取出 `dtbo` 分区：

- 手工解析 zip 中央目录（含 Zip64），不依赖 `ZipFile`，支持超过 2 GB 的 `payload.bin`
- 未压缩存储的 `payload.bin` 直接切片读取，不解压、不复制、不占额外空间
- 支持的操作：`REPLACE`、`REPLACE_XZ`、`REPLACE_BZ`、`ZERO`

增量包（delta）的差分操作不支持，会明确提示改用全量包。提取结束后自动清理临时文件，不会在缓存里堆积。

#### 其他

- 本机提取：直接读 A / B 槽的 dtbo 分区
- 目标选择：双改 / 只改 DTB0 / 只改 DTB1
- 协议优先顺序可调（SVC / PD / PPS / UFCS）
- 刷入前自动备份，可一键恢复
- 生成后可直接刷入指定槽位，或另存为镜像
- 生成后自动保存到 `Download/`
- 刷入成功后提示点击右上角重启按钮生效

### 使用方法

1. 安装 APK，按提示授予 root（**只用于读写 dtbo 分区**）
2. 选择基座镜像（本机提取 / 本地文件 / 从 OTA 系统包提取）
3. 选择目标 DTB、充电档位
4. 点底栏「生成镜像」，查看日志确认改动条数
5. 确认无误后「刷入」
6. **点右上角的重启按钮重启手机**，改动才会生效

刷入前会自动备份到 `Download/dtbo_backups/`，出问题可一键恢复。

### 技术说明

- [AVB.md](AVB.md) —— AVB 结构分析、免禁 AVB 原理与实测证据
- [COMPAT.md](COMPAT.md) —— 与梦华充电模块的兼容性分析

修改 DTBO 后只要保证这四条，就能免禁 AVB 开机：

1. `vbmeta` 块（含 `AVB0` magic）位于 `align_up(total, 4096)`
2. AVB footer 的 `original_image_size` = 新的 total
3. AVB footer 的 `vbmeta_offset` = 新的 vbmeta 位置
4. 旧 vbmeta 位置只有在 `>= total` 时才清零

### 构建

不需要 Gradle，用 SDK 自带工具直接打包：

```powershell
powershell -File build.ps1
```

产物在 `dist/ace5pro-dtbo-charging-tweaker-v1.0.0.apk`。依赖（放在 `libs/`）：`xz-1.9.jar`、`commons-compress-1.26.2.jar`、`commons-io-2.16.1.jar`。

---

## 鸣谢

- **酷安 [@方丶黎](https://www.coolapk.com/u/方丶黎)**：原始 DTBO 修改工具作者，验证了 55W PPS 在这台机器上可行（[原贴](https://www.coolapk.com/feed/75460794)）。
- **[@Zeroedx](https://github.com/zeroedx) 的 Payload Dumper 项目**：参考实现思路（[Payload-Dumper-Compose](https://github.com/zeroedx/Payload-Dumper-Compose)，上游 [rcmiku/Payload-Dumper-Compose](https://github.com/rcmiku/Payload-Dumper-Compose)、[5ec1cff/payload-dumper](https://github.com/5ec1cff/payload-dumper)）。
- **Android Open Source Project**：payload 格式与 AVB 规范参考自 AOSP `update_engine` 与 `avbtool`。
- **XZ for Java**（`org.tukaani:xz`，公有领域）与 **Apache Commons Compress / IO**（Apache-2.0）。

---

## 开发维护与交流

- **开发与维护**：GitHub [**@Menghua-ovo**](https://github.com/Menghua-ovo) / 酷安 [**@使一颗心免于哀伤_**](https://www.coolapk.com/u/2890594)
- **开源玩机交流群**：QQ 群 [**梦华萤律 · 玩机开源交流群（Project MHT）**](https://qm.qq.com/q/8QIkbbEARG)（群号 `1139289736`）— 梦华个人多项目综合交流群，群文件已按机型独立分区。
- **后续支持**：本仓已归档（停止更新），相关使用与反馈请前往 [**`ace5pro-dtbo-tweaker`**](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker) 提交 Issue。

## 免责声明

- 刷写 DTBO 有风险，可能导致无法开机，且**刷入修改版 DTBO 后严禁回锁 Bootloader**。操作前请务必确认有 fastboot 环境可回退。
- 本项目完全免费并基于 [GNU GPL-2.0](./LICENSE) 协议按「原样（AS-IS）」开源，不附带任何明示或暗示担保；请勿在任何第三方渠道付费购买谨防受骗，任何修改、分发或刷机使用所产生的风险与责任均由使用者自行承担。
- 修改充电策略可能加速电池老化，请自行评估风险。
- Payload Dumper 相关实现为参考其公开思路的独立实现，如原作者认为存在授权问题，请联系删除。
