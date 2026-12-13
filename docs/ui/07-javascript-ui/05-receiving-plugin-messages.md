---
title: 接收来自插件的消息
date: 2099-03-05 21:25:02
permalink: /ui/javascript-ui/receiving-plugin-messages
categories:
  - 脚本
tags:
  - 脚本
---
# 接收来自插件的消息

该功能是连接服务器后端（插件）与客户端前端（UI）的关键桥梁。它允许您的插件将实时数据、游戏状态更新或其他任何信息直接推送给玩家的UI界面，从而实现动态、数据驱动的用户界面。

## 🤖 API 详解与脚本示例

### 核心机制
| 组件 | 类型 | 说明 |
| :--- | :--- | :--- |
| **`PacketSender.sendCustomData(player, ...)`** | 插件端 API | 在您的服务器插件中调用此方法，向指定的玩家发送一个带有唯一标识符和自定义数据的数据包。 |
| **`events.listener` `customDataReceive(event)`** | UI端事件监听器 | 在任何UI控件的 `events` 块中定义 `listener` 事件。当接收到来自插件的自定义数据包时，系统会自动调用名为 **`customDataReceive`** 的函数。 |

### 示例一：处理基本数据
此示例展示了如何从插件发送几个简单的数据字符串，并在UI中接收它们。

#### 1. 插件端代码 (Java/Kotlin)
```java
// 在您的插件逻辑中，向玩家发送数据
// "xxxxx" 是自定义的标识符，用于在UI端进行识别
// "数据1", "数据2" 是要发送的具体内容
PacketSender.sendCustomData(player, "xxxxx", "数据1", "数据2");
```

#### 2. UI端代码 (YAML & JavaScript)
```yaml
- !TextBlock
  name: dataDisplay
  events:
    listener: |
      function customDataReceive(event) {
        // 获取数据包的标识符
        var identifier = event.getIdentifier();
        
        // 判断是否是我们关心的那个数据包
        if (identifier == 'xxxxx') {
          // 获取数据包中附带的所有数据
          var data = event.getData();
          
          // 按顺序索引获取数据
          var a = data.get(0); // -> "数据1"
          var b = data.get(1); // -> "数据2"

          // 在聊天框中打印第一个数据进行验证
          Chat.send("从插件收到数据: " + a);
          
          // 也可以用数据更新UI控件
          dataDisplay.text = a + " | " + b;
        } 
      }
```

### 示例二：处理结构化数据 (JSON)
为了传输复杂的数据结构，最佳实践是先在插件端将数据封装成JSON字符串，然后在UI端进行解析。

#### 1. 插件端代码 (Java/Kotlin)
```java
// 假设您构建了一个JSON字符串
String jsonData = "{\"count\": 1,\"player\":{\"name\":\"Alex\",\"stats\":{\"hp\":20,\"mp\":15}}}";

// 将整个JSON字符串作为单个数据项发送
PacketSender.sendCustomData(player, "player_stats", jsonData);
```

#### 2. UI端代码 (YAML & JavaScript)
```yaml
- !TextBlock
  name: playerStatsDisplay
  events:
    listener: |
      function customDataReceive(event) {
        var identifier = event.getIdentifier();

        if (identifier === 'player_stats') {
          var data = event.getData();
          
          // 获取JSON字符串，因为我们只发送了一项数据，所以索引是0
          var jsonString = data.get(0);
          
          // 使用 JSON.parse() 将字符串转换为JavaScript对象
          var obj = JSON.parse(jsonString);
          
          // 现在可以轻松访问对象中的任何数据
          var count = obj.count;                 // -> 1
          var player = obj.player;               // -> {name: "Alex", stats: {...}}
          var name = obj.player.name;            // -> "Alex"
          var hp = obj.player.stats.hp;          // -> 20
          
          // 也可以使用方括号索引器来访问属性
          var mp = obj["player"]["stats"]["mp"]; // -> 15

          // 更新UI显示
          playerStatsDisplay.text = "玩家: " + name + " | HP: " + hp + " | MP: " + mp;
        } 
      }
```