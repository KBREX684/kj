# 全局变量数据契约（Global Variables Reference）

> 本文档是 GDevelop 实施时的命名与结构规范。  
> 所有全局变量以 `gv.` 前缀命名，结构化数据使用 GDevelop Structure / Array 类型。  
> 参考 GDD §19。

---

## 命名约定

| 规则 | 示例 |
|---|---|
| 前缀统一为 `gv.` | `gv.player.sanity` |
| 命名空间二级分组 | `gv.player` / `gv.run` / `gv.base` / `gv.archetypes` / `gv.flags` |
| 布尔值用 `true/false` | `gv.player.has_flashlight` |
| 枚举值用小写字符串 | `gv.run.outcome = "escape"` |
| 数组用 `[]` 后缀 | `gv.run.clues_found[]` |
| 运行时实例池用 `_runtime` 后缀 | `gv.monsters_runtime` |

---

## gv.player — 玩家状态

| 变量名 | GDevelop 类型 | 范围 / 可选值 | 说明 |
|---|---|---|---|
| `gv.player.stamina` | Number | 0–100 | 体力；耗尽时奔跑变慢，呼吸音变响 |
| `gv.player.sanity` | Number | 0–100 | 理智；**仅内部**，不显示为数值条；驱动 FRS 表现 |
| `gv.player.exposure` | Number | 0–100 | 光照曝光量；影响怪物视觉感知命中率 |
| `gv.player.noise` | Number | 0–100 | 当前帧噪声值；由移动/道具/环境叠加 |
| `gv.player.has_flashlight` | Boolean | true / false | 是否携带手电 |
| `gv.player.battery` | Number | 0–100 | 手电电量；归零时手电强制关闭 |
| `gv.player.carry_items[]` | Array of String | item_id[] | 当前携带道具列表，上限 4 |
| `gv.player.carry_archetypes[]` | Array of String | archetype_id[2] | 当前携带原形列表，上限 2 |

---

## gv.run — 本局副本状态

| 变量名 | GDevelop 类型 | 范围 / 可选值 | 说明 |
|---|---|---|---|
| `gv.run.dungeon_id` | String | `D__` 格式 | 当前副本 ID |
| `gv.run.anomaly_awareness` | Number | 0–N（无上限） | 异常觉醒度；累积触发错误行为或超时停留 +1；驱动怪物状态机切换 |
| `gv.run.clues_found[]` | Array of String | clue_id[] | 本局已收集的线索 ID 列表 |
| `gv.run.events_log[]` | Array of Structure | 见下 | 事件日志，用于死亡复盘 |
| `gv.run.outcome` | String | `escape` / `kill` / `contain` / `miscontain` / `death` / `""` | 本局结算类型；局中为空字符串 |

### gv.run.events_log[] 结构

```
{
  timestamp    : number,   // 局内帧计数或秒数
  event_type   : string,   // 事件类型（见下方枚举）
  source_tag   : string,   // 溯源标签（调试期显示，正式版隐藏至档案）
  room_id      : string,   // 发生房间
  detail       : string    // 可选，附加描述
}
```

**event_type 枚举（部分）**：

| 值 | 含义 |
|---|---|
| `player_noise_high` | 玩家噪声超阈值 |
| `player_exposed` | 玩家曝光（手电+视野范围） |
| `clue_collected` | 线索被收集 |
| `trigger_condition_hit` | 怪物触发条件命中 |
| `monster_state_change` | 怪物状态机切换 |
| `hiding_enter` | 玩家进入躲点 |
| `hiding_exit` | 玩家离开躲点 |
| `broadcast_triggered` | 广播事件触发 |
| `settlement_triggered` | 结算路径触发 |
| `death` | 玩家死亡 |

---

## gv.base — 基地持久状态

| 变量名 | GDevelop 类型 | 范围 / 可选值 | 说明 |
|---|---|---|---|
| `gv.base.pollution` | Number | 0–100 | 基地污染值；分 3 段触发环境层 |
| `gv.base.unlocked_archives[]` | Array of String | archive_id[] | 已解锁档案 ID 列表 |
| `gv.base.radio_relation_score` | Number | -100–100 | 与旧机构的关系分；**第一阶段对玩家隐藏** |
| `gv.base.day_index` | Number | 0–N | 游戏内天数/循环计数 |

### 基地污染分段

| 段 | 范围 | 效果 |
|---|---|---|
| 轻度 | 0–33 | 偶发声音异常 |
| 中度 | 34–66 | 光照偏色 + 物件位移 |
| 重度 | 67–100 | 结构微变 + 原形人格偏移加速 |

---

## gv.archetypes[] — 原形状态数组

> 结构数组，每个元素为一个原形实例。

```
{
  archetype_id        : string,
  source_monster      : string,          // monster_id
  route               : string,          // "humanize" | "horrify" | "tool"
  maturity            : number,          // 0–100；>60 路线不可逆
  stability           : number,          // 0–100
  side_effects[]      : [                // 副作用列表
    {
      type            : string,
      trigger_condition: string,
      effect          : string
    }
  ],
  affinity            : number,          // 0–100；好感度
  hunger              : number,          // 0–100；需定期"喂养"
  sleep_cycles_left   : number           // 剩余沉睡局数；死亡后设为 N
}
```

---

## gv.monsters_runtime — 当前副本怪物实例池

> 运行时结构，副本载入时由 `dungeon_layout.json` 初始化，副本结算后清空。

```
{
  monster_id     : string,
  current_state  : string,   // "Dormant"|"Probing"|"Searching"|"Hunting"|"Punishing"|"Resolved"
  position_x     : number,
  position_y     : number,
  awareness_local: number,   // 该怪物自身的局部 awareness 累计（与 gv.run.anomaly_awareness 叠加）
  last_trigger   : string    // 上次触发的 trigger_condition id
}
```

---

## gv.flags — 全局叙事标志位

| 变量名 | GDevelop 类型 | 可选值 | 说明 |
|---|---|---|---|
| `gv.flags.ending_axis_anomaly` | String | `oppose` / `exploit` / `understand` / `coexist` / `""` | 玩家×异常关系轴累计倾向 |
| `gv.flags.ending_axis_institution` | String | `expose` / `refuse` / `inherit` / `rebuild` / `""` | 玩家×旧机构关系轴累计倾向 |
| `gv.flags.key_decisions[]` | Array of String | decision_id[] | 已触发的关键决策 ID 列表（影响结局变体） |

---

## 存档范围说明

| 变量组 | 基地存档时保存 | 副本节点自动存档时保存 | 副本结算后更新 |
|---|---|---|---|
| `gv.player` | ✅ | ✅ | ✅ |
| `gv.run` | ❌（局结束后清空） | ✅ | ✅（outcome 写入后归档） |
| `gv.base` | ✅ | ❌ | ✅ |
| `gv.archetypes[]` | ✅ | ❌ | ✅ |
| `gv.monsters_runtime` | ❌（副本专属） | ✅ | ❌（结算后清空） |
| `gv.flags` | ✅ | ❌ | ✅ |
