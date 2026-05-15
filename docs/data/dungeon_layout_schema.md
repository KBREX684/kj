# dungeon_layout.json 字段规范

> 每个副本对应一个 `dungeon_layout_<id>.json` 文件（如 `dungeon_layout_D01.json`）。  
> 文件放置于 GDevelop 项目的 `resources/dungeons/` 目录下。  
> 参考 GDD §7。

---

## 顶层结构

```json
{
  "dungeon_id": "D01",
  "dungeon_name": "副本名称",
  "theme": "副本主题简述",
  "rooms": [...],
  "connections": [...],
  "spawn_points": [...],
  "clue_placements": [...],
  "controlled_variations": [...],
  "settlement_nodes": [...],
  "broadcast_triggers": [...],
  "institution_relics": [...]
}
```

---

## rooms[]

每个房间对象：

```json
{
  "room_id": "R01",
  "room_name": "入口走廊",
  "category": "neutral",
  "size": { "width": 320, "height": 192 },
  "hiding_spots": ["H01", "H02"],
  "light_level": "dim",
  "notes": "初始光源已损坏"
}
```

**category 枚举**：

| 值 | 说明 |
|---|---|
| `safe` | 安全区（怪物不主动进入） |
| `neutral` | 中立区（怪物可进入但不常驻） |
| `danger` | 危险区（怪物常驻或高频巡逻） |
| `hiding` | 隐藏点房间（大型藏身空间） |
| `key` | 关键房间（结算/特殊事件节点） |
| `outcome` | 结局执行点 |

**light_level 枚举**：`bright` / `normal` / `dim` / `dark`

---

## connections[]

房间连接关系（双向或单向）：

```json
{
  "from": "R01",
  "to": "R02",
  "door_id": "DOOR_R01_R02",
  "door_state": "open",
  "noise_on_open": 30,
  "locked_by": null
}
```

**door_state 枚举**：`open` / `closed` / `locked` / `blocked`

**locked_by**：`null` 或 `item_id`（需要对应道具才能开锁）

---

## spawn_points[]

怪物与物件的初始放置点：

```json
{
  "spawn_id": "SP01",
  "room_id": "R03",
  "type": "monster",
  "entity_id": "M01",
  "initial_state": "Dormant",
  "position": { "x": 160, "y": 96 }
}
```

**type 枚举**：`monster` / `item` / `archetype_npc`

---

## clue_placements[]

线索放置信息：

```json
{
  "clue_id": "C01",
  "room_id": "R02",
  "position": { "x": 80, "y": 64 },
  "category": "contain",
  "interaction_type": "read",
  "content_key": "clue.D01.C01",
  "is_misleading": false,
  "auto_verify_on_event": null
}
```

**category 枚举**：`escape` / `kill` / `contain` / `behavior` / `background` / `mislead`

**auto_verify_on_event**：`null` 或事件类型字符串（触发时自动将此线索标为"已验证"）

---

## controlled_variations[]

受控环境变化规则：

```json
{
  "variation_id": "CV01",
  "room_id": "R04",
  "type": "signage_distortion",
  "trigger_condition": {
    "awareness_threshold": 3,
    "or_event": null
  },
  "effect": "门牌文字变为乱码",
  "source_tag": "[DEBUG_SOURCE: M01_Probing]",
  "revert_condition": null
}
```

**type 枚举**：`corridor_extend` / `signage_distortion` / `item_change` / `soundscape_rearrange` / `light_shift`

**source_tag**：调试期显示；正式版隐藏至档案，但字段保留。

---

## settlement_nodes[]

结算触发节点：

```json
{
  "node_id": "SN01",
  "room_id": "R06",
  "settlement_type": "escape",
  "requirements": ["item.exit_key"],
  "trigger_action": "interact",
  "outcome_flags": {
    "delta_radio_relation": -5,
    "delta_base_pollution": 10
  }
}
```

**settlement_type 枚举**：`escape` / `kill` / `contain` / `miscontain`

---

## broadcast_triggers[]

广播事件触发点：

```json
{
  "trigger_id": "BT01",
  "room_id": "R02",
  "trigger_condition": "enter_room",
  "broadcast_content_key": "broadcast.D01.BT01",
  "delta_radio_relation": 5,
  "one_shot": true
}
```

**trigger_condition 枚举**：`enter_room` / `clue_collected` / `monster_state_change` / `item_used`

---

## institution_relics[]

旧机构残留物：

```json
{
  "relic_id": "A01",
  "room_id": "R05",
  "position": { "x": 200, "y": 100 },
  "object_description": "褪色的收容协议文件",
  "unlock_archive_id": "ARC-D01-01",
  "interaction_type": "read"
}
```

---

## 完整示例（最小结构）

```json
{
  "dungeon_id": "D01",
  "dungeon_name": "PLACEHOLDER:Dungeon_D01_Name",
  "theme": "PLACEHOLDER:Dungeon_D01_Theme",
  "rooms": [
    {
      "room_id": "R01",
      "room_name": "入口",
      "category": "safe",
      "size": { "width": 320, "height": 192 },
      "hiding_spots": [],
      "light_level": "dim",
      "notes": ""
    }
  ],
  "connections": [
    {
      "from": "R01",
      "to": "R02",
      "door_id": "DOOR_R01_R02",
      "door_state": "open",
      "noise_on_open": 20,
      "locked_by": null
    }
  ],
  "spawn_points": [],
  "clue_placements": [],
  "controlled_variations": [],
  "settlement_nodes": [],
  "broadcast_triggers": [],
  "institution_relics": []
}
```
