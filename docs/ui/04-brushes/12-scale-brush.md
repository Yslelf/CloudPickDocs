---
title: ScaleBrush
permalink: /ui/brushes/scale-brush
date: 2026-09-10 01:11:00
categories:
  - UI界面
tags:
  - 画刷
---

# ScaleBrush

`ScaleBrush` 用于缩放一个指定的画刷，也可以嵌套图片等其他画刷。

```yaml
background: !ScaleBrush
  brush: !ImageBrush
    source: texture://icon.png
    alpha: 255
  scaleWidth: 20
  scaleHeight: 20
```

