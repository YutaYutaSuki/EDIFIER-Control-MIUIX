<div align="center">

# 🎧 EDIFIER Control ✨

### 把漫步者耳机的遥控器，装进一块液态玻璃里 🫧

![platform](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![arch](https://img.shields.io/badge/ABI-arm64--v8a-orange)
![ui](https://img.shields.io/badge/UI-Miuix%200.9.4-FF6A00)
![glass](https://img.shields.io/badge/Liquid%20Glass-Android%2013%2B-8A7CFF)
![models](https://img.shields.io/badge/型号-192-ff69b4)
![status](https://img.shields.io/badge/个人自用-非官方-lightgrey)

**🔇 降噪 · 🎚️ 音效 · 🎮 场景 · 🔋 电量 · 🕹️ 操控 · 💎 LDAC · ⏱️ 定时关机**

</div>

---

> ⚠️ 这是**个人自用**的第三方控制 App，**不是漫步者官方应用**。名称与图标涉及漫步者品牌，请勿公开分发安装包。

## 🌈 一眼看懂

```
┌──────────────────────────────┐
│ ⟨更多功能⟩  EDIFIER Control  ⟨设置⟩ │  ← 玻璃顶栏
├──────────────────────────────┤
│ 型号 LOLLI PRO 5 ✅ 已验证      │
│ 左耳 87%  右耳 85%  充电盒 100% │
│                              │
│  ( 自适应降噪 )                │
│  ( 深度降噪   )                │  ← 一键切换
│  ( 环境声     )                │
│                              │
│ ╭──────────────────────────╮ │
│ │ 🔇降噪   🎚️音效   🎮场景    │ │  ← 液态玻璃底栏
│ ╰──────────────────────────╯ │
└──────────────────────────────┘
```

## 🎛️ 主要功能

| | 功能 | 说明 |
|---|---|---|
| 🔇 | 降噪模式 | 自适应 / 深度 / 舒适 / 防风噪 / 环境声 / 关闭，按型号自动列出 |
| 🎚️ | 音效 | EQ 预设一键切换 |
| 🎮 | 场景模式 | 游戏、音乐等场景 |
| 🔋 | 电量 | 左右耳 + 充电盒，读不到时显示上次的值 |
| 🌬️ | 环境声档位 | -3 到 +3（仅 LolliPods Pro 5） |
| 📱 | 192 个型号 | 下拉选择，LolliPods Pro 5 置顶，切换后选项自动刷新 |
| 📜 | 通信日志 | 一键复制，排查问题很方便 |

## 🧩 更多功能页 `（未在真机验证）`

首页左上角「更多功能」：

- 🕹️ **操控设置** — 左 / 右耳 × 按压 2 下 / 3 下 / 长按（Lolli Pro 2 无长按），可选上一曲、下一曲、音量加减、降噪模式（循环项最多勾 3 个）、场景模式、唤醒语音助手
- 💎 **LDAC** — 96kHz / 44.1·48kHz / 关闭（修改后耳机会断开重连）
- 👆 **压感灵敏度**、🔔 **提示音量** — 滑条调节
- ⏻ **手动关机**、⏱️ **定时关机** — 10 / 20 / 30 分钟、1 / 1.5 小时
- 👂 **佩戴检测** — 摘下暂停 · 戴上播放 / 无动作 / 关闭

> 指令来自对官方 App 的静态分析，不同型号的功能码可能不同；读不到的项目会显示「未读取」。

## 🫧 液态玻璃工坊

整个界面都是玻璃：顶栏、卡片、按钮、弹窗、底栏，**全部可调**。

| 🔧 参数 | 🎨 质感 | 🧠 智能 |
|---|---|---|
| 模糊 | 着色（主题色 / 白 / 黑 / **背景图主色**） | 深浅色分别保存 |
| 折射 | 噪点颗粒 | 按时间自动切换（6:00–18:00） |
| 底色浓度（透明度） | 边缘高光 无/细/中/粗 | 性能模式：低端机优化 / 省电时关闭 |
| 色散强度 | 阴影 | 分元素开关，底栏可单独一套参数 |
| 圆角 | 按下发光 | 滑动切页时底栏变透明 |

🎁 还有：**四个内置预设**（默认 / 通透 / 磨砂 / 强折射）、**我的预设**、**导入导出到剪贴板**、**一键恢复默认**，以及设置页顶部的 **实时预览块**——拖滑条时直接看效果。

🖼️ 背景可选 纯色 / 渐变（可缓慢流动）/ 相册图片。
🌗 深色模式 · 🎨 Monet 动态配色 · 🔑 自选主题色。

## ✅ 支持情况

| 项目 | 说明 |
|---|---|
| 🥇 LolliPods Pro 5 | 唯一经过真机验证的型号 |
| 🥈 Lolli Pro 2 | 功能组按官方 App 截图对照内置，未真机验证 |
| 🧪 其他型号 | 未验证；连接后按回包识别功能组，识别不到可对照官方 App 手动选择 |
| 🚫 仅 BLE 型号、旧版协议 | 不支持 |
| 📱 系统 | Android 8.0+，仅 arm64-v8a |
| 🫧 液态玻璃 | Android 13+，低版本退回半透明样式 |

## 🚀 使用

1. 🔗 在系统蓝牙里配对耳机
2. 📲 打开 App → 选型号 → 点「连接」→ 授予「附近设备」权限 → 选中耳机
3. 👆 底栏切换 降噪 / 音效 / 场景模式

💡 单耳佩戴时 LolliPods Pro 5 只能用「降噪关」和「环境声」。没反应？试试设置里的「负载加密」，并复制日志排查。

## 🏗️ 用 GitHub Actions 云端编译

1. 把 `LolliControl.zip`（或源码）放进仓库
2. 把 `build.yml` 放到 `.github/workflows/build.yml`
3. 打开 Actions，手动运行 **Build APK**
4. 下载产物 `LolliControl-release`，解压安装

🔏 安装包用 CI 的调试密钥签名，每次编译签名通常不同，更新前需卸载旧版（设置会丢失）。

## 🧰 构建环境

| 组件 | 版本 |
|---|---|
| JDK | 21 |
| Gradle | 9.7.1 |
| Android Gradle Plugin | 9.4.1 |
| Kotlin | 2.4.20 |
| compileSdk / targetSdk / minSdk | 37 / 34 / 26 |
| Miuix | 0.9.4 |

release 版开启 R8 压缩、优化、混淆和资源缩减；排查闪退需要 `app/build/outputs/mapping/release/mapping.txt`。

## 🗂️ 代码地图

`app/src/main/java/com/example/lollicontrol/`

| 文件 | 内容 |
|---|---|
| `MainActivity.kt` | 页面与设置 |
| `Controller.kt` | 蓝牙连接与状态 |
| `Protocol.kt` | 指令封包与解析 |
| `Features.kt` | 更多功能的指令与数据格式 |
| `GlassConfig.kt` | 玻璃设置：保存、分套、预设、导入导出 |
| `GlassUi.kt` | 玻璃卡片、按钮、弹窗、背景 |
| `Tables.kt` | 型号与功能组数据 |
| `glass/` | 液态玻璃底栏与着色器 |

📡 通信方式：经典蓝牙 SPP，协议来自对官方 App 部分代码的静态分析。

## 🙏 第三方代码

`glass/` 改自 [compose-miuix-ui/miuix](https://github.com/compose-miuix-ui/miuix) v0.9.4 示例（Apache-2.0，见 `LICENSE-miuix-example.txt`），其中部分改编自 [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass)（Apache-2.0）。

<div align="center">

— 愿你的降噪永远安静，环境声永远清晰 🎶 —

</div>
