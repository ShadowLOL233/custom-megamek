# Era Report 3145 新装备参数与机制整理

## 文档说明（务必先读）

本文档整理 BattleTech: Era Report 3145（Catalyst Game Labs, 2013）中 Museum Technica 章节出现的 Dark Age 时代新装备/新单位类型。

来源分层规则（本文档严格遵守，便于后续工程实装时溯源）：

- 来源A · 本书定性：直接出自 Era Report 3145 的 Museum Technica（in-universe 描述）。这是第一手设定，但只给机制与特性，不给硬性建造数值。
- 来源B · 已核实规则机制：经 Sarna / Interstellar Operations / Field Manual: 3145 等核对、可溯源的正式规则机制，逐条注明出处。
- 待核验 · 硬参数：吨位 / critical slots / 伤害 / 热量 / 射程 / BV / C-bill 等建造数值。这些不在 Era Report 3145 本体内，正式数据位于 Tactical Operations: Advanced Units & Equipment（TO:AUE）、Interstellar Operations（IO）、Field Manual: 3145（技术评级与可用性）以及对应 record sheet / Master Unit List（MUL）。本文档不臆造这些数值，统一标注为待核验并指向 canonical 来源，留待对照你已有的 TO / IO / Record Sheet PDF 逐项填入。

一句话：机制与特性可信且已分层注源；硬参数一律待核验，不得当作已确认数据使用。

---

## 一、新装甲（Armor）

本书对四种新装甲的总评：多为针对 Jihad 时代弹药的特化产物，因专用性强、对能量/Gauss 等通用武器无增益，故实战部署普遍受限。

### 1. Anti-Penetrative Ablation Armor（俗称 "ablative" armor）

- 类别：BattleMech / 车辆装甲
- 引入方·年代：Draconis Combine 最先在 Draconis Reach 低烈度冲突中测试；DCMS 评价不佳、仅少数 command 部署，后被各国复制
- 来源A 机制与特性：在标准装甲板上叠加一层"肋状（ribbed）"钢，使来袭的穿甲炮弹与 tandem-charge 导弹在抵达内部结构前被扭曲变形；对激光、粒子武器、纯动能弹效果差得多；附加层带来重量与成本上升，部署有限
- 待核验硬参数：points-per-ton、critical slots、tech rating / availability、C-bill。canonical 来源：TO:AUE（Dark Age armor 条目）；技术评级见 Field Manual: 3145

### 2. Heat-Dissipating Armor

- 类别：BattleMech / 车辆装甲
- 引入方·年代：Capellan Confederation（本世纪初）；衍生自 Clan fire-resistant armor
- 来源A 机制与特性：抵御燃烧类武器（flamer、plasma、Inferno missile）对系统的加热效应；关键限制——仅在装甲基本完整时有效。因机甲级须覆盖远大于 battle-armor 级的体积（即便只是轻型机的手臂），其绝缘层与改性密封剂可能在装甲尚未被打穿前就先失效
- 待核验硬参数：points-per-ton、crit slots、tech rating、C-bill、对热量类武器的具体减免规则。canonical 来源：TO:AUE；Field Manual: 3145

### 3. Impact Armor（Impact-Resistant Armor）

- 类别：BattleMech 装甲（竞技场起源）
- 引入方·年代：源自 Solaris VII 等角斗场
- 来源A 机制与特性：专门降低物理（近战）攻击伤害（如 hatchet、sword、mace、机甲拳击）；底layer 用更柔性的密封配方与可在压力下屈服的互锁环，外加厚而柔性的外壳；外观酷似 hardened armor，足以让老兵误判，但对重武器火力完全无效，故几乎不见于战场单位
- 待核验硬参数：points-per-ton、crit slots、对物理攻击的具体减伤规则、tech rating、C-bill。canonical 来源：TO:AUE

### 4. Ballistic-Reinforced Armor（俗称 "reinforced" / "hardened light"）

- 类别：BattleMech / 车辆装甲
- 引入方·年代：首见于 Lyran Commonwealth，经贸易迅速扩散
- 来源A 机制与特性：试图融合 Jihad 时代 hardened armor 与 reactive armor 的优点——两者都对弹道武器（autocannon、Gauss、missile）防护更佳。设计目标是找回常规 hardened armor 损失的机动性，同时避免 reactive armor 可能的灾难性连锁爆炸。成品较 hardened armor 更轻、体积更小，额外一层非 myomer 缆网用于捕获并扭曲直射弹道炮弹与爆炸物；代价是对能量武器无增益、维护相对困难
- 待核验硬参数：points-per-ton、crit slots、对弹道伤害的具体减免、机动性修正、tech rating、C-bill。canonical 来源：TO:AUE；Field Manual: 3145

---

## 二、新武器（Weaponry）

### 5. Re-Engineered Laser（RE Laser，家族：Small / Medium / Large）

- 类别：能量武器（pulse 系，按 Sarna 归类）
- 引入方·年代：Federated Suns，3130
- 来源A 机制与特性（Era Report 3145）：原意是结合 Clan heavy laser 的高威力与 pulse laser 的高精度/高射速。初代过热严重、射程过短（须逼近混战距离才好用），多次修订平衡热量/伤害/射程后，最终成品仅比标准激光略强，但获得一项独特能力：通过高频/短脉冲折中系统的"二连击"——第一击闪掉反射式（glazed-type）特种装甲的反射外层，纳秒后第二击命中同一点补足首击损失的伤害——从而完全抵消 anti-laser 特种装甲的增益。因成本相对高昂，普及有限
- 来源B 已核实规则机制（Sarna / Interstellar Operations p.89；Field Manual: 3145 p.244, p.256-257）：
  - RE Laser 家族无视 Ferro-Lamellor、Hardened、Reflective 三种装甲的减伤效果，对装备这些装甲的目标打出全额伤害
  - 因使用更短脉冲，仅获得 -1 to-hit（不及完整 pulse laser 的命中加成）
  - 兼容 Targeting Computer
  - 除上述穿甲特性外，行为等同同级标准激光
  - Tech Rating E；Availability X / X / E（按时代）
- 待核验硬参数（各 S/M/L 的 tons / crit slots / damage / heat / range / BV / C-bill）：本书与 Sarna 均仅述为"略高于同级标准激光"。确切数值见 IO p.89、TO:AUE 与 MUL；按对照你已有 PDF 逐项填入

### 6. Tight-Stream EMP Cannon（TSEMP Cannon）

- 类别：定向能 / EMP 武器
- 引入方·年代：Republic of the Sphere 研发；源自被弃置的 Word of Blake 研究（其本身基于 Star League 的 Centurion Weapon System）；最初由 RAF 的 Materiel Oversight Division（MOD）用于强制收缴违禁军备（MMRP）
- 来源A 机制与特性（Era Report 3145）：定向 EMP 发生器，旨在不依赖 Jihad 时代 Taser 的鱼叉线与 fusion surge 即可瘫痪敌方机械（含 BattleMech）。Republic 不吝出售，故扩散广泛，但 3145 年仍非常见武器
- 来源B 已核实规则机制（Sarna / Field Manual: 3145；Tactical Operations）：
  - 对吨位低于 200 吨的有动力战斗单位生效，可使其完全停机，或干扰其 targeting / sensor / 电子系统
  - 特种装甲与防御（如 Blue Shield PFD）对该效果无效
  - 电容器（capacitors）若被敌火命中，会像 Gauss rifle 一样爆炸
  - 开火单位自身每次开火都会遭受 sensor / 电子系统干扰（interference）
  - 电容器需充能时间，射击之间须等待（约 10 秒），即标准 TSEMP 无法每回合连续开火
  - 仅能由装备 fission 或 fusion engine 的战斗单位使用
- 关联：Repeating TSEMP（RISC 实验型）——一种可"每回合开火一次"的实验版本，Blackout 前未脱离原型阶段、实战极少；除射速更快外，gameplay 与建造规则与标准 TSEMP 相同（来源B：Sarna；见下文 RISC 技术族）
- 待核验硬参数（tons / crit slots / damage / heat / range / interference 数值 / BV / C-bill）：canonical 来源 Field Manual: 3145、TO / IO、MUL

---

## 三、其他装备（Other Equipment）

### 7. HarJel Repair Systems（HarJel II 与 HarJel III）

- 类别：自修复 / 装甲密封系统
- 引入方·年代：Clan Sea Fox 出品；基于 Homeworlds 原始 HarJel 船体密封技术，并结合 Twycross 发现的化合物
- 来源A 机制与特性（Era Report 3145）：通过泵入机甲装甲板下的超快硬化环氧化合物工作；安装需对单位实质"re-skin"，极其昂贵。除提供常规 HarJel 的敌对环境防破损密封外，还能在装甲"创口"覆盖一层强度足以抵御轻武器火力的化合物，在数秒内"愈合"一定量装甲损伤。重要限制：无法恢复被毁组件、actuator 或内部结构；修复出的装甲为临时性，HarJel-环氧化合物在涂覆后数小时内开始分解；HarJel II 与 III 的差异在于可恢复装甲量级。因 Clan 垄断生产与高昂成本，几乎只见于 Sea Fox 自身部队
- 待核验硬参数（tons / crit slots / 每回合可恢复装甲点数 / II 与 III 的具体差异 / tech rating / C-bill）：canonical 来源 TO:AUE / IO；MUL

### 8. Radical Heat Sink（正名 reclaimed coolant flush injector；命名极不准确）

- 类别：散热 / 应急冷却系统
- 引入方·年代：Federated Suns；为 3049 年 Federated Commonwealth coolant pod 技术的逻辑升级
- 来源A 机制与特性（Era Report 3145）：本书明确指出此名是 misnomer——它既非全新散热技术、本身也不是 heat sink。原 coolant pod 为一次性，此系统通过回收并刷新（reclaim / flush）冷却液，使机甲或战机能更频繁使用其 coolant flush。代价：flush 管线虽经强化与改进绝缘，仍存在随时间累积的破裂风险，尤其在激烈交火中过度依赖它压热时显著上升；故被建议当作"充能有限"的系统、仅在极端紧急时使用
- 待核验硬参数（tons / crit slots / 每次激活散热量 / 破裂判定与失效后果 / tech rating / C-bill）：canonical 来源 Tactical Operations（Radical Heat Sink System 规则）；MUL。注意：TO 中该系统有明确的激活散热值与失效/停机判定，须以 TO 原文为准

---

## 四、新单位类型（New Unit Types）

### 9. QuadVee（Clan Hell's Horses）

- 类别：BattleMech-车辆混合单位（可在战场上转换形态）
- 引入方·年代：Clan Hell's Horses，3130s 初设计；3136 年 Jade Falcon 突袭 Derf 时首次确认实战（一个 Star 的原型，因不熟悉用法或原型缺陷而败给 Falcon）
- 来源A 机制与特性（Era Report 3145）：
  - 可视为已废止的 Land-Air 'Mech 的地面等价物，在"四足机甲全地形模式"与"低姿态履带车辆模式"间快速转换
  - 双座：专职 pilot + 专职 gunner（便于在 MechWarrior 与 TankWarrior 两 subcaste 间搭配，提升精度），但有控制冗余，紧急时任一操作者可代行另一职
  - torso 可 360° 旋转如坦克炮塔；后腿带 wheel-and-track 系统
  - 车辆模式对 gyro 损伤与腿部 actuator 损伤基本免疫
  - 因本质构造为 BattleMech，车辆形态也能入水或在真空作业，无需大改装
  - Golden Ordun（Malvina Hazen）中未见其踪影
- 待核验硬参数 / 建造规则（转换规则、双座规则、可用机型吨位段、tech rating、BV、C-bill）：canonical 来源 Tactical Operations / Interstellar Operations（QuadVee 建造与转换规则）；MUL。MML 实装属特殊 unit type，复杂度高于普通装备

### 10. Colossal-class Superheavy 'Mech（三足超重型，书中为 in-universe 谜团单位）

- 类别：Superheavy BattleMech（tripedal / 三足）
- 引入方·年代：3136 年初首现于前 Republic Territories；来历不明，本书强烈暗示与 Fortress 墙内 Republic 相关
- 来源A 机制与特性（Era Report 3145）：
  - 估计 125–135 吨（轻于 Word of Blake 的 Omega Superheavy，但移动更慢，疑因三足构型）
  - 最显著特征是三足（tripedal）body plan，torso 位于三腿交汇处
  - 可不重新定向双腿、仅靠旋转 torso 改变移动方向，实现"原地转向（turn on a dime）"，以抵消其迟缓的地面速度——本书推测这正是采用三足构型的核心原因
  - torso 可不受阻碍旋转，提供完整 360° 射界
  - 已观察到四种武器配置，代号 Zeus / Hera / Hades / Poseidon；是四种型号还是模块化（modular）尚有争议，但缺乏 Omni 技术的外部标志（如机械化 battle armor 的外接挂点），故模块化可能性被判较低
  - 无可辨识徽记；撤离时登上无外部识别的改装 Overlord DropShip
- 待核验硬参数 / 建造规则（superheavy tripod 建造、确切吨位与各型武器配置、tech rating、BV）：canonical 来源 Tactical Operations / Interstellar Operations（superheavy 与 tripod 规则）；MUL。注意：Poseidon 等代号在后续 canon 中对应具体超重型三足设计，须以正式 record sheet 为准

---

## 五、RISC 技术族（RISC Technology）

定位（来源A · Era Report 3145）：RISC tech 是本书最大技术谜团。叙述者判断其源自 Exarch Levin 在宣布 Fortress 前数周设立的 Institute for Strategic Combat（ISC，位于 Sandhurst，由 Paladin Kaffyd Op Owens 主持），作为收复失地的 R&D。但实战表现并非 übertech——仅略胜常规装备，却伴随灾难性（常为爆炸性）失效；分布毫无规律（被报告出现在 Sea Foxes、Wolf Hunters、Prefecture II 的 Sword of Light 团、Vega Protectorate、以及 Jade Falcon / Wolf / Hell's Horses，但逐一调查归因均不成立）；从无操作者被俘或确认。叙述者推测：其源头把 Territories 当作活体试验场、借他派系外衣测试新装备，以掩盖有部队正从 Fortress 内出来。

本书中以 in-universe 方式瞥见的三件 RISC 装备（仅定性、未给正式名/数值）：

- "hyperlaser"：一台装备它的机甲对强敌两发一击必杀，第三发自爆、机甲被掏空且无残骸可回收（对应 canon 的 RISC Hyper Laser）
- 某种 RISC coolant system：从 Cor Caroli 战场一台所谓 Sea Fox Goshawk 回收（对应 canon 的 RISC 冷却类装备，如 Emergency Coolant System / Heat Sink Override Kit 一类）
- "viral decoy jammer"：从 Kessel 一台被击落的 Wolf Hunter 机甲回收（对应 canon 的 RISC Viral Jammer 类）

来源B 关联（Sarna）：
- Repeating TSEMP（RISC 实验型）：可每回合开火，Blackout 前未脱离原型；除射速外规则同标准 TSEMP
- RISC Laser Pulse Module（实验装备）：可加装于任意标准/ER 激光，使其表现得像 pulse laser；代价是开火时该武器热量上升并占用宝贵空间

完整 RISC 装备目录与硬参数（待核验）：Era Report 3145 不含 RISC 装备的正式建造数据。canonical 来源为 Interstellar Operations（RISC / 实验技术章节）。整族（含 RISC Hyper Laser、RISC Viral Jammers、RISC Heat Sink Override Kit、RISC Emergency Coolant System、RISC Repeating TSEMP、RISC Laser Pulse Module、RISC Advanced Point Defense System、RISC Super-Cooled Myomer 等）的吨位/格数/伤害/热量/失效判定/BV 均须以 IO 原文为准——此处仅登记类别与本书 in-universe 线索，不臆造具体名单或数值。

---

## 六、待核验硬参数汇总清单（对照 TO / IO / FM:3145 / Record Sheet 逐项填入）

装甲（points-per-ton / crit slots / 专属减伤规则 / 机动修正 / tech rating / C-bill）：
- Anti-Penetrative Ablation Armor
- Heat-Dissipating Armor
- Impact Armor
- Ballistic-Reinforced Armor

武器（tons / crits / damage / heat / range / 特殊规则数值 / BV / C-bill）：
- Small / Medium / Large Re-Engineered Laser（机制已确认，仅缺各级具体数值）
- TSEMP Cannon（机制已确认，缺数值）
- Repeating TSEMP（RISC，机制已确认，缺数值）

其他装备：
- HarJel II / HarJel III（每回合恢复装甲量、II/III 差异、tons / crits / C-bill）
- Radical Heat Sink / reclaimed coolant flush injector（激活散热值、破裂/失效判定、tons / crits）

单位类型：
- QuadVee（转换规则、双座规则、适用吨位段、BV、建造约束）
- Colossal superheavy tripod（确切吨位、各型武器配置、建造规则、BV）

RISC 技术族：
- 整族正式名单与硬参数一律以 Interstellar Operations 为准

核验来源缩写对照：
- TO:AUE = Tactical Operations: Advanced Units & Equipment
- IO = Interstellar Operations（RE Laser 见 p.89）
- FM:3145 = Field Manual: 3145（技术评级与可用性；RE Laser 见 p.244、p.256-257）
- MUL = Master Unit List（各设计的实装数值与 BV）
