<p align="center">
  <img src="assets/01_github_hero_banner.png" width="100%" alt="浮光 Lights — Windows 11 原生液态玻璃多屏硬件亮度与对比度调节工具">
</p>

<p align="center">
  <a href="https://github.com/mohoomohoo/lights/releases/tag/v0.4.0"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%20Lights-Windows%20%E7%89%88-0078D6?style=for-the-badge" height="42" alt="下载 Lights Windows 版"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v0.4.0%20beta-6C8CFF" alt="版本 v0.4.0 beta">
  <img src="https://img.shields.io/badge/Windows%2011-x64-0078D6" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/%E5%86%B7%E5%BE%85%E6%9C%BA-~10%20MiB-5BD68A" alt="冷待机约 10 MiB">
  <img src="https://img.shields.io/badge/%E5%85%B3%E7%AA%97%20GPU-0%25-5BD68A" alt="关窗 GPU 0%">
  <img src="https://img.shields.io/badge/%E5%85%8D%E8%B4%B9-%C2%B7%20%E7%BA%AF%E7%A6%BB%E7%BA%BF-8E95A5" alt="免费 · 纯离线">
  <a href="https://github.com/mohoomohoo/lights/stargazers"><img src="https://img.shields.io/github/stars/mohoomohoo/lights?style=flat&color=FFD60A&logo=github" alt="GitHub stars"></a>
  <a href="https://github.com/mohoomohoo/lights/releases"><img src="https://img.shields.io/github/downloads/mohoomohoo/lights/total?color=5BD68A&label=downloads" alt="总下载量"></a>
</p>

<p align="center">
  <a href="#features"><b>核心特性</b></a> &nbsp;·&nbsp;
  <a href="#quick-start"><b>快速上手</b></a> &nbsp;·&nbsp;
  <a href="#compatibility"><b>支持边界</b></a> &nbsp;·&nbsp;
  <a href="#security"><b>安全与校验</b></a> &nbsp;·&nbsp;
  <a href="#faq"><b>常见问题</b></a> &nbsp;|&nbsp;
  <a href="README.md">English</a> &nbsp;/&nbsp; <b>简体中文</b>
</p>

<h3 align="center">面向 Windows 11 多屏桌面的真实硬件亮度与对比度调节工具。<br>鼠标跟随热键 · 自研液态玻璃折射 · 免费、纯离线、零遥测。</h3>

<p align="center">
  <sub>免费闭源软件 · 免安装便携版（67.1 MiB） · SHA-256 校验 · Windows 11 24H2 / 25H2 (x64)</sub>
</p>

---

<a id="features"></a>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>鼠标指哪块，只调哪块真背光</h3>
      通过原生 <b>DDC/CI</b> 与笔记本 <b>WMI</b> 直接控制显示器硬件背光，不做发灰发雾的软件遮罩。按 <code>Alt + F11</code> / <code>Alt + F12</code>，只响应光标所在屏幕。
    </td>
    <td width="50%" valign="top">
      <h3>Windows 11 上的真液态玻璃</h3>
      自研 <b>D3D11 + HLSL + DirectComposition</b> 光学折射引擎。即便关闭 Windows 系统透明效果，仍保持晶透折射、曲边高光与拖拽流动折射。
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>托盘快控浮层与自定义显示组</h3>
      托盘左/右键统一开合紧凑快控浮层，按住空白区即可自由拖动；支持建立多屏显示组，按 <b>差值同步</b> 或 <b>等比同步</b> 联动调节。
    </td>
    <td valign="top">
      <h3>后台极低占用，零打扰</h3>
      后台静置冷待机内存仅约 <b>10 MiB</b>，关闭窗口后 GPU 占用 <b>0%</b>。无账号、无联网、无遥测、无广告。
    </td>
  </tr>
</table>

---

### 鼠标跟随硬件调光与折射屏显 HUD

<p align="center">
  <img src="assets/02_feature_hud_refraction.png" width="100%" alt="浮光 Lights 鼠标跟随硬件调光与液态玻璃折射屏显 HUD">
</p>

- **告别误调邻屏**：鼠标移到哪块屏幕，按 **`Alt + F11`**（调暗）或 **`Alt + F12`**（调亮），就只调节那一块屏幕的真实硬件背光。
- **长按平滑与跨屏跟随**：长按快捷键可连续平滑调节；按住期间鼠标移向旁边显示器会自动切换目标屏，松手即停。
- **克制的屏显样式**：提供「纯数字」与「20 格分段条」两种 HUD，支持自定义快捷键、步进幅度及三种目标屏策略。

---

### 紧凑托盘快控浮层与自定义显示组

<p align="center">
  <img src="assets/03_feature_tray_and_groups.png" width="100%" alt="浮光 Lights 托盘快控浮层拖拽折射与自定义显示组">
</p>

- **顺手的托盘交互**：托盘图标左键、右键统一开合紧凑液态玻璃快控浮层；按住空白区域可随意拖动，伴随实时玻璃折射。
- **多屏分组同步**：可按桌面布局自由编组，选择 **差值同步**（维持各屏原有亮度差）或 **等比同步**。
- **细节打磨**：内置正版 **OPPO Sans 4.0** 字体与原创「浮光折射（Prism Halo）」图标。

---

### 单列四页签设置与深浅自动玻璃调性

<p align="center">
  <img src="assets/04_feature_settings_dark_light.png" width="100%" alt="浮光 Lights 单列四页签设置主窗与深浅双色玻璃适配">
</p>

设置主窗采用克制的单列四页签结构，支持 **深色 / 浅色 / 自动适配** 三种玻璃调性：

| 页签 | 核心功能 |
| --- | --- |
| **逐屏** | 单屏亮度调节、屏幕亮度下限（`0 / 10 / 15 / 25%`）、锁定或禁用单屏、显式探测硬件对比度（`VCP 0x12`）与一键撤销 |
| **显示组** | 建立自定义多屏显示组，切换差值同步或等比同步 |
| **热键与屏显** | 自定义快捷键、调节步进、三目标屏策略、纯数字 / 20 格分段条 HUD、开机自启 |
| **诊断** | 查看硬件通道状态，一键导出诊断 JSON 用于反馈兼容性问题 |

---

<a id="quick-start"></a>

## 快速上手

1. 前往 [GitHub Releases](https://github.com/mohoomohoo/lights/releases/tag/v0.4.0) 下载 **`Lights-0.4.0-win-x64-portable.zip`**（67.1 MiB），建议配合 `SHA256SUMS.txt` 核对文件完整性。
2. 解压至任意固定目录，直接运行 **`Lights.exe`** 即可使用（免安装便携版，不写冗余安装项）。
3. 将鼠标移到目标屏幕，按默认热键 **`Alt + F11`** / **`Alt + F12`** 调节硬件亮度，或点击托盘图标展开快控浮层。

> **外接显示器提示**：使用前请先确认显示器自身 OSD 菜单中的 **DDC/CI** 已开启。

---

<a id="compatibility"></a>

## 支持边界与公测说明

浮光当前处于 `v0.4.0` 公测阶段，以下如实列出实测通过范围与已知限制：

| 项目 | 状态 | 说明 |
| --- | --- | --- |
| **系统与架构** | 已实测通过 | Windows 11 `24H2` / `25H2`（64 位 `win-x64`）；暂不支持 macOS 或 ARM64 设备 |
| **常规 `0–100` 量程 DDC/CI 外接屏** | 已实测通过 | 已在 MSI、华硕 ROG 等外接显示器实机通过，需在显示器 OSD 菜单开启 `DDC/CI` |
| **Windows 笔记本内置屏（WMI）** | 公测验证中 | 已内置 WMI 硬件调光通道，正持续收集各品牌机型实测反馈 |
| **硬件对比度（`VCP 0x12`）** | 按需显式探测 | 在「逐屏」页签手动探测后开放并提供一键撤销；部分 HDR / OLED 色彩模式会锁定硬件对比度 |
| **非 `0–100` 原生量程显示器** | 实验性支持 | 部分特殊固件量程的显示器可能存在步进或上限偏差 |
| **扩展坞 / 转接线 / KVM / DisplayLink** | 存在硬件限制 | 部分中转设备会拦截 DDC/CI 通信指令，导致外接屏无法响应 |

---

<a id="security"></a>

## 安全、隐私与文件校验

- **纯离线、零遥测**：浮光不发起任何网络请求，不收集使用数据，无广告。所有配置仅保存在本地目录 `%LocalAppData%\Lights\`。
- **热键权限透明**：全局热键基于 `WH_KEYBOARD_LL` 仅在本地识别你绑定的快捷键组合，绝不记录、存储或上传任何按键内容。
- **Windows SmartScreen 提示**：当前为免费公测版，暂未购置商业代码签名证书。首次启动若弹出 Windows SmartScreen 拦截提示，在核对下载来源与 SHA-256 哈希后，点击 **「更多信息 → 仍要运行」** 即可。
- **SHA-256 校验值**（`v0.4.0`）：

```text
Lights-0.4.0-win-x64-portable.zip  ca9880510c7abc0738bfd6f9b0d7a2fae7c3b902a810708f122fde371c7d2d4b
Lights.exe                         74bffa6ceb6e07a19215527127b8ad86d50215a8a0e1948982f2704f49f46b76
```

```powershell
Get-FileHash .\Lights-0.4.0-win-x64-portable.zip -Algorithm SHA256
```

---

<a id="faq"></a>

## 常见问题

<details>
<summary><b>外接显示器调不动，或拖动滑块无响应怎么办？</b></summary>
<br>
1. 进入显示器机身 OSD 菜单，确认 <b>DDC/CI</b> 已开启。<br>
2. 若通过扩展坞、转接线、KVM 或 DisplayLink 连接，请尝试 DP / HDMI 直连排查——部分中转设备会拦截 DDC/CI 信号。<br>
3. 检查显示器是否处于会锁定背光或对比度的特定 HDR / OLED 色彩模式。<br>
如仍无响应，请在「诊断」页签一键导出诊断 JSON 并提交至 GitHub Issues。
</details>

<details>
<summary><b>浮光是开源软件吗？</b></summary>
<br>
不是。浮光是<b>免费闭源软件</b>，不公开业务源码，通过 GitHub Releases 免费分发独立便携版与 SHA-256 校验文件，并在 Issues 中收集兼容性反馈。
</details>

<details>
<summary><b>为什么硬件对比度默认不显示，需要先手动探测？</b></summary>
<br>
不同显示器固件对 <code>VCP 0x12</code> 的实现差异较大，部分 HDR / OLED 模式会锁定对比度或返回异常值。在「逐屏」内采用显式探测加一键撤销，可避免误改你原本调好的画面观感。
</details>

<details>
<summary><b>如何彻底清理卸载？</b></summary>
<br>
浮光为免安装独立便携版。若曾开启开机自启，请先在「热键与屏显」中关闭开机自启，退出托盘程序后删除解压目录，并按需删除本地配置目录 <code>%LocalAppData%\Lights\</code> 即可。
</details>

---

## 提交兼容性反馈

不同品牌显示器、线材与笔记本的硬件通道差异较大，欢迎在 [GitHub Issues](https://github.com/mohoomohoo/lights/issues) 反馈实测情况或兼容问题，建议附带：

```text
- 系统版本：例如 Windows 11 24H2 / 25H2 (x64)
- 显示器 / 笔记本型号：
- 连接方式：DP / HDMI / Type-C 直连，或扩展坞 / 转接线 / KVM 型号
- 显示器状态：OSD 中是否已开启 DDC/CI，是否处于特定 HDR / OLED 模式
- 现象描述：实际行为与复现步骤
- 诊断文件：附上「诊断」页签一键导出的诊断 JSON
```

<p align="center">
  <br>
  <a href="https://github.com/mohoomohoo/lights/releases/tag/v0.4.0"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%20Lights%20v0.4.0-%E5%85%8D%E5%AE%89%E8%A3%85%E4%BE%BF%E6%90%BA%E7%89%88%20(67.1%20MiB)-0078D6?style=for-the-badge" height="40" alt="下载 Lights v0.4.0"></a>
</p>
