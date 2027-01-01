# 喵力全开 — 小米澎湃 HyperOS 红米 Redmi 安全中心优化 LSPosed 模块 MeowPower 兼容西米露 充电上限/旁路充电/温控/游戏工具箱/防杀后台/去广告
<div align="center">
  <h1>喵力全开 (MeowPower)</h1>
  <p><strong>小米 / Redmi 澎湃 HyperOS &amp; MIUI 安全中心优化 LSPosed 模块（兼容西米露）</strong></p>
  <p>HyperOS / MIUI LSPosed module for Xiaomi &amp; Redmi Security Center: charge limit, bypass charging, thermal &amp; Game Turbo tuning, keep-alive, and ad removal.</p>
  <p>
    <a href="https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases"><img src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.yuhj319.meowpower?label=Release&amp;color=blue" alt="Release"></a>
    <a href="https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases"><img src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.yuhj319.meowpower/total?label=Downloads&amp;color=brightgreen" alt="Downloads"></a>
    <img src="https://img.shields.io/badge/Platform-HyperOS%20%2F%20MIUI-orange" alt="Platform: HyperOS / MIUI">
    <img src="https://img.shields.io/badge/LSPosed-API%20102-purple" alt="LSPosed API 102">
    <img src="https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87%20%7C%20EN%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-informational" alt="Languages: 中文 | EN | 日本語">
  </p>

**简体中文** | [English](README_EN.md) | [日本語](README_JA.md)

</div>

过夜充电总是停在 80%？一键清理总把后台应用杀掉？游戏侧栏还在推送攻略和加速服务？**MeowPower** 是面向小米和 Redmi 澎湃 OS（HyperOS）的 LSPosed 模块，让你自定义充电上限、保留后台应用、隐藏推广内容，还能一键复制实时充电读数。

| 项目 | 说明 |
| --- | --- |
| **包名** | `io.github.yuhj319.meowpower` |
| **适用系统** | 小米 / Redmi 澎湃 OS（HyperOS） |
| **LSPosed 要求** | 支持 `libxposed API 102` 的 LSPosed |
| **固定作用域** | `com.miui.securitycenter`（安全服务）<br>`com.miui.securityadd`（系统服务组件） |
| **界面语言** | 简体中文、English、日本語<br>**注意：应用内多语言切换在当前公开发行版中暂未上线。**当前 `15.8` 如需英语界面，可在 [Releases](https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases/tag/1000008-15.8) 下载独立英语版 `MeowPower-15.8-en.apk`。 |
| **Root 权限** | 实时充电监控、持久化以及应用内「重启作用域」需要 Root 授权 |

---

## 核心功能（充电控制 / 温控 / 游戏工具箱 / 去广告）

前往「**功能 → 安全服务**」打开对应分类。每个开关旁的「**详情**」会说明该开关会改变哪项系统行为。

### 充电保护

- **夜间充电**：可分别拦截夜间充电保护的启动和状态写入，避免该策略将电量停在 80%。
- **通用保护与上限**：可拦截通用保护的触发和写入。保留通用保护并开启「改写限制百分比」后，可将阈值设为 **50%–100%**。关闭阈值改写即可恢复官方阈值。
- **快充、底座和无线充电**：快充可设置为维持系统行为、强制开启或强制关闭。另有 Pogo 触点底座保护与无线静音充电开关。
- **旁路充电**：可维持系统行为、阻止自动开启或阻止自动停止，具体取决于设备是否支持旁路充电。
- **电池健康度**：可改写系统读取的健康等级，或单独改写充电保护页面显示的百分比。显示值留空即可恢复读取系统数据。

### 性能与电源

- **常规省电**：可分别阻止省电模式降低刷新率或亮度、缩短息屏时间、关闭息屏显示、停用 5G 或同步。Wi-Fi 天线、震动、唤醒手势和散热风扇也有独立选项。
- **超级省电**：可调整停用应用、冻结自启动、清零动画、限制通知栏及降低触控等策略。
- **性能与温控**：可拦截部分电源模式切换、高温评估和温控降频策略。可调范围取决于 ROM 与机型。

### 游戏与画质

- **游戏策略**：支持指定性能档、保持游戏加速开启、阻止退出时复位配置，以及切到后台时保留加速策略。游戏网络加速、限速计时、动态性能和游戏慢充可分别配置。
- **画质**：提供插帧、超分和画质能力判定开关。插帧与超分可以分别开启，实际效果取决于设备与游戏。
- **游戏工具箱**：可扩大侧边栏的可用应用范围、控制侧边栏显隐，并让工具箱使用侧边栏入口。支持原生小窗的设备可以调整全局侧边栏的 ROM 版本门槛。

### 系统与后台

- **进程与清理**：可分别拦截一键清理杀后台、强行停止、按 PID 杀进程和移除最近任务，并启用已锁定应用的保护。
- **自启动与权限**：提供自启动、后台拉起、链式启动及部分 MIUI AppOps 策略设置。设置里的「**彻底不 Hook 自启动与权限放行**」在新配置中默认开启，开启时会跳过相关 Hook 的注册；已有配置沿用之前保存的选择。

### 网络与安全

- **联网策略**：覆盖 Wi-Fi、移动数据、后台联网、流量超限停网和热点流量。还可以调节临时联网规则、漫游联网默认行为和云控断网策略。
- **安装与防护**：提供安装器进程保护，以及安装检查、防窥触发、应用锁和最近任务缩略图等行为设置。还可阻止安全扫描自动关闭 ADB。

### 隐私与内容

- **统计和诊断**：可关闭安全服务的 OneTrack、旧版 Analytics、OneTrack 崩溃采集和超级省电诊断上报。
- **广告和推荐**：可隐藏安全中心的标准广告卡片，关闭首页和手机管家的云推荐请求，并关闭流量助手、扫描结果、应用管理、急救箱和性能优化结果中的相关广告入口。
- **侧边栏推广**：可隐藏游戏内的迅游领取、攻略站及同类推广入口和气泡。

---

## 系统服务组件扩展（SecurityAdd）

前往「**功能 → 系统服务组件**」调整以下选项。

### 省电、游戏与 GPU

- **超级省电**：可将自选应用上限设为 **6–60 个**，并控制候选应用列表是否包含系统应用与分身，以及是否应用极寒白名单。
- **游戏与 GPU 调谐**：可开放 GPU 调谐选项、调整游戏白名单，并选择系统默认、省电、均衡或高画质预设。另有 UPQ2 超分和游戏 HDR 开关。

### 触控、振感与其他扩展

- **触控与振感增强**：可开放高级触控设置，在**默认、灵敏、超级灵敏和极致跟手**四档间选择，并启用 4D 游戏振感选项。
- **变声与网络加速**：提供游戏变声器的可用性设置和游戏专网加速开关。
- **系统注入与辅助**：提供输入模拟相关设置和儿童空间的可用性设置。
- **隐私与内容**：可关闭 OneTrack 统计与崩溃采集、游戏网页统计、游戏加速资讯推荐和 LinkBoost 游戏专网诊断上传。

---

## 首页与实用工具

### 实时充电监测

- **实时读数（需 Root）**：显示电量、充电状态、电流、功率、电压、温度和电池健康状态。
  - 采样成功后，可复制读数与采样时间。
  - 刷新间隔可选 **2、5、10 或 30 秒**，默认为 2 秒。

### 设置与配置管理

- **语言**：支持简体中文、English 和日本語，可手动切换或跟随系统。如果系统语言列表中没有提供译文的语言，则使用英语。 **注意：应用内多语言切换在当前公开发行版中暂未上线。**当前 `15.8` 如需英语界面，可在 [Releases](https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases/tag/1000008-15.8) 下载独立英语版 `MeowPower-15.8-en.apk`。
- **配置备份与恢复**：支持将开关配置导出为 JSON，也可从文件导入，便于重装或换机后恢复。
- **调试日志**：可记录 Hook 拦截详情，在 LSPosed 日志中搜索 `MeowPower` 即可查看。
- **持久化**：将支持的选项写入系统属性和 Android Settings，应用前会备份原值。

> [!WARNING]
> 持久化改动可能在停用或卸载模块后继续生效。如需撤销，请先在应用内还原，再停用或卸载模块。

---

## 安装与作用域配置（LSPosed）

1. 安装 APK。
2. 在 LSPosed 中启用「**喵力全开**」，确认固定作用域包含以下应用：
   - 安全服务（`com.miui.securitycenter`）
   - 系统服务组件（`com.miui.securityadd`）
3. 重启目标进程或重启手机。也可使用应用内的「**重启作用域**」按钮。
4. 打开模块，在首页确认 LSPosed 已连接，再进入「**功能**」按需调整开关。首次进入时，也可在支持页切换语言。 **注意：应用内多语言切换在当前公开发行版中暂未上线。**当前 `15.8` 如需英语界面，可在 [Releases](https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower/releases/tag/1000008-15.8) 下载独立英语版 `MeowPower-15.8-en.apk`。

> [!NOTE]
> 实时充电监控、持久化和应用内「重启作用域」需要 Root 授权。

---

## 兼容性与常见问题

- **硬件限制**：快充、旁路充电和游戏画质受硬件能力限制。
- **持久化写入失败**：如果部分条目写入失败，可在应用内查看结果。写入权限取决于设备和 SELinux 策略。
- **系统组件更新后开关失效**：如果个别开关在更新系统组件后失效，请记录机型、ROM、组件版本和对应开关，并查看 LSPosed 日志中的 `MeowPower` 条目。模块会在后台尝试通过语义指纹重新定位 Hook。
