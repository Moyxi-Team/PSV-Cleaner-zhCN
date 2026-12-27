# PSV Cleaner v1.18 简体中文汉化版

PS Vita 系统垃圾清理工具 **PSV Cleaner v1.18** 的简体中文汉化版，基于官方源码重编译，不是二进制硬改。

- 原版项目：https://github.com/theheroGAC/PSV-Cleaner （main 分支 v1.18）
- 汉化方式：源码级汉化 + 内置中文字库

## 下载

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `PSVCleaner_v1.18_zhCN.vpk` | 1,961,747 B | **推荐**，内置中文字库版，装完即中文，不依赖系统字库 |
| `PSVCleaner_v1.18_zhCN_src_rebuild.vpk` | 254,280 B | 纯源码重编译版，体积小，调用系统字库 |

## 安装

1. 把 VPK 拷到 PS Vita（USB / FTP / SD 卡均可）；
2. 用 VitaShell 选中 VPK 按 ✕ 安装；
3. TITLE_ID 沿用原版 `CLEAN0000`，会覆盖旧版，不必先卸载。

## 汉化了什么

- 新增第 8 组语言「简体中文」：`UI_STRINGS` 146 条、`OPTION_NAMES_ZH` 49 条、`OPTION_DESCS_ZH` 49 条；
- 主界面约 39 条用户可见文案（菜单、通知标题、ZIP 备份提示、白名单、存储分析、清理模式、搜索提示等）；
- about 页 22 条硬编码说明（操作说明、安全等级、制作信息）；
- toast 与历史记录标签；
- 通知回退标题 `PSV Cleaner` → `PSV 清理器`；
- 系统语言为简体/繁体中文时自动映射到该语言组。

## 缺字是怎么解决的

原版只挂两组字体（Latin + Japanese），`isLatinChar()` 以 `c < 0x3000` 判定，导致汉字落进日文字库而显示方框。本版新增 `isCJKChar()` 覆盖 CJK 区段，并把字体加载改为三级回退：

1. Latin + CHINESE + JAPANESE
2. Latin + CJK + JAPANESE
3. Latin + JAPANESE（回到原版行为）

任一级失败自动降级，不会白屏。

## 许可与署名

汉化基于上游 GPL 项目源码修改，遵循上游许可；原版版权归 theheroGAC。仅改动界面文本与字体加载逻辑，清理逻辑与安全等级判定未改动。
