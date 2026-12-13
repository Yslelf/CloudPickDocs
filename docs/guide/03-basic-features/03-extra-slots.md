---
title: 扩展槽位
date: 2099-03-05 21:25:02
permalink: /guide/basic-features/extra-slots
categories:
  - 简单功能
tags:
  - 简单功能
---
# 扩展槽位

## 💡 功能简介

该功能允许您为玩家的物品栏创建全新的、自定义的扩展槽位。更进一步，您可以为每个槽位设定精细的规则，精确地限制哪些物品、在何种条件下才能被放入。

## 📁 配置文件

所有扩展槽位相关的设置均在 `config/SlotConfig.yml` 文件中进行配置。

## ⚙️ 配置示例

以下是一个基础的槽位配置，展示了如何定义一个槽位及其限制条件。

```yaml
# 所有自定义的槽位都必须在此处进行定义，否则它们将无法在游戏内进行交互。
额外槽位1: # 这是槽位的唯一ID，不可重复!
  # 兼容性设置
  # attribute: 决定此槽位中的物品是否能激活属性系统。设置为 true 则兼容。
  attribute: true
  # skin: 决定此槽位中的物品是否能作为时装显示。设置为 true 则兼容。
  skin: true

  # 自定义槽位放入限制
  # 这是一个列表，玩家放入物品时，必须满足列表中的所有条件。
  limit:
    # --- 内置条件示例 ---
    # 格式: "条件名|参数"
    
    # lore|吊坠
    # 要求物品的 Lore (描述) 中必须有一行与 "吊坠" 完全相同。
    - "lore|吊坠"
    
    # permission|essentials.use
    # 要求玩家必须拥有 "essentials.use" 这个权限才能放入物品。
    - "permission|essentials.use"
    
    # --- 更多内置条件说明 ---
    # lorecontains|xxx : 限制物品的某一行 Lore 必须包含 "xxx" 文本（模糊匹配）。
    # skin|xxx : 限制物品的时装类型必须是 "xxx"。若 "xxx" 为 "*"，则表示任何时装都可以放入 (需要龙之时装付费版)。
    # emptyslot|xxx : 限制只有当 ID 为 "xxx" 的槽位为空时，当前槽位才能放入物品，可用于制作互斥槽位。
```

---

## 📜 限制条件脚本

对于有更高自定义需求的用户，插件提供了强大的脚本功能。您可以通过编写 JavaScript 代码来创建全新的、完全自定义的限制条件。

> 💡 **提示**: 此功能需要您具备一定的 JavaScript 基础。推荐参考教程：[JavaScript 教程 | 菜鸟教程](https://www.runoob.com/js/js-tutorial.html)

以下是插件内置的限制条件脚本，您可以参考它们的实现方式来编写自己的逻辑。

```javascript
// Script 部分包含了所有限制条件的具体实现逻辑。
Script:
  // lorecontains: 用于判断物品的某行 lore 里是否包含了指定文本
  lorecontains: |-
    function execute(player, itemStack, slotIdentifier, limitString){
      limitString = limitString.replaceAll("&","§");
      var lore = itemStack.getItemMeta().getLore();
      if(lore!=null){
        for(var i=0;i<lore.size();i++){
          var line = lore.get(i).replaceAll(" ","");
          if(line!=null && line.contains(limitString)){
             return true;
          }
        }
      }
      player.sendMessage("§c进不去!§b怎么想都进不去吧!§6要§5"+limitString+"§6才能进去!§8(槽位与物品不符)");
      return false;
    }
    
  // lore: 用于判断物品是否有一行 lore 与指定文本完全相同
  lore: |-
    function execute(player, itemStack, slotIdentifier, limitString){
      limitString = limitString.replaceAll("&","§");
      var lore = itemStack.getItemMeta().getLore();
      var result = lore != null && lore.contains(limitString);
      if(!result){
      player.sendMessage("§c该槽位需要Lore: "+limitString);
      }
      return result;
    }
    
  // permission: 用于判断玩家是否拥有指定权限
  permission: |-
    function execute(player, itemStack, slotIdentifier, limitString){
      var result = player.hasPermission(limitString);
      if(!result){
      player.sendMessage("§c进不去!§b怎么想都进不去吧!§6要§5"+limitString+" §6权限才能让你进去§8(缺少必要权限)")
      }
      return result;
    }
    
  // skin: 用于判断玩家放入的时装类型是否匹配
  skin: |-
    function execute(player, itemStack, slotIdentifier, limitString) {
        var itemSkinType = DragonAPI.static.getItemSkinType(itemStack);
        if (itemSkinType != null) {
            itemSkinType = itemSkinType.toLowerCase();
        }
        var result = (itemSkinType === limitString) || (itemSkinType != null && limitString=="*");
        if (!result) {
            player.sendMessage("§c当前槽位需要时装类型: §f" + limitString + "§c  你放入的物品时装类型是: §f" + itemSkinType);
        }
        return result;
    }
    
  // emptyslot: 用于判断其他指定槽位是否为空
  emptyslot: |-
    function execute(player, itemStack, slotIdentifier, limitString) {
        var item = SlotAPI.static.getCacheSlotItem(player,limitString);
        var result = item == null || item.getType().toString() == "AIR";
        if(!result){
            if(limitString=="额外槽位1"){
               limitString = "吊坠槽位"; // 可以将槽位ID转换为中文名提示给玩家
            }
            player.sendMessage("§c进不去!§b怎么想都进不去吧!§5" + limitString + "§6已经进去了!§8(您不能同时在两个槽位内放置物品)");
        }
        return result;
    }
    
  // applyVanilla: (这是一个特殊的脚本，通常不用于限制) 用于将物品应用到原版槽位，例如放入扩展槽位的物品同时在玩家外观的副手或盔甲位置显示。
  applyVanilla: |-
    function execute(player, itemStack, slotIdentifier, limitString) {
      // 此脚本逻辑为：检查物品Lore是否包含limitString，如果包含，就将该物品设置到玩家的副手。
      var result = false;
      limitString = limitString.replaceAll("&","§");
      var lore = itemStack.getItemMeta().getLore();
      if(lore!=null){
        for(var i=0;i<lore.size();i++){
          var line = lore.get(i).replaceAll(" ","");
          if(line!=null && line.contains(limitString)){
             result = true;
             break; // 找到后即可退出循环
          }
        }
      }
      if(result){
        player.getInventory().setItemInOffHand(itemStack);   // 设置副手
      }
      return result; // 通常返回true以确保操作成功
    }
```

---

## 🚀 如何扩展新的限制条件？

要添加自定义的槽位限制条件，您需要遵循以下三个步骤：

### 第一步：在 `Script` 部分定义新的条件脚本

在 `SlotConfig.yml` 的 `Script` 部分，添加一个新的键值对。键就是您自定义的限制条件名称（例如 `namecontains`），值就是对应的 JavaScript 代码。

```yaml
Script:
  # ... (保留原有的 lore, permission 等) ...

  # 新增一个用于检测物品名称是否包含指定文字的条件
  namecontains: |-
    function execute(player, itemStack, slotIdentifier, limitString){
      // 脚本逻辑将写在这里
    }
```

### 第二步：编写 JavaScript 逻辑

在新增的 `namecontains` 条件下，完善 `execute` 函数。这个函数会在玩家尝试放入物品时被调用，它必须返回一个布尔值：`true` 代表允许放入，`false` 代表禁止放入。

**`execute` 函数的参数详解：**

*   `player`: 正在操作的玩家对象。
*   `itemStack`: 玩家尝试放入的物品对象。
*   `slotIdentifier`: 目标槽位的 ID (例如 "额外槽位1")。
*   `limitString`: 在槽位 `limit` 配置中，`|` 后面的参数字符串。

**示例：** 编写一个检查物品显示名称是否包含特定文字的脚本。

```javascript
  namecontains: |-
    function execute(player, itemStack, slotIdentifier, limitString){
      // 首先，检查物品是否有自定义显示名称
      if (!itemStack.getItemMeta().hasDisplayName()) {
        player.sendMessage("§c该物品没有名称，无法放入！");
        return false; // 没有名称，直接禁止
      }
      
      // 获取物品的显示名称
      var displayName = itemStack.getItemMeta().getDisplayName();
      
      // 判断显示名称中是否包含 limitString 所指定的文本
      if (displayName.contains(limitString)) {
        return true; // 包含，验证通过，允许放入
      } else {
        // 不包含，向玩家发送提示消息，并禁止放入
        player.sendMessage("§c物品名称不正确！需要包含 '§e" + limitString + "§c' 字样。");
        return false;
      }
    }
```

### 第三步：在槽位配置中应用新条件

在您想要应用此限制的槽位下，找到 `limit` 列表，并添加您的新条件。格式为 `条件名|参数`。

```yaml
额外槽位2: # 假设我们有一个新的槽位
  attribute: true
  skin: false
  limit:
    # 应用我们刚刚创建的 namecontains 条件
    # 要求放入的物品名称必须包含 "神器" 这两个字
    - "namecontains|神器"
    # 还可以与其他条件组合使用
    - "permission|myplugin.use.artifact"
```