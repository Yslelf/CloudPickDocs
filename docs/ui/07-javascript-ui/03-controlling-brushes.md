---
title: 使用脚本控制画刷
date: 2099-03-05 21:25:02
permalink: /ui/javascript-ui/controlling-brushes
categories:
  - 脚本
tags:
  - 脚本
---
# 使用脚本控制画刷 (Brush)

除了在 YAML 中静态配置，您还可以通过 JavaScript 脚本在运行时动态地创建、修改和应用各种画刷（Brush）到UI控件上。这使得实现动态的视觉效果，如颜色变化、图片切换、动画控制等成为可能。

## 🤖 API 详解与脚本示例

### 核心机制
1.  **实例化画刷**：使用 `new BrushType()` 语法创建一个新的画刷实例，例如 `new ColorBrush()`。
2.  **配置属性**：通过访问实例的属性来设置其参数，例如 `colorBrush.color = 0xFFFF0000;`。
3.  **应用画刷**：将配置好的画刷实例赋值给控件的相应属性，如 `self.background` 或 `self.foreground`。

### 示例一：动态应用颜色和图片画刷
此示例展示了如何创建一个颜色画刷和一个图片画刷，并将其应用到一个 `Grid` 容器的背景上。

```yaml
- !Grid
  name: grid
  events:
    attached: |
      // --- 动态创建并应用 ColorBrush (纯色画刷) ---
      var colorBrush = new ColorBrush();
      colorBrush.color = 0xFFFF0000; // 设置为红色
      colorBrush.alpha = 100;        // 设置透明度
      
      // 将画刷应用到当前控件 (self, 即Grid) 的背景上
      // self.background = colorBrush;


      // --- 动态创建并应用 ImageBrush (图片画刷) ---
      var imageBrush = new ImageBrush();
      imageBrush.source = 'texture://bb.png'; // 设置图片源
      imageBrush.alpha = 123;                 // 设置透明度
      
      // 重新赋值会覆盖之前的背景
      self.background = imageBrush;
```

### 示例二：控制动态图片画刷
对于 `AnimatedImageBrush`，您不仅可以设置其属性，还可以调用方法来控制其播放状态。

```javascript
      // --- 控制 AnimatedImageBrush (动态图片画刷) ---
      var animatedImageBrush = new AnimatedImageBrush();
      animatedImageBrush.source = 'texture://anim.gif';
      animatedImageBrush.oneShot = true; // 设置为只播放一次

      // 应用画刷
      self.background = animatedImageBrush;

      // 控制播放
      animatedImageBrush.start(); // 开始播放动画
      // animatedImageBrush.stop();  // 停止播放动画
      
      // 检查播放状态
      if (animatedImageBrush.isRunning()) {
          Chat.send("动画正在播放！");
      }
```

### 示例三：使用高级画刷 (RegionClipBrush)
此示例演示了如何创建一个 `RegionClipBrush` 来裁剪并显示图片的一部分。

```yaml
      // --- 使用 RegionClipBrush (区域裁剪画刷) ---
      var regionClipBrush = new RegionClipBrush();
      
      // 这个画刷没有独立的brush属性，直接设置source
      regionClipBrush.source = 'texture://bb.png';
      
      // 设置裁剪区域的坐标和尺寸
      regionClipBrush.clipLeft = 10;   // 从左边10像素处开始
      regionClipBrush.clipTop = 20;    // 从顶部20像素处开始
      regionClipBrush.clipWidth = 100; // 裁剪宽度100像素
      regionClipBrush.clipHeight = 100;// 裁剪高度100像素
      
      // 将裁剪后的画刷应用到Grid的前景上
      grid.foreground = regionClipBrush;
```

## 🕶滤镜属性
### BlendModeColorFilter
1.  该属性可以给任何画刷添加滤镜。  

### 示例：给ColorBrush添加滤镜
```javascript
var brush = new ColorBrush();
var blendModeColorFilter = new BlendModeColorFilter(0xFFFF0000,'SRC_OVER');
brush.setColorFilter(blendModeColorFilter);
```

### 详细说明

### 1. **创建基础笔刷**
```javascript
var brush = new ColorBrush();
```
创建一个纯色笔刷对象。

### 2. **创建混合模式颜色滤镜**
```javascript
var blendModeColorFilter = new BlendModeColorFilter(0xFFFF0000, 'SRC_OVER');
```
- **0xFFFF0000**：表示ARGB格式的颜色值
  - `FF`：完全不透明（Alpha通道）
  - `FF0000`：纯红色（RGB通道）
- **'SRC_OVER'**：指定混合模式
  - 这是最常见的Porter-Duff混合模式
  - 含义：源图像（红色）绘制在目标图像之上

### 3. **应用滤镜到笔刷**
```javascript
brush.setColorFilter(blendModeColorFilter);
```
将创建的颜色滤镜设置到笔刷上。

## 混合模式说明：

注释中提到的模式是标准的Porter-Duff合成操作：
- **CLEAR**：清除目标区域
- **SRC**：只显示源图像
- **DST**：只显示目标图像
- **SRC_OVER**：源图像覆盖在目标图像上（默认）
- **DST_OVER**：目标图像覆盖在源图像上
- **SRC_IN**：只显示源图像和目标图像重叠的部分
- **DST_IN**：只显示目标图像和源图像重叠的部分

## 实际效果：

使用这段代码后，`brush`笔刷会：
1. 将绘制的任何内容都应用红色滤镜
2. 使用`SRC_OVER`混合模式进行合成
3. 最终效果：使用这个笔刷绘制时，会在现有内容上覆盖一层半透明的红色（但由于Alpha是FF，实际上是不透明的纯红色覆盖）