# MaaXXL 素材库

XXL v1.7.3 游戏素材的整理版：包含解包图片（分卷 zip）、素材索引、登录/更新错误文案、公开 XXL 项目模板与预览图。不包含个人登录界面截图、账号凭据或可执行游戏本体。

- 对应游戏版本：XXL `ver.1.7.3` / `IAR17312` / `BD202612292006`
- 采集环境：MuMu 模拟器 Android 15，竖屏 1080×1920
- 整理日期：2026-12-31
- 配套项目：[MaaXXL](https://github.com/fenghuo6183/MaaXXL)（Rust Windows x64 桌面自动化工具）

## 目录

| 路径 | 内容 |
| --- | --- |
| [`game-images/`](game-images/README.md) | 全部 6,397 张解包游戏图片（6,397 个 PNG，约 733 MB 原始大小），按约 30 MB 分为 24 个 zip：`xxl_game_images_part01.zip` … `part24.zip`（共约 699 MB）。含头像、角色/玩家背景、事件 CG、主页背景、活动/卡池/帮助/本地化图片及全部 UI 贴图 |
| [`素材索引.csv`](素材索引.csv) | 6,397 张 PNG 的索引：来源、分组、类型、名称、宽高、相对路径、PathID、Bundle；UTF-8 BOM；相对路径与压缩包内目录一一对应 |
| `公开素材库_5仓库.zip` | 5 个公开 GitHub XXL / MaaFramework 项目的源码、模板与流水线 JSON，共 1,063 个文件（约 9.0 MB） |
| [`error_messages.zh-CN.txt`](error_messages.zh-CN.txt) | 从 APK 本地化表整理的 v1.7.3 简体中文登录 / 更新 / 网络报错文案 |
| [`preview/`](preview/) | 两张抽样预览图：[公开模板](preview/公开素材库_启动模板.png)、[游戏贴图](preview/游戏贴图抽样.png)（均为非个人界面截图） |

## 游戏图片素材（24 个分卷）

每个分卷约 20–30 MB，内容为原始解包 PNG（Texture2D / Sprite），保留原分组目录。把全部分卷解压到同一目录即可得到 `device_ui/`、`device_home_background/`、`device_localization/`、`apk_firstpack/` 四个来源目录；分卷清单、大小与 SHA-256 见 [`game-images/README.md`](game-images/README.md)。

主要包括：

- 头像与头像框：`ui_single_avatar_assets_all/`（672 张）、`ui_single_avatarframe_assets_all/`（108 张）
- 角色 / 玩家背景 / 事件 CG：`ui_single_playerbg_assets_all/`、`ui_single_hcg_assets_all/`、`ui_yiff_assets_all/`、`ui_event_assets_all/` 等
- 主页背景与本地化活动/帮助图：`device_home_background/`、`device_localization/`、`ui_gacha1_assets_all/`、`ui_gacha2_assets_all/`、`ui_bbq_assets_all/` 等
- 其余全部游戏内可见的 UI、道具、按钮、战斗、场景与效果贴图

这些文件来自游戏安装包与设备端 Addressables bundle 的原始贴图/精灵，不含个人登录界面截图，也不含可执行代码。游戏美术与 UI 素材版权归游戏权利方所有，请仅用于个人学习 / 自动化研究，不要商用或二次分发。

## 公开素材库（zip 内 5 个仓库）

| 目录 | 来源 | 文件数 | 内容 | 许可 |
| --- | --- | ---: | --- | --- |
| `Higanoneko-MAAXXL` | https://github.com/Higanoneko/MAAXXL | 887 | 非官方 MaaFramework XXL 日常助手；518 张模板 + 1 张 logo + `pipeline/` JSON（`startup.json` 含 63 个启动节点），支持 9:16（720×1280、1080×1920）与五种语言 | MIT |
| `Higanoneko-MXXLA` | https://github.com/Higanoneko/MXXLA | 51 | MaaFramework 脚手架 | MIT |
| `Kilohoflipped-MaaGeikomi` | https://github.com/Kilohoflipped/MaaGeikomi | 74 | MaaFramework 脚手架 + 插件，含 2 张 XXL 图片 | MIT（LICENSE 注明基于 MaaXYZ 模板；GitHub API 标 NOASSERTION） |
| `da-fu-ni-MAAXXL` | https://github.com/da-fu-ni/MAAXXL | 48 | MaaFramework 脚手架 | MIT |
| `TimerC60-MaaXXL-` | https://github.com/TimerC60/MaaXXL- | 3 | 仅 CREDITS / LICENSE / README | AGPL-3.0 |

压缩包保留各仓库原始目录结构与 LICENSE；无 `.git`、缓存和临时文件。使用时请遵守各上游仓库许可。

## 登录 / 更新错误文案（节选）

完整内容见 [`error_messages.zh-CN.txt`](error_messages.zh-CN.txt)：

- 启动与更新：「检查版本失败」「无法取得更新位置」「无法取得更新列表」「侦测到新版本，请前往官网下载」「请至官网下载最新版本重新安装」「更新错误，请重新启动游戏」
- 网络与代理：「网络连线不稳定，请稍后重试。」「网络连接检测失败…」「代理服务器连线失败，将尝试重新建立连线。」「下载错误」「更新档案储存失败，请确认装置的可用空间是否用尽」
- 更新确认与空间不足：含 `{0}` / `{1}` 占位符的更新提示与容量不足提示
- 服务器 / 地区：「服务器现正维护中，请至官方网站查看最新信息。」「连线失败，您所在的国家/地区不在我方游戏服务范围。」

文案提取自 APK 的 `localization-local_assets_all.bundle` zh-CN 本地化表；带占位符的条目保留原样，个别前导 `n` 是换行标记残留，实际显示以游戏画面为准。

## 使用建议

1. 需要 MaaFramework 现成模板 / 启动流水线：解压 `公开素材库_5仓库.zip`，优先看 `Higanoneko-MAAXXL/assets/resource/base/pipeline/startup.json`。
2. 找游戏原始贴图：按 [`素材索引.csv`](素材索引.csv) 的 `名称` / `分组` 筛选（例如头像看 `ui_single_avatar_assets_all`，玩家背景看 `ui_single_playerbg_assets_all`，事件 CG 看 `ui_single_hcg_assets_all`），再从 `game-images/` 的 24 个分卷中解压取得对应 PNG。
3. 做模板识别：解包贴图是美术原料，应优先使用当前版本实际画面截图并避开动态文字 / 倒计时；游戏 UI 会随版本变动。
4. MaaXXL 登录弹窗模板（`assets/login/`）与真机帧核验记录见 MaaXXL 仓库的 [docs/LOGIN_POPUPS.md](https://github.com/fenghuo6183/MaaXXL/blob/main/docs/LOGIN_POPUPS.md)；离线版 1.7.3 新弹窗原始截图只在本地保存，不随公开目录发布。

## 说明

公开仓库内容来自各自 GitHub 项目（MIT / AGPL-3.0，详见压缩包内 LICENSE）；游戏解包素材版权归游戏权利方所有。本仓库仅做素材整理与索引，不包含可执行游戏本体、个人登录界面截图或账号凭据。
