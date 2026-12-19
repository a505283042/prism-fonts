# 字体家族目录

建议按稳定字体家族 ID 组织以下内容，具体字体包和安装清单格式后续确定：

```text
families/<family-id>/
  source/       # 经过许可核验、可合法保存的字库源文件
  glyphsets/    # 字形集合或生成输入配置
  recipes/      # 可复现的格式转换参数
  licenses/     # 许可全文、版权及署名
  previews/     # 可合法分发的预览
```

生成物默认置于工作区 `build/` 或 `dist/`，正式资源产物按发布计划交给 prism-releases；不把大体积重复构建物堆进 Git。未完成来源及许可核验前不迁入字体。
