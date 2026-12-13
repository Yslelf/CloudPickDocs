---
title: LinearGradientBrush
permalink: /ui/brushes/linear-gradient-brush
date: 2026-09-10 01:06:00
categories:
  - UI界面
tags:
  - 画刷
---

# LinearGradientBrush

`LinearGradientBrush` 在起始点与结束点之间，按照多个色标进行线性渐变。

| 属性 | 说明 |
| --- | --- |
| `startPoint` | 渐变起始点，使用 `0`～`1` 的相对坐标。 |
| `endPoint` | 渐变结束点。 |
| `gradientStops` | 色标列表；每项包含 `color` 和 `offset`。 |

```yaml
background: !LinearGradientBrush
  startPoint: 0.5,0.5
  endPoint: 0.1,0.9
  gradientStops:
  - color: 0xFFFF0000
    offset: 0.0
  - color: 0xFFFFFF00
    offset: 0.5
  - color: 0xFF0000FF
    offset: 1.0
```

