---
title: TextBlock
permalink: /controls/text-block
categories: [控件, 文本与输入]
---

# TextBlock 文本块

`TextBlock` 用于显示少量只读文本，也支持字体、对齐、省略、富文本和打字机效果。

## 常用属性

| 属性 | 说明 |
| --- | --- |
| `text` | 显示的文本内容。 |
| `placeholder`、`placeholderBrush` | 空状态时的占位文本及其画刷。 |
| `fontSize`、`fontFamily` | 字号与字体资源。 |
| `fontForeground`、`fontBackground` | 文字前景与背景。 |
| `bold`、`italic`、`underline`、`strikethrough` | 粗体、斜体、下划线与删除线。 |
| `textAlignment` | `Left`、`Center` 或 `Right`。 |
| `horizontalContentAlignment` | 内容水平对齐：`Left`、`Center` 或 `Right`。 |
| `verticalContentAlignment` | 内容垂直对齐：`Top`、`Center` 或 `Bottom`。 |
| `contentAlignment` | 同时设置水平和垂直方向，如 `left_top`。 |
| `lineHeight`、`baselineOffset` | 行高与文字基线偏移。 |
| `minLines`、`maxLines` | 最小和最大显示行数。 |
| `singleLine` | 是否强制单行显示。 |
| `ellipsize` | 省略位置：`Start`、`Middle` 或 `End`。 |
| `selectable` | 文本是否可以选择。 |
| `inputType` | 输入类型：`Text` 或 `Password`。 |
| `cursorVisible` | 是否显示输入光标。 |
| `inputFilters` | 输入过滤器数组。 |
| `richTextType`、`typewriter` | 富文本类型和打字机效果。 |
| `highlightBrush` | 文本选中或高亮时使用的画刷。 |

## 输入过滤器

| 取值 | 说明 |
| --- | --- |
| `Digits` | 只允许数字。 |
| `Letters` | 只允许字母。 |
| `NoSpaces` | 不允许空格。 |
| `UpperCase` | 自动转换为大写。 |
| `LowerCase` | 自动转换为小写。 |

## 示例

```yaml
layout:
- !TextBlock
  text: 欢迎使用云拾
  fontSize: 16
  fontForeground: 0xFFFFFFFF
  bold: true
  textAlignment: Center
  maxLines: 1
  ellipsize: End
  selectable: true
  highlightBrush: 0xFFFF0000
```

[返回控件总览](../overview.md)
