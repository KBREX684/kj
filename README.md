# KJ_Project —《异常收容：遗留收容所》

2D 顶视角恐怖躲藏 · 异常收容 · 原形养成（单机）  
引擎：GDevelop 5 · 目标分级：R16+

---

## 文档结构

```
docs/
├── GDD_v0.1.md                          # 主设计文档（游戏设计文档全文）
├── templates/
│   ├── dungeon_spec_template.md         # 副本规格表模板
│   └── monster_spec_template.md         # 怪物规格表模板
└── data/
    ├── global_variables.md              # GDevelop 全局变量数据契约
    └── dungeon_layout_schema.md         # dungeon_layout.json 字段规范
```

---

## 快速入口

- **设计总览** → [`docs/GDD_v0.1.md`](docs/GDD_v0.1.md)
- **新建副本** → 复制 [`docs/templates/dungeon_spec_template.md`](docs/templates/dungeon_spec_template.md)，填写后命名为 `dungeon_spec_D<id>.md`
- **新建怪物** → 复制 [`docs/templates/monster_spec_template.md`](docs/templates/monster_spec_template.md)，填写后命名为 `monster_spec_M<id>.md`
- **GDevelop 变量参考** → [`docs/data/global_variables.md`](docs/data/global_variables.md)
- **地图 JSON 格式** → [`docs/data/dungeon_layout_schema.md`](docs/data/dungeon_layout_schema.md)

---

## 当前状态

- [x] GDD v0.1 完成
- [ ] §25 开放问题待拍板（见 GDD 第 25 节）
- [ ] 首个副本规格表（D01）待填写
- [ ] 首只怪物规格表（M01）待填写
- [ ] M1 灰盒原型开发待启动