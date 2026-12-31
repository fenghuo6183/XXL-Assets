# XXL素材库

<div align="center">
  <img src="preview/封面.png" alt="XXL素材库：XXL v1.7.3 公开素材整理" width="100%">
</div>

做 MaaXXL 的时候，总要在「解包看看原图」「翻翻别人的流程」「找一句报错文案」之间来回折腾。后来干脆把顺手用得上的东西按类别收好，放在这里，省得每次从头翻。

这里是 **XXL v1.7.3 的公开素材整理**：有 6,397 张解包贴图、一份能搜的素材索引、登录和更新的报错文案，也有 5 个公开 GitHub 项目的模板与流程。不管你是来做 MaaFramework 模板、找美术参考，还是单纯想看看游戏里的资源，都可以慢慢翻。

- 对应游戏版本：XXL `ver.1.7.3` / `IAR17312` / `BD202612292006`
- 采集环境：MuMu 模拟器 Android 15，竖屏 1080×1920
- 整理日期：2026-12-31
- 配套项目：[MaaXXL](https://github.com/fenghuo6183/MaaXXL)，一个用 Rust 写的 Windows x64 桌面小助手

## 先看几张图

下面的图都是直接从这份素材里挑出来做的抽样，先看看大概长什么样。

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

**解包贴图抽样**

![游戏贴图抽样](preview/游戏贴图抽样.png)

## 想找什么，从这里开始

| 想找什么 | 去哪看 |
| --- | --- |
| 游戏原图：头像、背景、道具、活动图、UI 贴图 | [`game-images/`](game-images/README.md) 里的 24 个分卷 |
| 按名字、分组或 Bundle 搜某张图 | [`素材索引.csv`](素材索引.csv) |
| 其他作者的模板、启动流程和流水线 JSON | `公开素材库_5仓库.zip` |
| 登录、更新、网络报错文案 | [`error_messages.zh-CN.txt`](error_messages.zh-CN.txt) |
| 先过一眼预览 | [`preview/`](preview/) |

## 怎么用

1. **只想翻图**：把 `game-images/` 里的 24 个分卷解压到同一个目录，会还原出 `apk_firstpack/`、`device_home_background/`、`device_localization/`、`device_ui/` 四个目录。想找特定图片，用 Excel 或文本编辑器打开 `素材索引.csv` 搜关键词，`相对路径（图片素材）` 一列就是它在压缩包里的位置。分卷清单、大小和 SHA-256 在 [`game-images/README.md`](game-images/README.md)。
2. **想做模板**：解压 `公开素材库_5仓库.zip`，先看 `Higanoneko-MAAXXL/assets/resource/base/pipeline/startup.json`（含 63 个启动节点）和它引用的 518 张模板，能少走不少弯路。想自己截图做模板时，建议重新从当前版本的实机画面采集，尽量选稳定、不带倒计时和可变文字的区域；解包贴图更适合当美术参考和定位素材。
3. **想对报错文案**：打开 `error_messages.zh-CN.txt` 直接搜。文案提取自 APK 的 `localization-local_assets_all.bundle` zh-CN 本地化表，带 `{0}` / `{1}` 占位符的条目保留原样；个别前导 `n` 是换行标记残留，实际显示以游戏画面为准。

## 游戏图片素材（24 个分卷）

一共 6,397 张 PNG：2,889 张 Texture2D 加 3,508 张 Sprite，原始大小约 733 MB，按约 20–30 MB 切成 24 个 zip（合计约 699 MB），保留了解包时的分组目录。主要包括：

- 头像与头像框：`ui_single_avatar_assets_all/`（672 张）、`ui_single_avatarframe_assets_all/`（108 张）
- 角色 / 玩家背景 / 事件 CG：`ui_single_playerbg_assets_all/`、`ui_single_hcg_assets_all/`、`ui_event_assets_all/` 等
- 主页背景与本地化活动 / 帮助图：`device_home_background/`、`device_localization/`、`ui_gacha1_assets_all/`、`ui_gacha2_assets_all/`、`ui_bbq_assets_all/` 等
- 其余游戏内可见的 UI、道具、按钮、战斗、场景与效果贴图

这些文件来自游戏安装包与设备端 Addressables bundle 的原始贴图 / 精灵。**游戏美术与 UI 素材版权归游戏权利方所有，请仅用于个人学习 / 自动化研究，不要商用或二次分发。**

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

- 游戏美术与 UI 素材的版权归游戏权利方所有，这里只做整理，供个人学习与自动化研究使用，请不要商用或二次分发。
- 游戏更新后，界面、文字和布局都可能变化，旧模板可能需要重新采集；解包贴图是美术原料，做图像识别时优先使用当前版本的实机画面。
- 5 个公开项目请按各自 LICENSE 使用（MIT / AGPL-3.0，详见压缩包内 LICENSE）。
- 如果你想看 MaaXXL 的登录弹窗模板与真机帧核验记录，可以翻 [docs/LOGIN_POPUPS.md](https://github.com/fenghuo6183/MaaXXL/blob/main/docs/LOGIN_POPUPS.md)。

## 最后

这份库能攒起来，得谢谢 Higanoneko、Kilohoflipped、da-fu-ni、TimerC60 几位作者把模板和流程公开出来，也谢谢每一个愿意把踩过的坑记下来的人。

如果发现分卷、索引或链接有问题，直接开个 issue 就行。
