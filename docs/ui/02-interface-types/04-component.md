---
title: Component 组件
date: 2026-09-10 00:03:00
permalink: /ui/interface-types/component
categories:
  - UI界面
tags:
  - 界面类型
sidebarSort: 4
---

# Component 组件

`Component` 是可复用的组件模板，常用于聊天栏自定义 UI 组件。

## 基础配置

```yaml
!Component
layout:
- !Grid {}
```

## 主要特性

- 高度复用：同一组件可在多个界面中重复使用。
- 模块化设计：将复杂 UI 拆分为独立组件。
- 独立作用域：组件拥有独立的数据和事件作用域。

## 使用场景

- 聊天消息自定义样式
- 状态栏、头像等可复用 UI 元素
- 模块化界面组件

