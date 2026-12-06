# DoubaoKey — 豆包语音自动按键 · MicYou 原生插件

[![runtime](https://img.shields.io/badge/runtime-native-blue)](https://github.com/MicYou-Dev/MicYou)
[![platform](https://img.shields.io/badge/platform-Windows%20x86__64-lightgrey)](#)
[![license](https://img.shields.io/badge/license-Unlicense-green)](LICENSE)

对着手机说话，插件自动**按住右 `Alt` 单键**（豆包 Windows 版「按住右 Alt 说话」的语音输入快捷键），说完自动松开。配合 MicYou 把手机当麦克风时，**免提完成语音输入**，不用手碰键盘。

> **v1.0.1 重要修正**：豆包 Windows 版绑定的是**右 Alt**（`VK_RMENU`），**左 Alt 不触发**。v1.0.0 误用了左 Alt，已修正。

## 与微信输入法版的区别

| | 原版 VoiceKey | 本版 DoubaoKey |
| --- | --- | --- |
| 目标输入法 | 微信输入法 / 搜狗 | 豆包输入法 |
| 默认按键 | `Ctrl+Win` 组合键 | **右 `Alt` 单键**（`ralt`） |
| 插件 ID | `dev.denlist.voicekey` | `dev.zzzzzy2k.doubaovoicekey` |
| 核心机制 | 音频电平 VAD + `SendInput` 按住/松开 | 完全一致（只换默认键） |

本项目参考 [MicYou-VoiceKey](https://github.com/Denlist/MicYou-VoiceKey)（Unlicense）改造，保留其 ABI、VAD 与保险机制。

## 解决什么问题

MicYou 把手机变成电脑麦克风后，想用豆包输入法的语音输入，通常要手动「按住右 Alt」——但你正在看屏幕/说话，腾不出手。DoubaoKey 检测到有语音（电平超过阈值）就替你按住右 Alt，静音后替你松开，完全模拟「按住说话」。

## 功能

- 🎙️ **真实按住说话**：检测到语音 → 按住右 Alt → 静音 → 松开，与豆包输入法语义一致。
- ⌨️ **只按右 Alt 单键**：默认绑定 `ralt`（`VK_RMENU`），不按 Ctrl/Win/Shift，不碰组合键；面板仍可为其他输入法改绑。
- 📊 **实时电平条 + 状态灯**：面板实时显示当前电平、是否在按住。
- 🔒 **保险机制**：最短/最长按住时长、静音超时、设备断开自动松开——绝不卡键。
- 🔇 **不改动音频**：`kind=utility`，只读取音频电平做触发，不进入 DSP 链，不影响音质。

## 安装

### 方式一：插件市场
在 MicYou 的插件市场里搜索 **DoubaoKey** 安装。

### 方式二：手动导入
1. 下载本仓库 [Releases](https://github.com/zzzzzy2k/MicYou-VoiceKey-Doubao/releases) 里最新的 `plugin.zip`（由 CI 从源码自动构建）。
2. 用 MicYou 的「从文件安装插件」导入。

> **⚠️ 安装/启用后必须重启 MicYou。** `micyou-cli plugin enable` 只写状态文件，不会通知正在运行的进程重新加载插件。
> 判断是否成功：日志 `%LOCALAPPDATA%\com.lanrhyme.micyou\logs\MicYou.log` 中出现
> `[dev.zzzzzy2k.doubaovoicekey] DoubaoKey 已启动：绑定=ralt 模式=按住右 Alt 说话`，且 `doubaokey.dll` 被 MicYou 进程占用。

## 使用

1. 安装并重启 MicYou 后，打开插件页里的 **DoubaoKey** 面板。
2. 确认「绑定按键」显示为 **右 Alt**（豆包 Windows 版「按住右 Alt 说话」）。如果不是，点「恢复右 Alt」再「保存设置」。
3. 对着手机说话，观察电平条是否超过黄色阈值线；插件会自动按住/松开右 Alt。
4. 若误触发或反应迟钝，调整「语音电平阈值」「静音判定」等参数，点「保存设置」。

## 面板参数

| 参数 | 说明 | 默认 |
| --- | --- | --- |
| `enabled` | 启用插件 | `true` |
| `keys` | 触发按键，豆包版默认右 Alt | `ralt` |
| `threshold` | 语音电平阈值（0–1），越低越灵敏 | `0.008` |
| `silenceMs` | 静音多久判为说完（ms） | `1000` |
| `minHoldMs` | 最短按住时长（防抖，ms） | `700` |
| `maxHoldMs` | 最长按住时长（保险，ms） | `60000` |
| `startDelayMs` | 检测到语音后延迟多久按下（ms） | `40` |
| `cooldownMs` | 松开后这段时间内忽略新语音，防止尾音二次触发（ms） | `400` |
| `injectMode` | 按键注入方式：`vk` 虚拟键码 / `scan` 扫描码 | `vk` |
| `onlyWhenStreaming` | 仅在音频流活动中才触发（默认关，避免首字被吞） | `false` |

## 常见问题

**Q：豆包输入法没反应？**
① 确认豆包 Windows 版设置里的语音快捷键是「右 Alt」（左 Alt 不触发；v1.0.0 的旧版就是这里错了）；② 若开了「全局唤起语音」，终端/任意界面都能用；③ 确认插件面板按键显示 `右 Alt`；④ 点面板「测试按住一次」，看状态灯是否亮起；⑤ 确认已重启 MicYou，日志里有 `DoubaoKey 已启动`。

**Q：终端 / cmd / PowerShell 里能用吗？**
插件本身是全局注入，不挑窗口。但豆包输入法需 v0.9.3+ 并开启「全局唤起语音」，才能不切输入法直接出语音条；Windows Terminal 基本可用，老 conhost（cmd.exe）对输入法支持差。另外 Emacs/tmux/readline 会把 Alt 当 Meta 前缀，可能冲突。

**Q：为什么按左 Alt 没反应？**
豆包 Windows 版只绑定右 Alt（`VK_RMENU`），左 Alt 不触发。v1.0.0 误用了左 Alt，v1.0.1 已修正。若你在豆包设置里改成了「右 Alt + 空格」或「Ctrl+Win」，请在面板重新录入对应按键。

**Q：容易误触发 / 一直按住？**
默认已调偏灵敏。若噪声环境误触发，把 `threshold` 从 `0.008` 逐步提到 `0.015`～`0.02`；若仍嫌触发慢，可降到 `0.005` 或把 `startDelayMs` 设为 `0`（约 30ms 轮询即响应）。

**Q：说完了不松开？**
调小 `silenceMs`。若你常在句中停顿，可适当调大 `minHoldMs` 避免瞬断。

**Q：按键卡住不放？**
插件有 `maxHoldMs` 和「设备断开自动松开」双重保险，正常不会卡。若异常，禁用再启用插件即可复位。

## 技术说明

- 原生 C 插件，Win32 `SendInput` 注入单键 `VK_RMENU`（右 Alt，扩展键带 `KEYEVENTF_EXTENDEDKEY`），`kind=utility` 不进 DSP 链。
- 通过宿主提供的 `set_interval(30ms)` 轮询 `audio_state().inputLevel` 做 VAD，只读电平、不碰音频数据。
- 触发链刻意不依赖 `streaming` 标志（默认 `onlyWhenStreaming=false`）：该标志在 MicYou 里可能延迟或抖动，会吞掉一句话的头几个字。
- ABI：`MPL_ABI_VERSION=1` / `MPL_API_VERSION=2`，`micyou_plugin_abi.h` 与宿主 Rust crate 布局一致。

## 本地构建（zig，无需 MSVC）

```powershell
# DLL
zig cc -target x86_64-windows-gnu -shared -O2 -Wall -Wextra `
    -o out\dev.zzzzzy2k.doubaovoicekey\doubaokey.dll src\voicekey.c -Isrc

# 冒烟测试（复刻宿主加载链 + 假宿主注入验证）
zig cc -target x86_64-windows-gnu -municode -O2 -o dist\loadprobe.exe test\loadprobe.c -Isrc
zig cc -target x86_64-windows-gnu -municode -O2 -o dist\hostsim.exe  test\hostsim.c  -Isrc
.\dist\loadprobe.exe            # RESULT: PASS
.\dist\hostsim.exe              # RESULT: PASS（且只注入右 Alt 0xA5）
```

## 自动构建与发布

`.github/workflows/release.yml`：推 `v*` 标签时 CI 用 zig 从源码交叉编译 `doubaokey.dll`、打包 `plugin.zip`，自动创建 Release 上传 `plugin.zip` 与 `plugin.json`。详见 [PUBLISH.md](PUBLISH.md)。

## 目录结构

```
MicYou-VoiceKey-Doubao/
├─ .github/workflows/release.yml   # CI：打 tag 自动构建并发布 Release
├─ plugin.json                     # MicYou 插件清单（keys=ralt）
├─ panel.html                      # 配置面板
├─ src/
│  ├─ voicekey.c                   # 插件主逻辑（C）
│  └─ micyou_plugin_abi.h
├─ scripts/preview.c + savepng.c   # 生成封面图
├─ test/
│  ├─ hostsim.c                    # 假宿主 + 键盘钩子，验证只按右 Alt (0xA5)
│  └─ loadprobe.c                  # 复刻 MicYou 原生加载校验链
├─ market/plugin/                  # 插件市场提交包（manifest + 源码，无二进制）
├─ LICENSE                         # Unlicense（沿用原项目许可）
└─ README.md
```

## 许可

本项目以 [Unlicense](LICENSE)（公有领域）发布；核心实现参考 MicYou-VoiceKey，同样为 Unlicense。
