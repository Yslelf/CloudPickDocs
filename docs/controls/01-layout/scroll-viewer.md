---
title: ScrollViewer
permalink: /controls/scroll-viewer
categories: [控件, 布局容器]
---

# ScrollViewer 滚动框

`ScrollViewer` 在内容超出可见范围时提供水平或垂直滚动。它只能包含一个直接子控件；需要滚动多个控件时，先用布局容器组合它们。

## 关键属性

| 属性 | 说明 |
| --- | --- |
| `verticalBarVisibility` | 垂直滚动条：`Visible`、`Hidden`、`Collapsed` 或 `Auto`。 |
| `horizontalBarVisibility` | 水平滚动条的可见性。 |
| `verticalBarSize`、`horizontalBarSize` | 滚动条尺寸。 |
| `verticalTrackBrush`、`horizontalTrackBrush` | 垂直、水平滚动条的轨道画刷。 |
| `verticalThumbBrush`、`horizontalThumbBrush` | 垂直、水平滚动条的滑块画刷。 |
| `child` | 唯一的直接子控件。 |

## 可见性取值

| 取值 | 说明 |
| --- | --- |
| `Visible` | 始终显示滚动条。 |
| `Hidden` | 隐藏滚动条，但保留其布局空间。 |
| `Collapsed` | 隐藏滚动条，且不占用布局空间。 |
| `Auto` | 仅在内容超出可见范围时显示。 |

## 示例

```yaml
layout:
- !ScrollViewer
  verticalBarSize: 20
  verticalBarVisibility: Auto
  verticalTrackBrush: Red
  verticalThumbBrush: texture://slider.png
  horizontalBarSize: 20
  horizontalBarVisibility: Auto
  horizontalTrackBrush: Red
  horizontalThumbBrush: texture://slider.png
  child:
  - !StackPanel
    orientation: Vertical
    children:
    - !TextBlock
      text: 第一项
    - !TextBlock
      text: 第二项
```

[返回控件总览](../overview.md)
