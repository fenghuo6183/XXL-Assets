# XXL 游戏图片素材分卷

本目录包含从 XXL v1.7.3 安装包与设备端 Addressables bundle 解包出的全部 6,397 张 PNG 贴图（2,889 张 Texture2D + 3,508 张 Sprite），按每卷约 30 MB 切成 24 个 zip 分卷，共约 699 MB。

这些是游戏本身的原始美术/UI 贴图（头像、角色/背景、活动、卡池、道具、按钮等），不是个人登录界面截图，也不含账号凭据。

## 解压方式

把 24 个分卷解压到**同一目录**即可还原如下目录结构（分卷之间互相补充，不需要单独改名）：

```
apk_firstpack/
device_home_background/
device_localization/
device_ui/
```

PowerShell 示例（在分卷所在目录执行）：

```powershell
1..24 | ForEach-Object { Expand-Archive -LiteralPath ("xxl_game_images_part{0:D2}.zip" -f $_) -DestinationPath . -Force }
```

逐个解压前可用下表 SHA-256 校验（`Get-FileHash <文件> -Algorithm SHA256`）。

| 分卷 | 文件数 | 解压后大小 | zip 大小 | SHA-256 |
| --- | ---: | ---: | ---: | --- |
| `xxl_game_images_part01.zip` | 140 | 29.7 MB | 29.7 MB | `0d215a37d328dbad343bc816b60a2aaafe1d08d1a53abd4246efac892eb23d87` |
| `xxl_game_images_part02.zip` | 101 | 30.0 MB | 30.0 MB | `f0d735eedeca485da36e3364cc4ebb75b814296842bda286999cf4038a4a203e` |
| `xxl_game_images_part03.zip` | 87 | 29.7 MB | 29.8 MB | `addb30655d582620f7b93d54bdde22dc20aedcb962b026d7f18f59356c550739` |
| `xxl_game_images_part04.zip` | 48 | 29.7 MB | 29.7 MB | `58ed8732ebb9d61a5cde8cff9a795777a17d125eaf229f3c2fbc9b492f14c060` |
| `xxl_game_images_part05.zip` | 68 | 29.5 MB | 29.4 MB | `058257752f52c8754b2c93434d0dfa5c22fe01f574c0cc48679451120b903293` |
| `xxl_game_images_part06.zip` | 33 | 29.5 MB | 29.4 MB | `7d61fa28cf83245d81f10f123a98fda522e0f9adb5acf7d1bb9a2b3e22f67f75` |
| `xxl_game_images_part07.zip` | 45 | 30.0 MB | 29.9 MB | `c8fbdfba5f86c92b14c745fac690d894f72181cc2e1742e9812873cf47a2a82a` |
| `xxl_game_images_part08.zip` | 32 | 29.7 MB | 29.7 MB | `be7ded6d47b39ec48e812b3c90d23398ddd2af4109c20c65aef6dd7fb8bfb71b` |
| `xxl_game_images_part09.zip` | 45 | 29.9 MB | 29.9 MB | `1c0ee191109bfa035c8646d28b147260cc46b755c556fc4a67c777271254c780` |
| `xxl_game_images_part10.zip` | 388 | 30.0 MB | 29.8 MB | `b3cce0a8c1f61241e8e7818f63b6e34cd1537bea869bb58ad7af86de9875b4a3` |
| `xxl_game_images_part11.zip` | 206 | 29.5 MB | 29.5 MB | `ffbc8e53db2656e4cb74db4a9465ba76af1edb600c3067ccba2779ede1fd4e76` |
| `xxl_game_images_part12.zip` | 120 | 28.8 MB | 28.8 MB | `2ea43d8465aaf29a5dd38d67e9f399b7c14ef9ba1d22fb18b71333eebf2ec872` |
| `xxl_game_images_part13.zip` | 513 | 25.0 MB | 25.0 MB | `caffc913164ec95136bf2b1277bd51572a984b5a7c59ec87811ab30836b017c2` |
| `xxl_game_images_part14.zip` | 192 | 29.9 MB | 29.9 MB | `4b3f72ab5ff0239ecbb8523db38e74e018cc05757c233f378b6fc447db3dfb77` |
| `xxl_game_images_part15.zip` | 402 | 30.0 MB | 30.0 MB | `fe68b4df08db008a1fa91cf5cb55c9c9a4bc6c8500f56b47fbe5aa8f1c212fce` |
| `xxl_game_images_part16.zip` | 447 | 30.0 MB | 30.1 MB | `9687f847d9e15a98588fe717f50d3d2dd3ed0873b031173aa5d29d0f95802802` |
| `xxl_game_images_part17.zip` | 276 | 30.0 MB | 30.1 MB | `9eeec0029fa5481b62d547ff4ec7e48e1a72d97cdcce9c1db2e80020a7ba2f54` |
| `xxl_game_images_part18.zip` | 187 | 30.0 MB | 30.0 MB | `a22a30c3bfe08c0fa35b4e79813e906148cb44e70dfb5e8b992c6092ea6fdcb6` |
| `xxl_game_images_part19.zip` | 413 | 29.7 MB | 29.7 MB | `84486a09d85ef0adcde311be21f1e478b1b45e8f41a7ba0b20d2cafeca92e9c8` |
| `xxl_game_images_part20.zip` | 831 | 30.0 MB | 30.1 MB | `a2cf82ff8a29904d93969ab535645ff3bad2ff5911c8f3e6c23570d99c0ab0d9` |
| `xxl_game_images_part21.zip` | 512 | 29.9 MB | 30.0 MB | `917f6a1c3855bba69271b9f78227c8292cb3cc019bac58ac0378ae262973f392` |
| `xxl_game_images_part22.zip` | 479 | 30.0 MB | 30.1 MB | `bb2ec966b482b064c1c35bf2d9cfd1398b15cac1bc8a1e1701032318cbf5016c` |
| `xxl_game_images_part23.zip` | 506 | 30.0 MB | 30.0 MB | `638a20f0bf2a4e5c4e6f321201d3d5d8197add727abaddbdfa527c84559b75e9` |
| `xxl_game_images_part24.zip` | 326 | 18.5 MB | 18.5 MB | `0310a2b47b32407abe3f5f29660f35efffa89dd742956db82ab44dcc3d700615` |

文件与分组对应关系见上一级目录的 [`素材索引.csv`](../素材索引.csv)：其中 `相对路径（图片素材）` 一列就是压缩包内的相对路径。

## 内容说明

- 头像：`device_ui/ui_single_avatar_assets_all/`（IP 系列 672 张）；头像框：`ui_single_avatarframe_assets_all/`
- 角色 / 玩家背景 / 事件 CG：`ui_single_playerbg_assets_all/`、`ui_single_hcg_assets_all/`、`ui_yiff_assets_all/` 等
- 主页与活动/卡池/剧情/帮助/本地化图片：`device_home_background/`、`device_localization/`、`ui_event_assets_all/`、`ui_gacha1_assets_all/`、`ui_gacha2_assets_all/` 等
- 其余全部游戏内可见的 UI 贴图、道具图标、战斗与场景资源均按原始分组保留

说明：PNG 为 Unity 原始贴图/精灵导出结果，保留原始尺寸与透明通道；游戏 UI 与美术素材版权归游戏权利方所有，请仅用于个人学习与自动化研究。
