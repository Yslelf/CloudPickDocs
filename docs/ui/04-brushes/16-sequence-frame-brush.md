---
title: SequenceFrameBrush
permalink: /ui/brushes/sequence-frame-brush
date: 2026-09-10 01:15:00
categories:
  - UI界面
tags:
  - 画刷
---

# SequenceFrameBrush

`SequenceFrameBrush` 按顺序播放一组图片帧，并可为每一帧设置持续时间。

序列帧可使用简化写法，格式为“图片路径,持续时间”，各帧之间用 `|` 分隔。

```yaml
background: 'texture://frame1.png,100|texture://frame2.png,200'
```

