---
title: ContextMenu 上下文菜单
date: 2026-09-10 00:06:00
permalink: /ui/interface-types/context-menu
categories:
  - UI界面
tags:
  - 界面类型
sidebarSort: 7
---

# ContextMenu 上下文菜单

`ContextMenu` 是右键菜单，通过控件的 `contextMenu` 属性关联显示。

## 基础配置

```yaml
!ContextMenu
layout:
- !StackPanel
  children:
  - !TextBlock
    text: 条目1
    fontSize: 12
    events:
      click: |
        Chat.sendSelf('条目1点击');
  - !TextBlock
    text: 条目2
```

## 关联使用方法

```yaml
- !Button
  text: "右键我有菜单"
  contextMenu: "context_menu.yml"  # 关联上下文菜单文件
```

## 主要特性

- 右键触发：通过右键点击控件显示。
- 快捷操作：提供针对特定内容的快速操作。
- 精确定位：在鼠标位置附近显示。
- 自动关闭：点击菜单外区域自动关闭。

## 使用场景

- 物品右键菜单
- 复制、粘贴等文本操作菜单
- 列表项操作菜单
- 自定义工具菜单

