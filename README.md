# EDIFIER Control

漫步者耳机的第三方控制 App，个人自用项目，**非漫步者官方应用**。名称与图标涉及漫步者品牌，请勿在境内公开分发安装包。如有侵权，就是孩子不懂事vibe着玩的我立马删库跑路一条龙。

## 功能

- 降噪模式、音效、场景模式切换
- 左右耳和充电盒电量（读不到充电盒时显示上次的值）
- 环境声档位调节（-3 到 +3，仅 LolliPods Pro 5）
- 192 个型号可选，LolliPods Pro 5 置顶
- Miuix 界面与液态玻璃效果，可调模糊、折射、底色浓度、色散
- 背景：纯色、渐变或相册图片
- 深色模式、动态配色、主题色
- 通信日志（可复制）

## 支持情况

| 项目 | 说明 |
|---|---|
| LolliPods Pro 5 | 唯一经过真机验证的型号（协议功能在早期版本验证） |
| 其他型号 | 未验证；连接后按耳机回包识别功能组，音效组可手动选择（其他我没设备验证不了，如果连接其他设备降噪模式未出现的话有人用这个项目了就会修） |
| 仅 BLE 的型号、旧版协议 | 不支持 |
| 系统 | Android 8.0 及以上，仅 arm64-v8a |
| 液态玻璃 | Android 13 及以上，低版本显示半透明样式 |

型号列表中的耳机/音箱是按名称筛选的，可能有遗漏或误留。

## 使用

1. 在系统蓝牙设置中配对耳机。
2. 打开 App，选择型号，点“连接”，授予“附近设备”权限，选中耳机。
3. 在底栏切换“降噪 / 音效 / 场景模式”。

注意：单耳佩戴时 LolliPods Pro 5 只能使用“降噪关”和“环境声”。耳机没有反应时，可在设置里尝试“负载加密”，并复制日志排查。

## 用 GitHub Actions 编译

1. 仓库中放入 `LolliControl.zip`（或直接放源码）。
2. 将 `build.yml` 放到 `.github/workflows/build.yml`。
3. 打开 Actions，手动运行 “Build APK”。
4. 下载产物 `LolliControl-release`，解压后安装。

安装包用 CI 机器的调试密钥签名，每次编译的签名通常不同，更新前需要卸载旧版（设置会丢失）。

## 构建环境

| 组件 | 版本 |
|---|---|
| JDK | 21 |
| Gradle | 9.7.1 |
| Android Gradle Plugin | 9.4.1 |
| Kotlin | 2.4.20 |
| compileSdk / targetSdk / minSdk | 37 / 34 / 26 |
| Miuix | 0.9.4 |

release 版开启了 R8 压缩、优化、混淆和资源缩减。排查闪退需要 `app/build/outputs/mapping/release/mapping.txt`。

## 代码结构

`app/src/main/java/com/example/lollicontrol/`

| 文件 | 内容 |
|---|---|
| `MainActivity.kt` | 页面与设置 |
| `Controller.kt` | 蓝牙连接与状态 |
| `Protocol.kt` | 指令封包与解析 |
| `Tables.kt` | 型号和功能组数据 |
| `GlassUi.kt` | 玻璃卡片、按钮、弹窗、背景 |
| `glass/` | 液态玻璃底栏与着色器 |

通信方式为经典蓝牙 SPP，协议来自对官方 App 部分代码的静态分析。

## 第三方代码

`glass/` 目录改自 [compose-miuix-ui/miuix](https://github.com/compose-miuix-ui/miuix) v0.9.4 示例（Apache-2.0，见 `LICENSE-miuix-example.txt`），其中部分改编自 [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass)（Apache-2.0）。

## Functions to be implemented

1.官方app的耳机操控设置
2.LDAC相关设置
3.压感灵敏度设置
4.耳机提示音设置
5.手动关机&定时关机
6.佩戴检测功能
（更新：最新版release在lollipro5上基本实现了上述功能）
