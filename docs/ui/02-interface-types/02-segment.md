---
title: Segment 片段
date: 2026-09-10 00:01:00
permalink: /ui/interface-types/segment
categories:
  - UI界面
tags:
  - 界面类型
sidebarSort: 2
---

# Segment 片段

`Segment` 是 GUI、HUD 的主要载体，用于创建游戏界面和抬头显示。

## 基础配置

```yaml
!Segment
name: segment # 片段名称
openAnimation: flip_in_y  # 打开动画（支持动画名或动画文件）
closeAnimation: flip_in_x # 关闭动画
fadeAnimation: fade_in    # 淡入动画
enterTransition: explode  # 进入过渡效果
cursorItemSize: 54 # 背包拖曳物品显示大小
events:
  attached: |
    self.enterTransition = Transitions.get('slide'); # 动态设置过渡效果
layout:
- !Grid {}
```

