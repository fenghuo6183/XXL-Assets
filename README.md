# XXL素材库

<div align="center">
  <img src="preview/封面.png" alt="XXL素材库：XXL v1.7.3 图片素材整理" width="100%">
</div>

**XXL v1.7.3** 的客户端素材整理：6,397 张图片素材、一份可搜索的素材索引、登录和更新的界面文案，以及 5 个公开 GitHub 项目的模板与流程。

- 对应游戏版本：XXL `ver.1.7.3` / `IAR17312` / `BD202612292006`
- 采集环境：MuMu 模拟器 Android 15，竖屏 1080×1920
- 整理日期：2026-12-31
- 配套项目：[MaaXXL](https://github.com/fenghuo6183/MaaXXL)，一个用 Rust 写的 Windows x64 桌面小助手

## 先看几张图

下面的图是从这份资料里挑出来的抽样，用于快速预览内容。

**主页背景与场景原画**

![主页背景与场景原画](preview/主页背景.png)

**头像与头像框**

![头像与头像框](preview/头像与头像框.png)

**游戏道具与图标**

![游戏道具与图标](preview/道具图标.png)

**活动与签到横幅**

![活动与签到横幅](preview/活动横幅.png)

**公开模板抽样**

![公开模板抽样](preview/公开素材库_启动模板.png)

**图片素材抽样**

![图片素材抽样](preview/游戏贴图抽样.png)

## 想找什么，从这里开始

| 想找什么 | 去哪看 |
| --- | --- |
| 游戏原图：头像、背景、道具、活动图、UI 贴图 | 直接点开下面的 [图片素材目录](#图片素材目录)，按分类一张张翻 |
| 按名字、分组或原始路径搜某张图 | [`素材索引.csv`](素材索引.csv) |
| 其他作者的模板、启动流程和流水线 JSON | `公开素材库_5仓库.zip` |
| 登录、更新、网络报错文案 | [`error_messages.zh-CN.txt`](error_messages.zh-CN.txt) |
| 先过一眼预览 | [`preview/`](preview/) |

## 怎么用

1. **只想翻图**：不用再解压分卷了，图片已经按分类摊在仓库目录里。在 GitHub 上直接点进下表的目录就能看；想一次搬到本地，可以整仓克隆，或者只拉自己关心的目录：

   ```powershell
   git clone --depth 1 --filter=blob:none --sparse https://github.com/fenghuo6183/XXL-Assets.git
   cd XXL-Assets
   git sparse-checkout set avatar item background preview
   ```

2. **想按名字找图**：用 Excel 或文本编辑器打开 `素材索引.csv` 搜关键词。`相对路径（图片素材）` 一列保留的是整理前的原始分组路径，和仓库里的新目录名不完全一样，按文件名搜最准。
3. **想做模板**：解压 `公开素材库_5仓库.zip`，先看 `Higanoneko-MAAXXL/assets/resource/base/pipeline/startup.json`（含 63 个启动节点）和它引用的 518 张模板，能少走不少弯路。想自己截图做模板时，建议重新从当前版本的实机画面采集，尽量选稳定、不带倒计时和可变文字的区域；图片素材更适合当美术参考和定位素材。
4. **想对报错文案**：打开 `error_messages.zh-CN.txt` 直接搜。文案来自 APK 的 zh-CN 本地化表，带 `{0}` / `{1}` 占位符的条目保留原样；个别前导 `n` 是换行标记残留，实际显示以游戏画面为准。

## 图片素材目录

一共 6,397 张 PNG（2,889 张贴图与 3,508 张精灵，约 702 MB），按用途和界面模块分好了目录：

| 目录 | 数量 | 里面是什么 |
| --- | ---: | --- |
| [`avatar/`](avatar/) | 672 | 角色头像 |
| [`avatar-frame/`](avatar-frame/) | 108 | 头像框 |
| [`item/`](item/) | 1,176 | 道具与物品图标 |
| [`background/player/`](background/player/) | 134 | 角色 / 玩家背景 |
| [`background/title/`](background/title/) | 134 | 标题与加载背景 |
| [`background/home/`](background/home/) | 262 | 主页背景与场景图 |
| [`banner/`](banner/) | 124 | 活动与签到横幅 |
| [`help/`](help/) | 126 | 帮助页配图 |
| [`localization/`](localization/) | 65 | 本地化界面图片 |
| [`firstpack/`](firstpack/) | 47 | 首包启动相关图片 |
| [`ui/`](ui/) 其他模块 | 2,121 | `battle/`、`home/`、`event/`、`gacha/`、`mall/`、`music/`、`stage/`、`guild/`、`role/` 等 58 个界面模块目录 |
| [`ui/character/`](ui/character/) | 755 | 角色相关界面素材，按 `csXXXXX` 分成 284 个子目录 |
| [`ui/prefab/`](ui/prefab/) | 71 | 各页面预制件截图，按页面名分成 35 个子目录 |
| [`ui/yiff/`](ui/yiff/) | 602 | 成人向角色立绘，按角色分成 57 个子目录，请自行斟酌 |

相关版权归原权利人所有，详见文末「声明」。

## 公开模板与流程（zip 里的 5 个仓库）

| 目录 | 来源 | 文件数 | 内容 | 许可 |
| --- | --- | ---: | --- | --- |
| `Higanoneko-MAAXXL` | https://github.com/Higanoneko/MAAXXL | 887 | 非官方 MaaFramework XXL 日常助手；518 张模板 + 1 张 logo + `pipeline/` JSON（`startup.json` 含 63 个启动节点），支持 9:16（720×1280、1080×1920）与五种语言 | MIT |
| `Higanoneko-MXXLA` | https://github.com/Higanoneko/MXXLA | 51 | MaaFramework 脚手架 | MIT |
| `Kilohoflipped-MaaGeikomi` | https://github.com/Kilohoflipped/MaaGeikomi | 74 | MaaFramework 脚手架 + 插件，含 2 张 XXL 图片 | MIT（LICENSE 注明基于 MaaXYZ 模板；GitHub API 标 NOASSERTION） |
| `da-fu-ni-MAAXXL` | https://github.com/da-fu-ni/MAAXXL | 48 | MaaFramework 脚手架 | MIT |
| `TimerC60-MaaXXL-` | https://github.com/TimerC60/MaaXXL- | 3 | 仅 CREDITS / LICENSE / README | AGPL-3.0 |

压缩包保留了各仓库原来的目录结构与 LICENSE，没有 `.git`、缓存和临时文件。使用时请遵守各上游仓库的许可。

## 登录 / 更新错误文案

完整内容见 [`error_messages.zh-CN.txt`](error_messages.zh-CN.txt)，随手列几条：

- 启动与更新：「检查版本失败」「无法取得更新位置」「无法取得更新列表」「侦测到新版本，请前往官网下载」「请至官网下载最新版本重新安装」「更新错误，请重新启动游戏」
- 网络与代理：「网络连线不稳定，请稍后重试。」「网络连接检测失败…」「代理服务器连线失败，将尝试重新建立连线。」「下载错误」「更新档案储存失败，请确认装置的可用空间是否用尽」
- 更新确认与空间不足：含 `{0}` / `{1}` 占位符的更新提示与容量不足提示
- 服务器 / 地区：「服务器现正维护中，请至官方网站查看最新信息。」「连线失败，您所在的国家/地区不在我方游戏服务范围。」

## 用的时候记一下

- 图片素材与界面文案版权归原权利人所有，仅用于学习和交流；如权利人提出异议，会立即下架相关内容。
- 游戏更新后，界面、文字和布局都可能变化，旧模板可能需要重新采集；图片素材是美术原料，做图像识别时优先使用当前版本的实机画面。
- 5 个公开项目请按各自 LICENSE 使用（MIT / AGPL-3.0，详见压缩包内 LICENSE）。
- 如果你想看 MaaXXL 的登录弹窗模板与真机帧核验记录，可以翻 [docs/LOGIN_POPUPS.md](https://github.com/fenghuo6183/MaaXXL/blob/main/docs/LOGIN_POPUPS.md)。

## 声明

本项目所有静态资源，版权均属于 XXL 游戏权利方所有，仅用于学习和交流，侵删。公开模板与流程保留各上游仓库原有许可。

## 最后

这份库能攒起来，得谢谢 Higanoneko、Kilohoflipped、da-fu-ni、TimerC60 几位作者把模板和流程公开出来，也谢谢每一个愿意把踩过的坑记下来的人。

如果发现目录、索引或链接有问题，直接开个 issue 就行。
