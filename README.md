# prism-fonts

PrismOS 独立字体资源工程。负责字体来源、字形集合、格式转换工具、生成参数、许可、校验和预览；字体可独立安装和更新，不要求重新打包 APP。

## 当前阶段

P1.3.3.0d：仅建立仓库目录和迁移记录。现有固件字体、首次开机字体下载与 HiFiPlayer 的共享字体路径保留；本仓库暂未复制字体二进制或转换程序，亦未生成可安装字体包。

## 两类现有字体必须区分

| 类型 | 现有格式及用途 | 迁移边界 |
|---|---|---|
| 系统 UI | CPFONT v4，`ui_<px>.cpfont` | 复用 PrismOS 转换流程；保持现有 SD 路径、救援字体及首启兼容 |
| HiFiPlayer 艺术歌词 | ALV1，`paper-serif.bin` / `paper-bold.bin` | 独立共享资源；继续兼容 APP 现有读取路径，不加入普通 .ast |

源文件和许可清单见 [迁移清单](docs/MIGRATION_INVENTORY.md)；目录入口：[字体家族](families/README.md)、[工具](tools/README.md)、[许可及来源管理](docs/RESOURCE_PROVENANCE.md)。

## 开发与验收顺序

- 核对来源版本、许可证和现有产物哈希；复用原有工具而非从零更改二进制格式。
- 确认生成结果、尺寸、覆盖范围、缺字回退、缓存和峰值内存。
- 在 prism-sim 的虚拟 SD 按现有路径验证字体；再在 S31 真机验证首次开机、系统文字和歌词，不以桌面结果代替实机验收。
- 后续按 PrismOS 契约定义独立字体包、资源 ID、版本及安装协议，经 prism-releases 发布。系统救援字体及旧路径保留。

参考：[PrismOS 开发计划](https://github.com/a505283042/PrismOS/blob/main/docs/DEVELOPMENT_PLAN.zh-CN.md)（P1.3.3.0d、P2、第 13 章）。本仓库不提供运行时字体加载器，暂不修改生产下载源或原仓库。
