# 既有字体迁移清单（只读核对）

初始记录：2026-12-19，依据 PrismOS 和 prism-apps 的 main 文件。下列 blob ID 是本次读取到的 Git 文件标识，不等同仓库 commit；独立迁移前应在 P1.3.3.0e 固定完整提交及产物哈希。

| 参考文件 | 已核对 blob ID | 内容 |
|---|---|---|
| [PrismOS/tools/build_cpfont.py](https://github.com/a505283042/PrismOS/blob/main/tools/build_cpfont.py) | `b4e9c4782f490a1b26ecc91eeffb2251b2446540` | CPFONT v4；输出 `resources/fonts/ui_<px>.cpfont`；脚本 MIT |
| [PrismOS/tools/build_system_fonts.py](https://github.com/a505283042/PrismOS/blob/main/tools/build_system_fonts.py) | `da563331c5f7e9dc9d6de8fb1b08a86f6292f1c8` | 既有离线系统 UI 字体生成；脚本 MIT |
| [prism-apps/HiFiPlayer/tools/build_paper_font.py](https://github.com/a505283042/prism-apps/blob/main/HiFiPlayer/tools/build_paper_font.py) | `460c281a52cd94673a85c25e85a471419651c38e` | ALV1 艺术歌词字库生成 |
| [prism-apps/HiFiPlayer/src/paper_font.c](https://github.com/a505283042/prism-apps/blob/main/HiFiPlayer/src/paper_font.c) | `fbb0bb9ee22542b37d3418cdcf267752ec553d0a` | 共享 ALV1 字体读取及旧包回退；源码 MIT |
| [prism-apps/HiFiPlayer/tools/install_shared_fonts.ps1](https://github.com/a505283042/prism-apps/blob/main/HiFiPlayer/tools/install_shared_fonts.ps1) | `a40c6868f096c7e60ae0b2dfb0475eb74df9ef21` | Windows USB MSC 独立字体安装 |

## HiFiPlayer 当前兼容资源

- Noto Serif SC 400 → `paper-serif.bin`（现有安装脚本登记 2,518,748 字节）。
- Noto Sans SC 700 → `paper-bold.bin`（现有安装脚本登记 1,766,506 字节）。
- 原安装脚本同时复制 `paper-serif-OFL.txt`、`paper-bold-OFL.txt`；应保留这两份许可文件，不以脚本 MIT 许可替代字体许可。
- APP 优先读取 `/sd/aster/shared/hifi/fonts/paper-serif.bin` 和 `/sd/aster/shared/hifi/fonts/paper-bold.bin`；保留对旧 `/assets/text/` 字体的兼容回退。普通 APP 包不应重新内置这两套字库。

S31 Windows 模拟器既有虚拟 SD 位于 prism-sim 工作区 `state/desktop/fakepod-s31/shared/sd/`。因此共享艺术字体应放在其 `aster/shared/hifi/fonts/` 下，系统 UI 字体仍位于 `aster/fonts/`。此处仅记录现有映射，不在初始化阶段自动复制任何用户本机文件。不同工作区可使用不同 state 根目录。

## 待核验

具体上游字体版本、版权及完整许可文本、各生成物 SHA-256、系统 UI 字体源及转换参数、覆盖范围与可重现性。实际迁移需核对 UI 字库版式、动态歌词缺字回退，并验证现有首启和独立安装兼容。此文不是素材再分发许可或通过报告。
