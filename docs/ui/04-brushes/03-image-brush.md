---
title: ImageBrush
permalink: /ui/brushes/image-brush
date: 2026-09-10 01:02:00
categories:
  - UI界面
tags:
  - 画刷
---

# ImageBrush

`ImageBrush` 加载静态图片作为控件的背景或填充。

| 属性 | 说明 |
| --- | --- |
| `source` | 图片路径，格式如 `texture://文件名.png`。 |
| `alpha` | 透明度。 |

```yaml
background: !ImageBrush
  source: texture://ui/button.png
  alpha: 200
```

