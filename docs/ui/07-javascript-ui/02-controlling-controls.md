---
title: 使用脚本控制控件
date: 2099-03-05 21:25:02
permalink: /ui/javascript-ui/controlling-controls
categories:
  - 脚本
tags:
  - 脚本
---
# 使用脚本控制控件

在UI开发中，除了在YAML文件中静态定义布局外，我们还可以在运行时通过JavaScript脚本动态地创建、添加、移除和访问UI控件。这为实现动态列表、条件性显示内容以及复杂的交互逻辑提供了极大的灵活性。

所有容器类型的控件（如 `Grid`, `StackPanel` 等）都支持动态管理其子控件。

## 🤖 API 详解与脚本示例
以下API和示例通常在控件的 `events` 脚本块中使用。

### 核心方法
| 方法 | 说明 |
| :--- | :--- |
| **`new ControlType()`** | **实例化控件**。通过 `new` 关键字可以创建一个新的控件实例，例如 `new Image()` 或 `new TextBlock()`。 |
| **`container.addView(child)`** | **添加子控件**。将一个控件实例 `child` 添加到指定的容器 `container` 中。 |
| **`container.removeView(child)`** | **移除指定子控件**。从容器 `container` 中移除指定的子控件实例 `child`。 |
| **`container.removeAllViews()`** | **移除所有子控件**。清空容器 `container` 内的所有子控件。 |
| **`container.getChildren()`** | **获取子控件列表**。返回一个包含该容器所有子控件的列表对象。您可以使用 `.get(index)` 来访问特定位置的子控件。 |
| **`control.xxxx()`** | **获取控件属性**。获取`control`控件的`xxxx`属性的值。 |

### 综合示例
下面的代码在一个 `Grid` 容器的 `attached` 事件中，演示了如何动态创建、配置、添加和移除各种控件。

```yaml
- !Grid
  # 为该Grid命名，以便在脚本中通过名字访问它
  name: grid
  events:
    attached: |
      // --- 1. 创建并配置一个Image控件 ---
      var image = new Image();  // 实例化一个新的Image控件
      
      // 设置其布局和样式属性
      image.horizontalAlign = 'Right';
      image.verticalAlign = 'Bottom';
      image.width = 100;
      image.source = "texture://gh_.png";
      
      // 可以直接设置外边距
      image.marginRight = 20;  // 右边距20
      image.marginBottom = 30; // 底边距30
      
      // 动态地为新控件绑定事件
      image.events.click = () => {
	      // 点击图片后，将其高度也设置为100
	      self.height = 100;
      };
      
      // --- 2. 添加和移除单个控件 ---
      // self 在这里代表当前的Grid容器
      self.addView(image);      // 将创建好的图片添加到Grid中
      // self.removeView(image); // 如果需要，也可以随时移除它

      // --- 3. 创建容器并批量添加控件 ---
      var stackPanel = new StackPanel(); // 实例化一个新的堆叠容器
      stackPanel.orientation = 'Horizontal'; // 设置为水平排列
      stackPanel.background = 'Red';         // 设置背景为红色以便观察
      
      // 甚至可以将被移除的 image 添加到这个新的容器中
      stackPanel.addView(image);
      
      // 使用循环批量创建并添加TextBlock控件
      for(let i = 0; i < 5; i++){
        var textBlock = new TextBlock();
        textBlock.text = 'text' + i;
        stackPanel.addView(textBlock);
      }
      
      // --- 4. 将容器添加到主视图中 ---
      // 使用 name 来引用根Grid，然后将刚创建的stackPanel添加进去
      grid.addView(stackPanel);
      
      // --- 5. 访问和清空子控件 ---
      // 获取grid的第一个子控件 (这里就是我们刚刚添加的stackPanel)
      var firstChild = grid.getChildren().get(0);
      
      // 移除grid内的所有子控件
      // grid.removeAllViews();
```