---
title: ColorBrush
permalink: /ui/brushes/color-brush
date: 2026-09-10 01:01:00
categories:
  - UI界面
tags:
  - 画刷
---

# ColorBrush

`ColorBrush` 是纯色画刷，适合按钮底色、面板背景和简单色块。

| 属性 | 类型或取值 | 说明 |
| --- | --- | --- |
| `color` | ARGB 或 RGB | 画刷颜色。 |
| `alpha` | `0`～`255` | 透明度，默认值为 `255`。 |

```yaml
background: !ColorBrush
  color: 0xFF3498DB
  alpha: 255
```

