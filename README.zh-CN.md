# FluentEmoji-MC

[English](README.md)

基于微软官方 [fluentui-emoji](https://github.com/microsoft/fluentui-emoji) 制作的 Minecraft 高清 **Fluent Emoji（3D 风格）** 彩色字体资源包，单字规格为 96×96 px，整齐排布为紧凑的 1536×1536 图集（`height: 12`、`ascent: 10`）。

## 两个发行版本

在 [Releases](https://github.com/Speechlessmanbilibili/FluentEmoji-MC/releases) 中同时提供默认标准版与可选全量版：

| 版本 | 压缩包文件名 | 收录数量与范围 | 适用场景 |
| --- | --- | --- | --- |
| **标准版**（仓库根目录） | `FluentEmoji-MC-3D-96x.zip` | **1261 枚**（5 张图集），依据 Unicode UTS #51 剔除 110 个位于基本多文种平面（`U+0000`～`U+FFFF`）且默认按文本呈现的符号（如版权符、商标符、常用箭头、播放三角与小方块等） | **推荐默认使用**，避免游戏与模组界面中的文本符号和标点被替换成 3D 彩色图标 |
| **全量版**（可选，`variants/full`） | `FluentEmoji-MC-3D-96x-Full.zip` | **1371 枚**单码位 3D Emoji（6 张图集，保留上述 110 个基本平面文本呈现符号） | 需要全量单码位覆盖或兼容旧式全量 Emoji 映射的场景 |

## 为什么选择 96×96 规格

- Minecraft 原版 `FontTexture` 动态图集页固定为 256×256 且强制保留 1 px 间距：256×256 单字会因超出单页上限无法拼图，128×128 每页也只能放 1 枚 Emoji。
- 96×96 单页可稳妥容纳 **4 枚 Emoji**，原版免 Mod 即可完整加载；同时在 `guiScale = 4`（屏幕实占 48×48 px）下恰好构成 **2 倍超采样**，配合 [CrispType](https://github.com/Speechlessmanbilibili/CrispType) 的高分彩色图集线性滤波可实现细腻平滑的 3D 质感。

## 推荐叠加顺序（从顶到底）

1. 将 `FluentEmoji-MC-3D-96x.zip`（或可选的 `FluentEmoji-MC-3D-96x-Full.zip`）放入 `.minecraft/resourcepacks/`。
2. 在游戏内按以下顺序启用：
   - **FluentEmoji-MC**（`FluentEmoji-MC-3D-96x.zip`）
   - [SourceHanSansSC-MC](https://github.com/Speechlessmanbilibili/SourceHanSansSC-MC)（可选矢量字体包）
   - CozyUI+ 等界面资源包
3. 原版免 Mod 直接生效；搭配 [CrispType](https://github.com/Speechlessmanbilibili/CrispType) 模组可在任意 `guiScale` 下获得顺滑的 `FilterMode.LINEAR` 采样效果。

## 协议与版权归属

- 全部 3D Emoji 图形资产取自微软官方开源仓库 [microsoft/fluentui-emoji](https://github.com/microsoft/fluentui-emoji)，遵循 **MIT License**（`Copyright (c) Microsoft Corporation`），完整协议正文原样附于 [LICENSE](LICENSE)。
- 本仓库的资源包配置、图集排布与说明文档同样以 **MIT License** 发布。
