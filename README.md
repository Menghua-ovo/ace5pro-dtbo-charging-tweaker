# Menghua-ovo Ace 5 Pro DTBO Charging Tweaker

> ## ⚠️ 本模块已停止更新
>
> 全部功能已整合进我的另一个仓库 「**[ace5pro-dtbo-tweaker](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker)**」
>
> 👉 https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker
>
> 请前往新仓库获取最新版本与后续更新。

> ### ⚠️ 已知问题（本版未修复）
>
> 本版把四条充电节点的路径写死成 DTBO fragment 编号（`pps@79` / `ufcs@75` / `cpa@75` / `svc@74`）。
>
> 实测 **ColorOS 15** 的编号整体偏移 +6（`@85` / `@81` / `@81` / `@80`），
> 因此在本版上，**ColorOS 15 的充电改动会被静默跳过** —— 界面仍显示生成成功，但实际没改到。
>
> ColorOS 16 / 17 不受影响；刷新率相关功能本版没有，AVB 与 OTA 提取也正常。
>
> 该问题已在 [ace5pro-dtbo-tweaker v1.0.1](https://github.com/Menghua-ovo/ace5pro-dtbo-tweaker/releases/tag/v1.0.1) 修复（按节点名自动定位），建议改用新仓库版本。

---

一加 Ace 5 Pro (PKR110) 的 DTBO 修改工具：解锁 PPS 55W / UFCS 7A / SuperVOOC 提速，免禁用 AVB，支持从 OTA 系统包提取 dtbo。

在手机上直接生成并刷入改好的 DTBO，全程本地处理，不联网，不上传任何数据。

---

## 功能

### 充电

| 协议 | 改动 | 触发条件 |
|---|---|---|
| **PPS** | 阶梯 3000 → 5000 mA 起手（约 55W）；`curr_max_ma` 5000；过流阈值 4400 → 6400 | 插 PPS 头（`chgtype=8`） |
| **UFCS** | 阶梯 3000 → 7000 mA 起手（约 7A）；过流阈值 5400 → 7500 | 插 UFCS 头（`chgtype=15`） |
| **SuperVOOC** | 阶梯 4.5A → 6.0A（8 项，三档温度全保留） | 插官方超级闪充头（`chgtype=14`） |

四档策略：**保守 / 默认 / 激进 / 自定义**。自定义可以逐段填电流、恒压转折点、终止电压、温控门槛偏移，以及 SVC 三段起手电流。

详细参数收在「充电策略 → 详细充电策略调整」里，点开展开，默认收起。

### 免禁 AVB

每次生成都会把 vbmeta 重新摆到 `align_up(total, 4096)` 并同步 AVB footer。

只要 `AVB0` magic 完好，bootloader 就能解析，不需要安装任何「禁用 AVB」模块。

> 实测：即使 vbmeta 里记录的 hash 与实际数据不匹配，设备仍然 `verifiedbootstate=green` 正常开机。
> 卡启动的真正原因是 vbmeta 结构被 DTBO 数据覆盖。详见 [AVB.md](AVB.md)。

### 从 OTA 系统包提取

可以直接选 **完整 OTA 包的 `payload.bin`** 或 **OTA 整包 `.zip`**，程序会解析清单并取出 `dtbo` 分区。

- 手工解析 zip 中央目录（含 Zip64），不依赖 `ZipFile`，支持超过 2 GB 的 `payload.bin`
- 未压缩存储的 `payload.bin` 直接切片读取，不解压、不复制、不占额外空间
- 支持的操作：`REPLACE`、`REPLACE_XZ`、`REPLACE_BZ`、`ZERO`

增量包（delta）的差分操作不支持，会明确提示改用全量包。

提取结束后自动清理临时文件，不会在缓存里堆积。

### 其他

- 本机提取：直接读 A / B 槽的 dtbo 分区
- 目标选择：双改 / 只改 DTB0 / 只改 DTB1
- 协议优先顺序可调（SVC / PD / PPS / UFCS）
- 刷入前自动备份，可一键恢复
- 生成后可直接刷入指定槽位，或另存为镜像
- 生成后自动保存到 `Download/`
- 刷入成功后提示点击右上角重启按钮生效

---

## 使用方法

1. 安装 APK，按提示授予 root（**只用于读写 dtbo 分区**）
2. 选择基座镜像
   - **本机提取**：读当前 dtbo 分区，或
   - **本地文件**：选 dtbo.img，或
   - **从 OTA 系统包提取**：选 payload.bin / OTA zip
3. 选择目标 DTB、充电档位
4. 点底栏「生成镜像」，查看日志确认改动条数
5. 确认无误后「刷入」
6. **点右上角的重启按钮重启手机**，改动才会生效

刷入前会自动备份到 `Download/dtbo_backups/`，出问题可一键恢复。

---

## 技术说明

- [AVB.md](AVB.md) —— AVB 结构分析、免禁 AVB 原理与实测证据
- [COMPAT.md](COMPAT.md) —— 与梦华充电模块的兼容性分析

### 关键结论

修改 DTBO 后只要保证这四条，就能免禁 AVB 开机：

1. `vbmeta` 块（含 `AVB0` magic）位于 `align_up(total, 4096)`
2. AVB footer 的 `original_image_size` = 新的 total
3. AVB footer 的 `vbmeta_offset` = 新的 vbmeta 位置
4. 旧 vbmeta 位置只有在 `>= total` 时才清零

hash 不必匹配 —— AVB 的 hash 由原厂私钥签名保护，改不了，但也不影响启动。

---

## 构建

不需要 Gradle，用 SDK 自带工具直接打包：

```powershell
powershell -File build.ps1
```

产物在 `dist/ace5pro-dtbo-charging-tweaker-v1.0.0.apk`。

依赖（放在 `libs/`）：

| 库 | 用途 |
|---|---|
| `xz-1.9.jar` | 解压 `REPLACE_XZ` |
| `commons-compress-1.26.2.jar` | 解压 `REPLACE_BZ` |
| `commons-io-2.16.1.jar` | commons-compress 的传递依赖 |

### 签名

`build.ps1` 会自动生成 `keystore.jks`（不进版本库，`.gitignore` 已排除）。

---

## 鸣谢

本项目站在这些工作的肩膀上：

- **酷安 [@方丶黎](https://www.coolapk.com/u/方丶黎)**
  原始 DTBO 修改工具的作者，验证了 55W PPS 在这台机器上可行。
  原贴：<https://www.coolapk.com/feed/75460794>

- **[@Zeroedx](https://github.com/zeroedx) 的 Payload Dumper 项目**
  本工具的「从 OTA 系统包提取」功能参考了该项目的实现思路。
  项目地址：<https://github.com/zeroedx/Payload-Dumper-Compose>
  上游：[rcmiku/Payload-Dumper-Compose](https://github.com/rcmiku/Payload-Dumper-Compose)、
  [5ec1cff/payload-dumper](https://github.com/5ec1cff/payload-dumper)

- **Android Open Source Project**
  payload 格式与 AVB 规范来自 AOSP `update_engine` 与 `avbtool`。

- **XZ for Java**（`org.tukaani:xz`，公有领域）
  用于解压 payload 里的 `REPLACE_XZ` 操作。

- **Apache Commons Compress / IO**（Apache-2.0）
  用于解压 payload 里的 `REPLACE_BZ` 操作。

---

## 开发与维护

由 **酷安 [@使一颗心免于哀伤_](https://www.coolapk.com/u/使一颗心免于哀伤_) / GitHub [@Menghua-ovo](https://github.com/Menghua-ovo)** 开发与维护。

---

## 免责声明

- 刷写 DTBO 有风险，可能导致无法开机。请务必确认有 fastboot 环境可回退。
- 本工具仅供个人学习与研究使用，请勿用于商业用途。
- 修改充电策略可能加速电池老化，请自行评估风险。
- Payload Dumper 相关实现为参考其公开思路的独立实现，如原作者认为存在授权问题，请联系删除。