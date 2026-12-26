# BattleTech: TechManual 建造规则速查报告

> 文档性质：本文是对官方规则书《BattleTech: TechManual》(Catalyst Game Labs / Topps，354 页 PDF，2022 重制版) 内容的整理，属 canon（正史）参照文档，供快速查阅与工程核算。
>
> 隔离声明（重要）：本文件仅整理 BattleTech 正史规则内容。它与本人在本 BattleTech Project 中构建的外天体AU（Outer Sphere AU / 外天体共和国 RoOS / 外天体统合体）无关，不得混入任何 AU 设定；它同样与另一个独立 Project 的瑟斯芬尼亚世界观（Syrsfenia Project）完全无关，二者互不指涉。本书中出现的 XL 引擎、Endo-Steel、Ferro-Fibrous 等技术的参数与年代，一律以正史定义为准，不构成任何 AU 既定设定（如 Improved XL / Improved Light 等），也不并入对话录。
>
> 体例：BattleTech 专有名词（unit type、equipment、rule system 等）一律保留英文；全文不使用加粗；页码均指书内印刷页码；PDF 页码 = 印刷页码 + 2，偏移稳定，文本层干净非扫描。

---

## 一、文档定位与检索体例

TechManual 是 Total Warfare 世代的核心建造规则书，与 Total Warfare（战斗规则）构成一对。Total Warfare 回答"单位如何作战"，TechManual 回答"单位如何被造出来、值多少 C-bill、值多少 BV"。它是本 canon 库中唯一的纯参数源头文档，所有装备工程判断的第一层锚点应优先落在此处，而非各设定书的叙事描述。

覆盖的八类可建造单位：BattleMech、IndustrialMech、ProtoMech、Combat Vehicle、Support Vehicle、Conventional Infantry、Battle Armor、Aerospace Unit（含 Conventional Fighter / Aerospace Fighter / Small Craft / DropShip）。不覆盖 WarShip、JumpShip、Mobile Structure、以及一切 Advanced/Experimental 级技术——那些分别属于 Strategic Operations、Tactical Operations、Interstellar Operations。

物理结构与页码区间（供检索）：

| 区块 | 印刷页 | 说明 |
|---|---|---|
| Introduction | 8–13 | Fiction vs Rules、单位类型概述 |
| Construction Basics | 18–28 | 重量、空间、tech base、Omni、取整规则、Record Sheet |
| BattleMech Tech: A Primer | 30–43 | in-universe 技术散文（非规则） |
| BattleMech Construction | 44–59 | 六步流程 |
| IndustrialMech Construction | 64–75 | 六步流程 |
| ProtoMech Construction | 80–89 | 六步流程 |
| Combat Vehicle Construction | 94–109 | 六步流程 |
| Support Vehicle Construction | 116–139 | 六步流程 |
| Conv. Infantry Construction | 144–155 | 三步流程 |
| Battle Armor Construction | 160–173 | 六步流程 |
| Aerospace Unit Construction | 180–199 | 六步流程 |
| Weapons and Heavy Equipment | 200–273 | 逐件装备的 in-universe 描述 + 建造/游戏规则 + 引入年代 |
| Costs and Availability | 274–301 | 结构造价表、最终造价公式、可用性体系、装备造价与年代总表 |
| Battle Value | 302–322 | BV 三步法、修正表、IS/Clan 装备 BV 全表 |
| Index | 323–340 | — |
| Tables（总表区） | 341–354 | 武器装备总表、命中位置表、Record Sheet 空表 |

全书通行的六步建造流程（各单位类型步骤名称略有差异）：一、设计底盘（tech base / 吨位 / 内构）；二、安装引擎与控制系统（引擎 / 陀螺 / 跳跃 / 座舱 / 特殊肌肉增强）；三、加热沉；四、加装甲；五、加武器弹药与其他装备；六、完成 Record Sheet。Combat Vehicle 与 IndustrialMech 的第三、四步顺序与 BattleMech 相同；Aerospace Unit 则是先装甲后热沉（第三步装甲、第四步热沉）。

---

## 二、建造通则（Construction Basics，印刷页 18–28）

二·一　重量（Weight / Mass）

BattleTech 使用公制。以千克为建造单位的：Battle Armor、ProtoMech、Small Support Vehicle。以吨为建造单位的：BattleMech、IndustrialMech、Combat Vehicle、Medium/Large Support Vehicle、Aerospace Unit。

除 Conventional Infantry 外，所有单位必须在建造前先确定 target weight。未用尽的重量（Unused Weight）要么"浪费"（wasted tonnage），要么按各自建造规则计为 cargo。关键点：即便实际配重不足，单位在游戏与运输上仍按 target weight 计算——一个目标 100 吨、实装 86 吨的 Support Vehicle 在 DropShip 货舱里仍占 100 吨。

Conventional Infantry 是唯一不预设重量的单位类型，其重量在建造完成后倒推，且仅用于运输目的。

二·二　空间（Space / Criticals）

各单位类型的空间体系互不相同，这是建造规则中最容易混淆的部分：

| 单位类型 | 空间体系 | 特征 |
|---|---|---|
| BattleMech / IndustrialMech | Critical Slot | 按部位分配，物件体积决定占格数；可被 critical hit 命中 |
| Battle Armor | Weapon Slot | 按部位（臂/躯干）分配，部分弹药占格 |
| Combat Vehicle | Item Slot | 一物一格，不论体积；弹药免费 |
| Aerospace Fighter | Item Slot | 固定数量，不随吨位变化 |
| Small Craft / DropShip | Weapon Bay | 可通过扩展瞄准系统扩容 |
| ProtoMech | 部位物件数 + 部位重量上限 | 结构件（热沉、跳跃喷口）不占格 |
| Support Vehicle | Item Slot | 重武器占多格，弹药占格 |
| Conventional Infantry | 不追踪 | — |

二·三　技术基础（Technology Base）

两大类：Clan 与 Inner Sphere。Clan 技术更先进、更轻、更强、更紧凑；Inner Sphere 的优势在产业容量——装备更多样、更便宜、更易获取与维护。

- 单位一旦选定 tech base，只能使用该 tech base 可用的装备与部件。
- Shared Technology：部分物件双方都有但参数不同（ER Large Laser、Double Heat Sink），须按本单位 tech base 取值。
- Universal Components：部分物件双方参数完全相同（Single Heat Sink、Standard BattleMech Armor、Standard Internal Structure、Standard Gyro、Standard Cockpit、Jump Jets、Rotor/Lift 装备、Vehicle Control System），可通用。
- ProtoMech 只能是 Clan tech base。
- Support Vehicle 除 tech base 外另有 Tech Rating（A–F），且允许逐部件混用不同 Tech Rating，最终 Tech Rating 取最高者。

二·四　Omni 技术

Omni 单位的"fixed"核心至少包括：底盘（内构/SI 数值与排布）、引擎（类型、评级、占格）、控制系统（座舱、actuator、火控、载具的驱动与升降装备）、装甲（类型与分配）。此外部分武器与最低热沉数也可被指定为 fixed。剩余重量与空间为 pod space。

- 可用 Omni：Aerospace Fighter、BattleMech、Combat Vehicle、Support Vehicle（后两者含 Airship/Fixed-Wing/Naval/VTOL，但这几种在游戏中无额外收益）。
- 禁用 Omni：Conventional Fighter、Conventional Infantry、DropShip、IndustrialMech、ProtoMech、Small Craft。
- Battle Armor 不算真正的 Omni，改用 Modular Equipment Adaptor 逐部位安装。
- OmniMech / 地面 OmniVehicle / 地面 Support OmniVehicle 可搭载一个 Mechanized Battle Armor 班组而无性能损失。
- Omni 加成成本：最终造价 ×1.25（见第十二节）。

二·五　武器五分类（印刷页 20–21）

| 类别 | 可安装单位 | 弹药处理 |
|---|---|---|
| Heavy Weapons | BM / IM / Proto / CV / Aerospace / SV(Medium+) | 须整 bin（通常 1 吨；机枪与 nail/rivet gun 可半吨；Proto 可按发） |
| Medium Weapons | Small SV、装 Armored Glove 的 BA | 首批弹药随武器免费 |
| Light Weapons | Small SV、装 AP Weapon Mount 的 BA | 同 Medium |
| Battle Armor Weapons | 仅 BA | 非导弹类弹药并入武器重量；导弹发射器免费一轮，追加每 4 发占 1 格 |
| Conventional Infantry Weapons | 步兵 | 分 Personal / Standard / Support 三亚类 |

二·六　取整规则（印刷页 21–22）

- Round up：向上取到目标数（可为整数、半数、十分位、或 5 的倍数）。
- Round down：向下取到目标数。
- Round normally：四舍五入，中点向上。
- 重量：一般向上取到 0.5 吨；千克制单位向上取到 1 kg。
- 空间：向上取整。
- 装甲/内构点：向下取整（点数不足 1 点即浪费）。
- 造价与 BV：全过程不取整，仅在最终乘数应用完毕后取整；C-bill 向上取到 0.01；BV 四舍五入到整数（.5 向上）。中间步骤如需简化，可保留小数后三位。

---

## 三、BattleMech 建造（印刷页 44–59）

三·一　Step 1：底盘

吨位范围 20–100 吨，5 吨递增。可选 Biped 或 Four-legged（Quad）。Quad 的四条腿全部取 Legs (Each) 栏，Arms (Each) 栏不适用。

BattleMech Internal Structure Table（印刷页 47）：

| 吨位 | Standard 内构 | Endo-Steel 内构 | Head | CT | LT/RT | Arm(各) | Leg(各) | 最大装甲(双足/四足) |
|---|---|---|---|---|---|---|---|---|
| 20 | 2.0 | 1.0 | 3 | 6 | 5 | 3 | 4 | 69/73 |
| 25 | 2.5 | 1.5 | 3 | 8 | 6 | 4 | 6 | 89/97 |
| 30 | 3.0 | 1.5 | 3 | 10 | 7 | 5 | 7 | 105/113 |
| 35 | 3.5 | 2.0 | 3 | 11 | 8 | 6 | 8 | 119/127 |
| 40 | 4.0 | 2.0 | 3 | 12 | 10 | 6 | 10 | 137/153 |
| 45 | 4.5 | 2.5 | 3 | 14 | 11 | 7 | 11 | 153/169 |
| 50 | 5.0 | 2.5 | 3 | 16 | 12 | 8 | 12 | 169/185 |
| 55 | 5.5 | 3.0 | 3 | 18 | 13 | 9 | 13 | 185/201 |
| 60 | 6.0 | 3.0 | 3 | 20 | 14 | 10 | 14 | 201/217 |
| 65 | 6.5 | 3.5 | 3 | 21 | 15 | 10 | 15 | 211/231 |
| 70 | 7.0 | 3.5 | 3 | 22 | 15 | 11 | 15 | 217/233 |
| 75 | 7.5 | 4.0 | 3 | 23 | 16 | 12 | 16 | 231/247 |
| 80 | 8.0 | 4.0 | 3 | 25 | 17 | 13 | 17 | 247/263 |
| 85 | 8.5 | 4.5 | 3 | 27 | 18 | 14 | 18 | 263/279 |
| 90 | 9.0 | 4.5 | 3 | 29 | 19 | 15 | 19 | 279/295 |
| 95 | 9.5 | 5.0 | 3 | 30 | 20 | 16 | 20 | 293/309 |
| 100 | 10.0 | 5.0 | 3 | 31 | 21 | 17 | 21 | 307/323 |

规律：Standard 内构 = 吨位 × 0.10；Endo-Steel = 吨位 × 0.05（即 Standard 之半）。头部固定 3 点。除头部外各部位装甲上限 = 该部位内构点 ×2；头部装甲上限固定 9 点（不论吨位）。躯干的上限在正面与背面之间分配。

Endo-Steel 占格：IS 14 crit / Clan 7 crit。位置不必连续，可在最终阶段再分配；不可被 critical hit 命中（重掷）。Endo-Steel 只在同 tech base 内可用（IS Endo-Steel 仅 IS 机，Clan Endo-Steel 仅 Clan 机）；Standard 内构双方通用。

三·二　Step 2：引擎与控制系统

引擎评级 = 机甲吨位 × 期望 Walking MP。Running MP = Walking MP × 1.5（向上取整）。评级下限 10、上限 400。

Master Engine Table（印刷页 49，全档 10–400，逐 5 递增）。以下为完整表，单位为吨：

| 评级 | ICE | Fuel Cell | Fission | Compact | Standard | Light | XL |
|---|---|---|---|---|---|---|---|
| 10–25 | 1.0 | 1.0 | 5.0 | 1.0 | 0.5 | 0.5 | 0.5 |
| 30–45 | 2.0 | 1.5 | 5.0 | 1.5 | 1.0 | 1.0 | 0.5 |
| 50–60 | 3.0 | 2.0 | 5.0 | 2.5 | 1.5 | 1.5 | 1.0 |
| 65–75 | 4.0 | 2.5 | 5.0 | 3.0 | 2.0 | 1.5 | 1.0 |
| 80–85 | 5.0 | 3.0 | 5.0 | 4.0 | 2.5 | 2.0 | 1.5 |
| 90–100 | 6.0 | 4.0 | 5.5 | 4.5 | 3.0 | 2.5 | 1.5 |
| 105–110 | 7.0 | 4.5 | 6.5 | 5.5 | 3.5 | 3.0 | 2.0 |
| 115–125 | 8.0 | 5.0 | 7.0 | 6.0 | 4.0 | 3.0 | 2.0 |
| 130–135 | 9.0 | 5.5 | 8.0 | 7.0 | 4.5 | 3.5 | 2.5 |
| 140–145 | 10.0 | 6.0 | 9.0 | 7.5 | 5.0 | 4.0 | 2.5 |
| 150–155 | 11.0 | 7.0 | 10.0 | 8.5 | 5.5 | 4.5 | 3.0 |
| 160–170 | 12.0 | 7.5 | 10.5 | 9.0 | 6.0 | 4.5 | 3.0 |
| 175–180 | 14.0 | 8.5 | 12.5 | 10.5 | 7.0 | 5.5 | 3.5 |
| 185–190 | 15.0 | 9.0 | 13.5 | 11.5 | 7.5 | 6.0 | 4.0 |
| 195 | 16.0 | 10.0 | 14.0 | 12.0 | 8.0 | 6.0 | 4.0 |
| 200–205 | 17.0 | 10.5 | 15.0 | 13.0 | 8.5 | 6.5 | 4.5 |
| 210 | 18.0 | 11.0 | 16.0 | 13.5 | 9.0 | 7.0 | 4.5 |
| 215 | 19.0 | 11.5 | 17.0 | 14.5 | 9.5 | 7.5 | 5.0 |
| 220–225 | 20.0 | 12.0 | 17.5 | 15.0 | 10.0 | 7.5 | 5.0 |
| 230 | 21.0 | 13.0 | 18.5 | 16.0 | 10.5 | 8.0 | 5.5 |
| 235 | 22.0 | 13.5 | 19.5 | 16.5 | 11.0 | 8.5 | 5.5 |
| 240 | 23.0 | 14.0 | 20.5 | 17.5 | 11.5 | 9.0 | 6.0 |
| 245 | 24.0 | 14.5 | 21.0 | 18.0 | 12.0 | 9.0 | 6.0 |
| 250 | 25.0 | 15.0 | 22.0 | 19.0 | 12.5 | 9.5 | 6.5 |
| 255 | 26.0 | 16.0 | 23.0 | 19.5 | 13.0 | 10.0 | 6.5 |
| 260 | 27.0 | 16.5 | 24.0 | 20.5 | 13.5 | 10.5 | 7.0 |
| 265 | 28.0 | 17.0 | 24.5 | 21.0 | 14.0 | 10.5 | 7.0 |
| 270 | 29.0 | 17.5 | 25.5 | 22.0 | 14.5 | 11.0 | 7.5 |
| 275 | 31.0 | 19.0 | 27.5 | 23.5 | 15.5 | 12.0 | 8.0 |
| 280 | 32.0 | 19.5 | 28.0 | 24.0 | 16.0 | 12.0 | 8.0 |
| 285 | 33.0 | 20.0 | 29.0 | 25.0 | 16.5 | 12.5 | 8.5 |
| 290 | 35.0 | 21.0 | 31.0 | 26.5 | 17.5 | 13.5 | 9.0 |
| 295 | 36.0 | 22.0 | 31.5 | 27.0 | 18.0 | 13.5 | 9.0 |
| 300 | 38.0 | 23.0 | 33.5 | 28.5 | 19.0 | 14.5 | 9.5 |
| 305 | 39.0 | 23.5 | 34.5 | 29.5 | 19.5 | 15.0 | 10.0 |
| 310 | 41.0 | 25.0 | 36.0 | 31.0 | 20.5 | 15.5 | 10.5 |
| 315 | 43.0 | 26.0 | 38.0 | 32.5 | 21.5 | 16.5 | 11.0 |
| 320 | 45.0 | 27.0 | 39.5 | 34.0 | 22.5 | 17.0 | 11.5 |
| 325 | 47.0 | 28.5 | 41.5 | 35.5 | 23.5 | 18.0 | 12.0 |
| 330 | 49.0 | 29.5 | 43.0 | 37.0 | 24.5 | 18.5 | 12.5 |
| 335 | 51.0 | 31.0 | 45.0 | 38.5 | 25.5 | 19.5 | 13.0 |
| 340 | 54.0 | 32.5 | 47.5 | 40.5 | 27.0 | 20.5 | 13.5 |
| 345 | 57.0 | 34.5 | 50.0 | 43.0 | 28.5 | 21.5 | 14.5 |
| 350 | 59.0 | 35.5 | 52.0 | 44.5 | 29.5 | 22.5 | 15.0 |
| 355 | 63.0 | 38.0 | 55.5 | 47.5 | 31.5 | 24.0 | 16.0 |
| 360 | 66.0 | 40.0 | 58.0 | 49.5 | 33.0 | 25.0 | 16.5 |
| 365 | 69.0 | 41.5 | 60.5 | 52.0 | 34.5 | 26.0 | 17.5 |
| 370 | 73.0 | 44.0 | 64.0 | 55.0 | 36.5 | 27.5 | 18.5 |
| 375 | 77.0 | 46.5 | 67.5 | 58.0 | 38.5 | 29.0 | 19.5 |
| 380 | 82.0 | 49.5 | 72.0 | 61.5 | 41.0 | 31.0 | 20.5 |
| 385 | 87.0 | 52.5 | 76.5 | 65.5 | 43.5 | 33.0 | 22.0 |
| 390 | 92.0 | 55.5 | 80.5 | 69.0 | 46.0 | 34.5 | 23.0 |
| 395 | 98.0 | 59.0 | 86.0 | 73.5 | 49.0 | 37.0 | 24.5 |
| 400 | 105.0 | 63.0 | 92.0 | 79.0 | 52.5 | 39.5 | 26.5 |

注：Compact / Standard / Light / XL 四栏仅适用于聚变引擎类型。BattleMech 只能用聚变引擎（Compact / Standard / Light / XL 四种），表中非聚变栏是为 IndustrialMech 与 Combat Vehicle 建造准备的。

引擎 tech base：Standard 双方通用；Compact、Light、IS XL 仅 IS；Clan XL 仅 Clan。

'Mech Engine Critical Space Table（印刷页 50）：

| 引擎类型 | IS 占格 | Clan 占格 |
|---|---|---|
| Military Fusion (Standard) | 6（仅 CT） | 6（仅 CT） |
| Extra-light Fusion (XL) | 12（CT 6 + 每侧躯干 3） | 10（CT 6 + 每侧躯干 2） |
| Light Fusion | 10（CT 6 + 每侧躯干 2） | 不可用 |
| Compact Fusion | 3（仅 CT，删去 Record Sheet 上 CT 下三格） | 不可用 |

Master Gyroscope Table（印刷页 50）。陀螺基础重量 = 引擎评级 ÷ 100（向上取整），再乘以下列倍率，最终向上取到 0.5 吨。全部占 CT，且必须连续。

| 陀螺类型 | 重量倍率 | 占格 | tech base |
|---|---|---|---|
| Compact | 1.5 | 2 | 仅 IS |
| Heavy-Duty | 2.0 | 4 | 仅 IS |
| Standard | 1.0 | 4 | 通用 |
| Extra-light (XL) | 0.5 | 6 | 仅 IS |

Jump Jets Table（印刷页 51）。每具喷口提供 1 Jumping MP，仅可装于躯干与腿部。

| 机甲吨位 | Standard JJ（重量/格） | Improved JJ（重量/格） |
|---|---|---|
| 10–55 | 0.5 吨 / 1 | 1 吨 / 2 |
| 60–85 | 1 吨 / 1 | 2 吨 / 2 |
| 90–100 | 2 吨 / 1 | 4 吨 / 2 |

Standard 上限 = Walking MP；Improved 上限 = Running MP。两者均双 tech base 通用。

BattleMech Cockpit Table（印刷页 52）：

| 座舱类型 | 吨 | Cockpit 格 | Sensors 格 | Life Support 格 | 效果 |
|---|---|---|---|---|---|
| Standard | 3 | 1（默认位 3） | 2（位 2、5） | 2（位 1、6） | 无 |
| Small | 2 | 1（位 3） | 2（位 2、4） | 1（位 1） | 所有 Piloting Skill Roll +1 |

Small 座舱仅 IS 可用。Small 座舱另享 BV 最终 ×0.95。

MASC / TSM（印刷页 52）。两者不可同装于同一机甲。

| 系统 | IS 重量 | Clan 重量 | IS 占格 | Clan 占格 |
|---|---|---|---|---|
| MASC | 5%* | 4%* | 5%* | 4%* |
| Triple-Strength Myomer | 0 | 不可用 | 6 | 不可用 |

\* 为机甲总吨位百分比，四舍五入到整吨/整格。MASC 占格须连续；TSM 占格可分散（同 Endo-Steel）。两者均不可 pod-mount，故 OmniMech 若无在基础配置中安装，则任何替代配置都不能有。

三·三　Step 3：热沉

聚变引擎免费提供 10 具热沉，不占重量（但可能占格）。追加每具 1 吨，不论单双。同一机甲只能用一种热沉类型（含免费的 10 具）。

"Critical-free"热沉数 = 引擎评级 ÷ 25（向下取整）。这部分视为引擎的一部分，只随引擎被毁而毁。超出者须逐具分配到 Critical Hit Table。

| 热沉类型 | IS 占格 | Clan 占格 |
|---|---|---|
| Single (Standard) | 1 | 1 |
| Double | 3 | 2 |

OmniMech 注意：替代配置追加的热沉一律 pod-mount 并占格，即使引擎评级本可容纳。故 OmniMech 基础配置应尽量吃满 critical-free 额度。

三·四　Step 4：装甲

BattleMech Armor Table（印刷页 56）。基础 16 点/吨（半吨 8 点）。可半吨为单位安装。

| 装甲类型 | 点数倍率 | IS 占格 | Clan 占格 |
|---|---|---|---|
| Standard | 1.0 | 0 | 0 |
| Stealth | 1.0 | 12* | 不可用 |
| Light Ferro-Fibrous | 1.06 | 7 | 不可用 |
| Ferro-Fibrous (IS) | 1.12 | 14 | 不可用 |
| Ferro-Fibrous (Clan) | 1.2 | 不可用 | 7 |
| Heavy Ferro-Fibrous | 1.24 | 21 | 不可用 |

\* Stealth 的 12 格必须为双臂、双腿、双侧躯干各 2 格（CT 与头部不放），且必须同时装 Guardian ECM Suite。

正算：装甲点 = 吨数 × 16 × 倍率，向下取整。
反算：吨数 = 目标点数 ÷ (16 × 倍率)，向上取到 0.5 吨。反算常导致"浪费点"，属正常。

同一机甲不可混装多种装甲类型。装甲类型/内构类型的选择不改变各部位装甲点上限。

三·五　Step 5：武器、弹药与其他装备

- 绝大多数带格装备须在同一部位内连续占格，例外者在各自条目注明。
- 占 8 格及以上的远程武器可拆分到两个相邻部位（不含腿部），自动取二者中较受限的射界（例：AC/20 拆分于 LT 与 LA，取躯干射界）。
- 弹药：除机枪（含轻/重型）与 nail/rivet gun 外，所有耗弹武器至少装 1 吨弹。机枪与 nail/rivet gun 可半吨。每 bin 占 1 格/吨（向上取整），每格须为同型弹药，但各 bin 不必连续。
- 躯干/腿/头部武器可选前向或后向射界；臂部武器取该臂射界。
- OmniMech 的 lower arm 与 hand actuator 视为 pod-mounted，可拆除腾格。但该臂若装任何型号的 Gauss Rifle、Autocannon 或 PPC，必须先拆除这两个 actuator。

三·六　Step 6：完成 Record Sheet

选对 Biped 或 Quad 空表；填 'Mech Data 区块（名称、吨位、MP）；所有占格件（含装甲、引擎、陀螺、额外热沉、武器、装备、弹药与每 bin 发数）分配到 Critical Hit Table；涂黑多余装甲与内构圆点；核对热沉数值。

---

## 四、IndustrialMech 建造（印刷页 64–75）

与 BattleMech 的关键差异集中在结构、引擎许可、座舱与装甲四处。

四·一　基本参数

- 吨位范围 10–100 吨，5 吨递增（比 BattleMech 多出 10 吨与 15 吨两档）。
- 不可建为 OmniMech，不论 tech base。
- 内构只有一种：IndustrialMech Standard，重量 = 吨位 × 0.20（即标准 BattleMech 内构的两倍），向上取到 0.5 吨。不占 critical slot。
- 20 吨及以上的内构点数与 BattleMech 完全相同（查印刷页 47 表）。10 吨与 15 吨两档另有 Ultra-Light 表：

| 吨位 | Industrial Std 内构 | Endo Steel | Head | CT | LT/RT | Arm(各) | Leg(各) | 最大装甲(双足/四足) |
|---|---|---|---|---|---|---|---|---|
| 10 | 2.0 | 不可用 | 3 | 4 | 3 | 1 | 2 | 41/45 |
| 15 | 3.0 | 不可用 | 3 | 5 | 4 | 2 | 3 | 55/59 |

明确禁止：IndustrialMech 不可用 Endo-Steel 或标准 BattleMech 内构——用了就直接算作 BattleMech。

四·二　引擎、陀螺、跳跃

- 可用引擎：ICE、Fuel Cell、Fission、Standard Fusion。不可用 Compact / Light / XL 聚变。
- 所有 IndustrialMech 引擎不论类型均占标准 6 格（CT）。
- 引擎评级公式同 BattleMech（吨位 × Walking MP），上下限同为 10–400。
- 陀螺：只能用 Standard（4 格 CT）。重量 = 引擎评级 ÷ 100 向上取整。
- 跳跃：只有 Fusion 或 Fission 动力的 IndustrialMech 可装跳跃喷口，且只能用 Standard Jump Jets，上限 = Walking MP。
- 燃料（不在 Total Warfare 中追踪，仅供完整性）：IndustrialMech ICE 基础航程 600 km 或 20,000 Walking MP；Fuel Cell 为 450 km 或 15,000 Walking MP。此容量含于引擎重量内。追加燃料箱见印刷页 244。

四·三　座舱

标准 IndustrialMech 座舱重 3 吨，占格与标准 BattleMech 座舱相同。缺陷：所有攻击 to-hit +1，且不能弹射。

两项可选升级：
- Advanced Fire Control：不占重量与格位，但座舱 C-bill 造价翻倍。安装后取消 +1 to-hit 惩罚，并解锁 Targeting Computer 与 C3 类装备。未装 Advanced Fire Control 的 IndustrialMech 不可使用 Artemis IV、Beagle Active Probe（及 Clan 等价物）、C3/C3i（含 Master 与 Slave）、Targeting Computer。
- Ejection Seat：0.5 吨、1 格（头部）。

四·四　特殊物理增强

IndustrialMech 不可用 MASC 与 Triple-Strength Myomer。可用两项专属：

| 系统 | IS 重量 | Clan 重量 | IS 占格 | Clan 占格 |
|---|---|---|---|---|
| Enviro-Sealing | 10%* | 10%* | 8** | 8** |
| Industrial TSM | 0 | 不可用 | 12 | 不可用 |

\* 总吨位百分比，向上取整吨。\*\* 每个身体部位 1 格（头、三躯干、四肢），共 8 格。Industrial TSM 的 12 格可分散分配。

四·五　热沉与装甲

IndustrialMech Bonus Heat Sinks Table（印刷页 71）：

| 引擎类型 | 免重量热沉 |
|---|---|
| ICE | 0 |
| Fuel Cell | 1 |
| Fission | 5 |
| Fusion | 10 |

只能用 Single（Standard）热沉。critical-free 数同样为引擎评级 ÷ 25 向下取整。

IndustrialMech Armor Table（印刷页 72）。基础 16 点/吨：

| 装甲类型 | 点数倍率 | BAR |
|---|---|---|
| Heavy Industrial | 1.0 | 10 |
| Industrial | 0.67 | 10 |
| Commercial | 1.5 | 5 |

BAR（Barrier Armor Rating）低于 10 者在受击时按 Total Warfare 的 BAR 规则处理。Commercial 装甲虽点数最多，但 BAR 5 意味着极易被贯穿。

---

## 五、ProtoMech 建造（印刷页 80–89）

只能用 Clan tech base，不可 Omni，不可载货。以千克为建造单位。

五·一　结构与装甲

ProtoMech Structure and Armor Table（印刷页 82）。内构重量 = 总重 × 0.10。括号内为该部位最大装甲点。

| 总吨 | 内构重量 | Head | Torso | Arms(各) | Legs(共) | Main Gun* | 最大装甲(无/有主炮) |
|---|---|---|---|---|---|---|---|
| 2 | 200 kg | 1 (3) | 2 (4) | 1 (2) | 2 (4) | 1 (3) | 15/18 |
| 3 | 300 kg | 1 (3) | 3 (6) | 1 (2) | 2 (4) | 1 (3) | 17/20 |
| 4 | 400 kg | 1 (4) | 4 (8) | 1 (2) | 3 (6) | 1 (3) | 22/25 |
| 5 | 500 kg | 1 (4) | 5 (10) | 1 (2) | 3 (6) | 1 (3) | 24/27 |
| 6 | 600 kg | 2 (5) | 6 (12) | 2 (4) | 4 (8) | 1 (3) | 33/36 |
| 7 | 700 kg | 2 (5) | 7 (14) | 2 (4) | 4 (8) | 1 (3) | 35/38 |
| 8 | 800 kg | 2 (6) | 8 (16) | 2 (4) | 5 (10) | 1 (3) | 40/43 |
| 9 | 900 kg | 2 (6) | 9 (18) | 2 (4) | 5 (10) | 1 (3) | 42/45 |

\* Main Gun 为可选部件，未安装时该位置不提供内构与装甲。

ProtoMech 装甲：50 kg / 点。ProtoMech 不使用 critical slot 体系。

五·二　引擎与跳跃

ProtoMech 引擎评级 = ProtoMech 吨位 × Running MP（注意：用 Running 而非 Walking）。Running MP = Walking MP × 1.5 向上取整。评级下限 1、上限 400。只能用 Standard Fusion。

引擎重量：
- 评级 39 及以下：评级 × 25 kg。
- 评级 40 及以上：查 Master Engine Table（印刷页 49），非 5 的倍数者向上取到下一档。

ProtoMech Jump Jet Weight Table：

| ProtoMech 重量 | 每 Jumping MP 重量 |
|---|---|
| 2–5 吨 | 50 kg |
| 6–9 吨 | 100 kg |

Jumping MP 上限 = Walking MP。ProtoMech 跳跃喷口视为装于腿部与后躯干，不占格。只能用 ProtoMech 专用喷口。

五·三　座舱、热沉、特殊增强

- 座舱与控制系统固定 500 kg（含驾驶员与支持系统）。
- ProtoMech 热沉 250 kg/具，不占格。ProtoMech 不追踪热量，但所有能量武器必须有足够热沉覆盖其热值。
- ProtoMech Myomer Booster：MASC 的 Proto 版，提供 Running MP = Walking MP × 2 的加速。重量为每吨 25 kg。

五·四　武器安置限制

ProtoMech Location Restrictions Table（印刷页 87）：

| 部位 | 最多物件数* | 最大总重 |
|---|---|---|
| Head | 0 | 0 |
| Torso | 2** | 2,000 kg** |
| Arms（各） | 1 | 500 kg |
| Legs | 0 | 0 |
| Main Gun | 1 | 无限制 |

\* 多管导弹发射器计为一件武器。\*\* 躯干上限为两件合计重量；躯干武器亦可后向安装。

ProtoMech 武器重量与 BattleMech 版本相同，例外是导弹发射器可按单管安装。弹药可按发安装（其他单位须整 bin）。

---

## 六、Combat Vehicle 建造（印刷页 94–109）

六·一　运动类型与基本限制

Combat Vehicle Motive Types Table（印刷页 96）：

| 运动类型 | 最大吨位 | 禁行地形 |
|---|---|---|
| Hover | 50 | Woods（轻与重） |
| Naval (Displacement Hull) | 300 | 除 Water(Depth 1+) 外全部 |
| Naval (Hydrofoil) | 100 | 除 Water(Depth 1+) 外全部 |
| Naval (Submarine) | 300 | 除 Water(Depth 1+) 外全部 |
| Tracked | 100 | Woods（重）、Water(Depth 1+) |
| VTOL | 30 | 同高度的任何 Woods、Hills、建筑* |
| Wheeled | 80 | Rough、Rubble、Woods（轻与重）、Water(Depth 1+) |
| WiGE | 80 | 同高度的任何 Woods、Hills、建筑 |

\* VTOL 不可在 High-Altitude Map 上活动。

Record Sheet 对应：Hover/Tracked/Wheeled/WiGE → Ground；Naval 三种 → Naval；VTOL → VTOL。

六·二　内构与物件格

- 内构重量 = 总吨位 × 0.10，向上取到 0.5 吨。不可用 Endo-Steel 等减重结构。
- 每部位（含可选炮塔）内构点 = 总吨位 × 0.10，向上取整。
- 物件格 = 5 + (吨位 ÷ 5)，向下取整。所有武器与装备一律占 1 格，不论体积；弹药免费不占格。
- Maximum Armor Factor 不由内构决定，而由吨位决定（见下）。

六·三　引擎

基础引擎评级 = 吨位 × 期望 Cruising MP；最终评级 = 基础评级 − Suspension Factor。Flank MP = Cruising MP × 1.5 向上取整。评级下限 10、上限 400，且须向上取到 5 的倍数。

Combat Vehicle Suspension Factors（印刷页 100）：

| 运动类型（吨位） | Suspension Factor |
|---|---|
| Hovercraft 01–10 / 11–20 / 21–30 / 31–40 / 41–50 | 40 / 85 / 130 / 175 / 235 |
| Naval–Hydrofoil 01–10 / 11–20 / 21–30 / 31–40 / 41–50 | 60 / 105 / 150 / 195 / 255 |
| Naval–Hydrofoil 51–60 / 61–70 / 71–80 / 81–90 / 91–100 | 300 / 345 / 390 / 435 / 480 |
| Naval Displacement Hull（全部） | 30 |
| Naval Submarine（全部） | 30 |
| Tracked（全部） | 0 |
| VTOL 01–10 / 11–20 / 21–30 | 50 / 95 / 140 |
| Wheeled（全部） | 20 |
| WiGE 01–15 / 16–30 / 31–45 / 46–80 | 45 / 80 / 115 / 140 |

关键修正：Combat Vehicle 安装任何形式的聚变引擎，其查表重量须 ×1.5（向上取到 0.5 吨），以反映额外屏蔽。ICE 不加倍。

Hovercraft 最低引擎重量 = 总吨位 × 0.20（含屏蔽后）。不足者自动增重但不增性能。WiGE 最低 5 Cruising MP。

Combat Vehicle Engine Space Table（印刷页 101）：

| 引擎类型 | IS 损失格数 | Clan 损失格数 |
|---|---|---|
| ICE | 0 | 0 |
| Military Fusion (Standard) | 0 | 0 |
| Extralight Fusion (XL) | 2 | 1 |
| Light Fusion | 1 | 不可用 |
| Compact Fusion | −1（即多送 1 格） | 不可用 |

Tech base：ICE 与 Standard Fusion 通用；Compact / Light / IS XL 仅 IS；Clan XL 仅 Clan。

六·四　升降装备与控制系统

- Lift/Dive Equipment 或 Rotors：VTOL 用 rotor，Hover/Hydrofoil/WiGE 用 lift equipment，Submarine 用 dive equipment。一律为总吨位 × 0.10，向上取到 0.5 吨。不占物件格。
- Control Systems：总吨位 × 0.05，向上取到 0.5 吨，不论运动类型。不占物件格。
- 乘员：每 15 吨（或不足部分）1 名。
- Combat Vehicle 不可跳跃，不可用 MASC 与 TSM。
- Trailer：无引擎的拖车不需引擎、控制系统与乘员；若需独立作战则最低引擎评级 10。Tractor/Trailer 组合的 Cruise MP = (主车引擎评级 + 组合中最低 Suspension Factor) ÷ 组合总重，向下取整。

六·五　热沉与装甲

只有装能量武器的 Combat Vehicle 才需要热沉，最低数 = 全部能量武器同时开火的总热量。聚变引擎免费 10 具；ICE 无免费热沉。追加每具 1 吨。只能用 Single 热沉。热沉不占物件格。

Combat Vehicle Armor Table（印刷页 105）：

- Maximum Armor Factor = (3.5 × 吨位) + 40，向下取整。
- 基础 16 点/吨。
- VTOL 的 Rotor 部位装甲上限固定 2 点；其余部位无单独上限。

| 装甲类型 | 点数倍率 | IS 损失格数 | Clan 损失格数 |
|---|---|---|---|
| Standard | 1.0 | 0 | 0 |
| Light Ferro-Fibrous | 1.06 | 1 | 不可用 |
| Ferro-Fibrous (IS) | 1.12 | 2 | 不可用 |
| Ferro-Fibrous (Clan) | 1.2 | 不可用 | 1 |
| Heavy Ferro-Fibrous | 1.24 | 3 | 不可用 |

---

## 七、Support Vehicle 建造（印刷页 116–139）

Support Vehicle 是全书参数体系最独立的一类，引入了 Tech Rating（A–F）与 Chassis Modification 两套乘数机制。

七·一　运动类型、尺寸类与基础值

Master Support Vehicle Weight Table（印刷页 121）：

| 运动类型（尺寸） | 重量区间（吨） | 最低 Tech / 基础可用性 | Base Chassis Value | Base Engine Value |
|---|---|---|---|---|
| Airship (Small) | 0.100–4.999 | A / C-D-C | 0.20 | 0.004 |
| Airship (Medium) | 5–300 | B / D-E-D | 0.25 | 0.008 |
| Fixed-Wing (Small) | 0.100–4.999 | B / C-D-C | 0.08 | 0.005 |
| Fixed-Wing (Medium) | 5–100 | B / C-D-C | 0.10 | 0.010 |
| Fixed-Wing (Large) | 100.5–200 | B / D-E-D | 0.15 | 0.015 |
| Hover (Small) | 0.100–4.999 | C / A-B-A | 0.20 | 0.0025 |
| Hover (Medium) | 5–50 | C / A-B-A | 0.25 | 0.004 |
| Hover (Large) | 50.5–100 | C / B-C-B | 0.30 | 0.008 |
| Naval (Small) | 0.100–4.999 | A / C-D-C | 0.12 | 0.004 |
| Naval (Medium) | 5–300 | A / C-D-C | 0.15 | 0.007 |
| Tracked (Small) | 0.100–4.999 | B / B-C-B | 0.13 | 0.006 |
| Tracked (Medium) | 5–100 | B / B-C-B | 0.15 | 0.013 |
| Tracked (Large) | 100.5–200 | B / C-D-C | 0.25 | 0.025 |
| VTOL (Small) | 0.100–4.999 | C / C-D-C | 0.20 | 0.002 |
| VTOL (Medium) | 5–30 | C / C-D-C | 0.25 | 0.0025 |
| VTOL (Large) | 30.5–60 | C / D-E-D | 0.30 | 0.004 |
| Wheeled (Small) | 0.100–4.999 | A / A-A-A | 0.12 | 0.0025 |
| Wheeled (Medium) | 5–80 | A / A-B-A | 0.15 | 0.0075 |
| Wheeled (Large) | 80.5–160 | A / B-C-B | 0.18 | 0.015 |
| WiGE (Small) | 0.100–4.999 | C / B-C-B | 0.12 | 0.003 |
| WiGE (Medium) | 5–80 | C / B-C-B | 0.15 | 0.005 |
| WiGE (Large) | 80.5–240 | C / C-D-C | 0.17 | 0.006 |

物件格 = 5 + (吨位 ÷ 10)，向下取整。注意与 Combat Vehicle 的 ÷5 不同。

Airship 与 Fixed-Wing 使用 Aerospace Fighter 的移动与战斗规则（Airship 不可上 High-Altitude Map；Fixed-Wing 可在 Ground Row 与 Row 1）。

七·二　Technology Rating

Technology Rating Table（印刷页 122）：

| Tech Rating | 技术层级 | 典型单位 |
|---|---|---|
| A | Primitive（19 至 20 世纪初） | Wheeled Support Vehicle、Small Airship |
| B | Low-Tech（20 世纪末） | Tracked SV、Fixed-Wing SV |
| C | Common Tech（21–22 世纪） | Hovercraft SV、VTOL SV |
| D | High-Tech（Age of War 与继承战争） | Combat Vehicle、BattleMech |
| E | Advanced（Star League / 3050 后 IS） | IS OmniMech、OmniVehicle |
| F | Hyper-Advanced（Clan / 3065 后 IS） | Clan OmniMech、OmniVehicle |

七·三　结构与底盘修改

结构重量 = Base Chassis Value × Tech Rating Multiplier × 各 Chassis Modification Multiplier × 总吨位。

Tech Rating Multiplier：A 1.60 / B 1.30 / C 1.15 / D 1.00 / E 0.85 / F 0.66。

Chassis Modifications Table（印刷页 123，节选重量乘数）：

| 修改 | 最低 Tech | 重量乘数 | 限制 |
|---|---|---|---|
| Amphibious | C | 1.75 | Hover 与 Naval 不可 |
| Armored | A | 1.5 | Airship 不可 |
| Bicycle | A | 0.75 | 仅 Small Wheeled/Hover |
| Convertible | A | 1.1 | 仅 Wheeled/Tracked/Hover |
| Dune Buggy | B | 1.5 | 仅 Wheeled |
| Environmental Sealing | B | 2 | 无限制 |
| Hydrofoil | B | 1.7 | 仅 Naval（≤100 吨） |
| Monocycle | B | 0.5 | 仅 Small Wheeled/Hover |
| Off-Road | B | 1.5 | 仅 Wheeled |
| Omni | E | 1 | 无限制 |
| Prop | B | 1.2 | 仅 Fixed-Wing |
| Snowmobile | B | 1.75 | 仅 Wheeled/Tracked |
| STOL | C | 1.5 | 仅 Fixed-Wing |
| Submersible | B | 1.8 | 仅 Naval |
| Tractor (Wheel/Track) | A | 1.2 | 对应类型 |
| Tractor (Naval) | A | 1.2 | 仅 Naval |
| Trailer | A | 0.8 | 仅 Wheeled/Tracked |
| Ultra-Light | D | 0.5 | 仅 Small SV |
| VSTOL | C | 2 | 仅 Fixed-Wing |

互斥关系：Armored 与 Ultra-Light 不可并用；Bicycle 与 Monocycle 不可并用；Snowmobile 与 Dune Buggy 互斥，且二者均不可与 Amphibious 或 Off-Road 并用。

七·四　引擎

Movement Factor（非 Airship/Fixed-Wing）= 4 + (Cruising MP)²
Movement Factor（Airship/Fixed-Wing）= 4 + (Safe Thrust)²
引擎重量 = Base Engine Value × Movement Factor × Engine Weight Multiplier × 总吨位

Engine Weight Multiplier（按 Tech Rating）与燃料百分比：

| 引擎类型 | A | B | C | D | E | F | 燃料（每 100 km 占引擎重量%） |
|---|---|---|---|---|---|---|---|
| Steam | 4.0 | 3.5 | 3.0 | 2.8 | 2.6 | 2.5 | 3 |
| Internal Combustion (ICE) | NA | 3.0 | 2.0 | 1.5 | 1.3 | 1.0 | 1 |
| Electric (Battery) | NA | NA | 1.5 | 1.2 | 1.0 | 0.8 | 5 |
| Electric (Fuel Cell) | NA | NA | 1.2 | 1.0 | 0.9 | 0.7 | 1.5 |
| Electric (Solar) | NA | NA | 5.0 | 4.5 | 4.0 | 3.5 | NA |
| Fission | NA | NA | 1.75 | 1.5 | 1.4 | 1.3 | NA |
| Fusion | NA | NA | 1.5 | 1.0 | 0.75 | 0.5 | NA |

Hover Support Vehicle 最低引擎重量 = 总吨位 × 0.20。Fixed-Wing 只有带 Prop-Driven 修改时才能用 Electric 类引擎。Airship 最大 Safe Thrust 为 2，且可按 0.25 递增选取推力点。

七·五　装甲

Support Vehicle Armor Table（印刷页 134）。最大装甲因子：

| 类型 | 最大装甲点 |
|---|---|
| Airship、Naval | 4 + (0.334 / 吨) |
| WiGE | 4 + (0.5 / 吨) |
| Fixed-Wing、Hover、VTOL | 4 + (1 / 吨)* |
| Tracked、Wheeled | 4 + (2 / 吨) |

\* VTOL 的 Rotor 位固定上限 2 点。全部向下取整。

装甲按 BAR 分级，每点重量（kg）随 Tech Rating 变化（节选，BAR 2–4）：

| BAR | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 2 | 40 | 25 | 16 | 13 | 12 | 11 |
| 3 | 60 | 38 | 24 | 19 | 17 | 16 |
| 4 | NA | 50 | 32 | 26 | 23 | 21 |

完整 BAR 2–10 表见印刷页 134。Support Vehicle 装甲不减少物件格。装甲 Tech Rating 若高于底盘，会拉高整车 Tech Rating。

---

## 八、Conventional Infantry 建造（印刷页 144–155）

八·一　运动类型

Conventional Infantry Motive Types Table（印刷页 145）：

| 运动类型 | 每班最多 | 每排最多 | MP（类型） | 禁行地形 |
|---|---|---|---|---|
| Foot | 10 | 30 | 1（Ground） | Water（任意） |
| Motorized | 10 | 30 | 3（Ground） | Water（任意） |
| Jump | 10 | 30 | 3（Jump） | Water（任意） |
| Mechanized (Hover) | 5 | 20 | 5（Hover） | Woods（任意） |
| Mechanized (Tracked) | 7 | 28 | 3（Tracked） | Woods（重）、Water(Depth 1+) |
| Mechanized (Wheeled) | 6 | 24 | 4（Wheeled） | Rough、Rubble、Woods（任意）、Water(Depth 1+) |

八·二　编制（按 tech base / 势力）

Conventional Infantry Formations Table（印刷页 147），格式为「每班人数 / 每排班数」：

| Tech Base（势力） | Foot | Motorized | Jump | Mech: Hover | Mech: Wheeled | Mech: Tracked |
|---|---|---|---|---|---|---|
| Clan（全部） | 5/5 | 5/5 | 5/4 | 5/4 | 5/4 | 5/4 |
| IS 通用 / 雇佣兵 | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| Capellan Confederation | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| Draconis Combine | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| Federated Suns | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| Free Rasalhague Republic | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| Free Worlds League | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| Lyran Alliance | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| ComStar / Word of Blake | 6/6* | 6/6* | 6/5 | 5/4 | 6/4 | 6/4 |
| Periphery（主要势力） | 7/4 | 7/4 | 7/3 | 5/4 | 6/4 | 7/4 |
| Marian Hegemony | 10/10* | 10/10* | 10/5* | 5/4 | 5/4 | 5/4 |
| Taurian Concordat | 10/3 | 10/3 | 10/3 | 5/4 | 5/4 | 5/4 |
| Calderon Protectorate | 10/3 | 10/3 | 10/3 | 5/4 | 5/4 | 5/4 |

\* 超编排须尽量均分为多个 sub-platoon 分别处理。不论势力，每排最多 5 个班。

八·三　武器分类

Infantry Weapon Classifications Table（印刷页 148）：

| 项 | 建造影响 | 游戏影响 |
|---|---|---|
| Class = Small 或 Medium | 无 | 不适用 |
| Type = Melee | 计为 Primary 武器* | 仅 0 格攻击* |
| Type = Standard | 计为 Primary 武器 | 常规 |
| Type = Support | 计为 Secondary 武器 | 常规 |

\* Mechanized 步兵不可用 Melee 武器。

伤害类型代码：(B) Ballistic、(E) Energy、(M) Missile、(P) Point-Blank（0 格 +1 to-hit，Mechanized 不可用）。

特殊代码：A 防空（可攻击空中航空单位）；B Heavy Burst（0 格 −1 to-hit，对常规步兵 +1D6 伤害，须至少每班 2 人配备）；F 火焰类（可选择将伤害值作为热量施加）；N 非贯穿（仅影响其他常规步兵）。

八·四　造价

Base Trooper Cost = 2,000 × √(武器造价)，再乘运动类型倍率：Foot ×1.0、Motorized ×1.6、Jump ×2.6、Mechanized（Hover/Wheeled/Tracked 均）×3.2；Anti-'Mech 训练与装备 ×5.0。全排造价 = 单兵造价 × 人数。步兵没有独立的"结构造价"，此值即为最终值。

---

## 九、Battle Armor 建造（印刷页 160–173）

九·一　重量类与底盘

Battle Armor Structure Weights Table（印刷页 163）：

| 重量类 | 全套重量（kg） | Clan 底盘（kg） | IS 底盘（kg） | Humanoid 武器格（每臂/躯干） | Quad 武器格（躯干） |
|---|---|---|---|---|---|
| PA(L) / Exoskeleton | 80–400 | 130* | 80 | 2 / 2 | 不适用 |
| Light | 401–750 | 150 | 100 | 2 / 4 | 5 |
| Medium | 751–1000 | 250 | 175 | 3 / 4 | 7 |
| Heavy | 1001–1500 | 400 | 300 | 3 / 6 | 9 |
| Assault | 1501–2000 | 700 | 550 | 4 / 6 | 11 |

\* Clan 制工业外骨骼可由设计者选择使用 IS 底盘重量。

九·二　运动系统

Battle Armor Ground MP Table（印刷页 165）：

| 重量类 | 最低（免费）Ground MP（Humanoid/Quad） | 最高 Ground MP（Humanoid/Quad） | 每追加 1 MP 重量（kg） |
|---|---|---|---|
| PA(L) / Exoskeleton | 1 / 不适用 | 3 / 不适用 | 25 |
| Light | 1 / 2 | 3 / 5 | 30 |
| Medium | 1 / 2 | 3 / 5 | 40 |
| Heavy | 1 / 2 | 2 / 4 | 80 |
| Assault | 1 / 2 | 2 / 4 | 160 |

Battle Armor Non-Ground Motive Systems Table（印刷页 165），重量单位 kg/MP：

| 重量类 | Jump 最大 MP / 重量 | VTOL 最大 MP / 重量（仅 Clan） | UMU 最大 MP / 重量（仅 Clan） |
|---|---|---|---|
| PA(L) / Exoskeleton | 3 / 25 | 7 / 30 | 5 / 45 |
| Light | 3 / 25 | 6 / 40 | 5 / 45 |
| Medium | 3 / 50 | 5 / 60 | 4 / 85 |
| Heavy | 2 / 125 | 不可用 | 3 / 160 |
| Assault | 2 / 250 | 不可用 | 2 / 250 |

Quad 型不可安装非 Ground 运动系统。

九·三　装甲

最大装甲点：PA(L)/Exoskeleton 2、Light 6、Medium 10、Heavy 14、Assault 18。

Battle Armor Armor Types（印刷页 169），重量单位为 kg/点：

| 装甲类型 | Clan | IS | 占格 | 特殊能力 |
|---|---|---|---|---|
| Standard | 25 | 50 | 0 | 无 |
| Standard (Advanced) | — | 40 | 5 | 无 |
| Standard (Prototype) | — | 100 | 4 | 无 |
| Stealth (Basic) | 30 | 55 | 3 | 射程修正 0/+1/+2；对探测器隐形 |
| Stealth (Standard) | 35 | 60 | 4 | 射程修正 +1/+1/+2；对探测器隐形 |
| Stealth (Improved) | 35 | 60 | 5 | 射程修正 +1/+2/+3；对探测器隐形 |
| Stealth (Prototype) | — | 100 | 4 | 射程修正 0/+1/+2；对探测器隐形 |
| Fire Resistant | 30 | — | 5 | 免疫致热武器伤害 |
| Mimetic | — | 50 | 7 | 移动修正 +3/+2/+1/0 |

九·四　机械手与能力

Battle Armor Capabilities Table（印刷页 167）：

| 重量类与特征 | Swarm | Leg | Mechanized BA | 最低机械手要求 |
|---|---|---|---|---|
| Quad（任意） | 否 | 否 | 否 | 不适用 |
| PA(L) / Exoskeleton | 是 | 是 | 是 | 2 Armored Glove；或 2(1) Basic Manipulator；或 1 Battle Claw |
| Light | 是 | 是 | 是 | 同上 |
| Medium | 是 | 是 | 是 | 2(1) Basic Manipulator；或 1 Battle Claw |
| Heavy | 否 | 否 | 是 | 1 Basic Manipulator；或 1 Battle Claw |
| Assault | 否 | 否 | 否 | 不适用 |
| 装 UMU | 否 | 是 | 是 | 按重量类 |

Magnetic Clamps：仅 IS、仅 Humanoid、仅 Heavy 及以下。30 kg、2 武器格。可使非 Omni 单位适用 Mechanized BA 规则，但不因此获得 Anti-'Mech 攻击能力。不可与 UMU 并用。

九·五　武器安置与编队

Battle Armor Weapon Limits Table（印刷页 171）：

| 部位 | 最大武器负载 |
|---|---|
| Arms（Humanoid） | 1 反机甲武器 + 1 反人员武器挂点；或 2 反人员武器挂点 |
| Body（Humanoid） | 2 反机甲武器 + 2 反人员武器挂点 |
| Body（Quad） | 4 反机甲武器 + 4 反人员武器挂点 |

导弹补给：每 4 发（向上取整）占 1 武器格。弹药不可与发射器分置，不可跨发射器共享。IS 制躯干挂载导弹发射器的战甲，在抛弃发射器前不可跳跃、不可执行 Swarm 与 Leg 攻击——故 IS 战甲若同时要跳跃与躯干导弹，必须将其设为 Detachable Missile Pack。

Formations Table（印刷页 172，每班人数）：Clan 全部 5 人；IS 通用与多数大国 4 人；ComStar/Word of Blake 6 人；Marian Hegemony 5 人。任何战甲班不得超过 6 人。

---

## 十、Aerospace Unit 建造（印刷页 180–199）

十·一　单位类型

Aerospace Unit Types Table（印刷页 182）：

| 类型 | 重量区间（吨） | 游戏限制 |
|---|---|---|
| Conventional Fighter | 5–50 | 仅大气层内；High-Altitude Map 上限于 Ground Row 与 Row 1 |
| Aerospace Fighter | 5–100 | 大气与太空 |
| Small Craft (Aerodyne) | 100–200 | 大气与太空 |
| Small Craft (Spheroid) | 100–200 | 大气与太空（大气中仅可起降与悬停） |
| DropShip (Aerodyne) | 200–35,000 | 大气与太空 |
| DropShip (Spheroid) | 200–100,000 | 大气与太空（大气中仅可起降与悬停） |

除 Conventional Fighter 外全部自带 VSTOL 能力。

射界：Aerodyne 系（含全部 Fighter）为 Nose / Left Wing / Right Wing / Aft 四弧；Spheroid 系为 Nose / Fore-Left / Fore-Right / Aft-Left / Aft-Right / Aft 六弧。两侧（翼）武器必须左右完全相同。

十·二　引擎

- Aerospace Fighter：基础引擎评级 = 吨位 × (期望 Safe Thrust − 2)
- Conventional Fighter：基础引擎评级 = 吨位 × 期望 Safe Thrust
- Small Craft / DropShip：Base Movement Factor = 吨位 × 期望 Safe Thrust
- 全部：Max Thrust = Safe Thrust × 1.5（向上取整）

| 单位类型 | 引擎重量 | 允许引擎类型 |
|---|---|---|
| Conventional Fighter | 查 Master Engine Table；聚变引擎 ×1.5（向上取 0.5 吨） | ICE、Fusion（按 tech base） |
| Aerospace Fighter (Clan) | 查 Master Engine Table | 仅 Fusion（Std、XL） |
| Aerospace Fighter (IS) | 查 Master Engine Table | 仅 Fusion（Std、Light、XL、Compact） |
| Small Craft / DropShip (Clan) | Base Movement Factor × 0.061 | 仅 Fusion |
| Small Craft / DropShip (IS) | Base Movement Factor × 0.065 | 仅 Fusion |

全部向上取到 0.5 吨。

十·三　Structural Integrity

| 单位类型 | 最低 SI | 最高 SI | SI 重量 |
|---|---|---|---|
| Conventional / Aerospace Fighter | * | * | 0 |
| Small Craft / DropShip (Aerodyne) | Max Thrust × 1 | Max Thrust × 30 | (SI × 吨位) ÷ 200 |
| Small Craft / DropShip (Spheroid) | Max Thrust × 1 | Max Thrust × 30 | (SI × 吨位) ÷ 500 |

\* Fighter 取 Safe Thrust 与吨位 10%（向下取整）中的较大值，且不花重量。SI 重量向上取到 0.5 吨。

十·四　控制系统与乘员

| 单位 | 控制系统重量 | 基础最低乘员 |
|---|---|---|
| Conventional Fighter | 吨位 × 0.10 | 1 |
| Aerospace Fighter | 3 吨（固定） | 1 |
| Small Craft | 吨位 × 0.0075 | 3 |
| DropShip (Civilian) | 吨位 × 0.0075 | 3 + 每 5,000 吨 1 人（向上取整） |
| DropShip (Military) | 吨位 × 0.0075 | 4 + 每 5,000 吨 1 人（向上取整） |

Fighter/Small Craft 向上取 0.5 吨；DropShip 向上取整吨。炮手另计：标准武器每 6 件 1 人（向上取整），Capital 武器每件 1 人。每 5 名乘员中 1 名应视为军官。

Conventional Fighter 的 VSTOL 装备占总吨位 5%（向上取 0.5 吨）。Aerospace Fighter 与 Aerodyne Small Craft 已自带 VSTOL，但可另装该装备以消除大气中垂直着陆的 +2 惩罚。

十·五　装甲

Aerospace Armor Points Per Ton Table（印刷页 191，格式为 Clan/IS）：

| 单位类型 | Standard | Light Ferro-Alum. | IS Ferro-Alum. | Clan Ferro-Alum. | Heavy Ferro-Alum. |
|---|---|---|---|---|---|
| Conventional Fighter | 16 / 16 | NA / 16.96 | NA / 17.92 | 19.2 / NA | NA / 19.84 |
| Aerospace Fighter | 16 / 16 | NA / 16.96 | NA / 17.92 | 19.2 / NA | NA / 19.84 |
| Small Craft（全部） | 20 / 16 | NA / 16.96 | NA / 17.92 | 24 / NA | NA / 19.84 |
| Spheroid DS 200–12,499 / Aerodyne DS 200–5,999 | 20 / 16 | NA / 16.96 | NA / 17.92 | 24 / NA | NA / 19.84 |
| Spheroid DS 12,500–19,999 / Aerodyne DS 6,000–9,499 | 17 / 14 | NA / 14.84 | NA / 15.68 | 20.4 / NA | NA / 17.36 |
| Spheroid DS 20,000–34,999 / Aerodyne DS 9,500–12,499 | 14 / 12 | NA / 12.72 | NA / 13.44 | 16.8 / NA | NA / 14.88 |
| Spheroid DS 35,000–49,999 / Aerodyne DS 12,500–17,499 | 12 / 10 | NA / 10.60 | NA / 11.2 | 14.4 / NA | NA / 12.4 |
| Spheroid DS 50,000–64,999 / Aerodyne DS 17,500–24,999 | 10 / 8 | NA / 8.48 | NA / 8.96 | 12 / NA | NA / 9.92 |
| Spheroid DS 65,000–100,000 / Aerodyne DS 25,000–35,000 | 7 / 6 | NA / 6.36 | NA / 6.72 | 8.4 / NA | NA / 7.44 |

Aerospace Armor Weapon Space（仅 Fighter）：Standard 0 格；Light Ferro-Aluminum 1 格（Aft）；IS Ferro-Aluminum 2 格（每翼 1）；Clan Ferro-Aluminum 2 格（每翼 1）；Heavy Ferro-Aluminum 4 格（每弧 1）。

Small Craft 与 DropShip 另获免费装甲点：每个装甲面各得等于 SI 的点数。最大装甲重量：Small Craft = SI × 4.5 吨；Spheroid DropShip = SI × 3.5 吨（示例中如此计算）。

十·六　热沉与燃料

Aerospace Unit Heat Sinks Table（印刷页 193）：

| 单位类型 | 最低热沉要求 | 免重量热沉 |
|---|---|---|
| Conventional Fighter (ICE) | 全部能量武器热量之和 | 0 |
| Conventional Fighter (Fusion) | 全部能量武器热量之和 | 10 |
| Aerospace Fighter | 10 | 10 |
| Aerodyne Small Craft / Civilian DropShip | 无 | 引擎吨数 ÷ 60* |
| Aerodyne Military DropShip | 无 | 引擎吨数 ÷ 20* |
| Spheroid Small Craft / Civilian DropShip | 无 | √(引擎吨数 × 1.6)* |
| Spheroid Military DropShip | 无 | √(引擎吨数 × 6.8)* |

\* 向下取整。Conventional Fighter 只能用 Single 热沉；其余可用 Single 或 Double。DropShip 产热不得超过其散热能力。

Aerospace Fuel Table（印刷页 188）：

| 单位类型（质量） | 每吨燃料点 |
|---|---|
| Conventional Fighter | 160 |
| Aerospace Fighter | 80 |
| Small Craft | 80 |
| DropShip ≤399 吨 | 80 |
| DropShip 400–799 | 70 |
| DropShip 800–1,199 | 60 |
| DropShip 1,200–1,899 | 50 |
| DropShip 1,900–2,999 | 40 |
| DropShip 3,000–19,999 | 30 |
| DropShip 20,000–39,999 | 20 |
| DropShip 40,000–100,000 | 10 |

推荐最低配置：Fighter 至少 2 吨燃料；Small Craft 与 DropShip 至少总质量 5%。所有非 Fighter 航空单位另加燃料重量 2% 作为油箱与泵（向上取 0.5 吨）。

Strategic Fuel Use（吨/日/G）：Small Craft 与全部 Military DropShip 均为 1.84；Civilian DropShip 按吨级递增，从 1.84（100–999 吨）至 8.83（70,000–100,000 吨）。

十·七　武器安装要点

- 仅 DropShip 可装 Capital Missile Launcher；Small Craft 与 Fighter 不可。
- 武器按 class 分 bay：Point Defense、Laser、Pulse Laser、PPC、Plasma、Autocannon、LB-X AC、ATM、LRM、MRM、MML、SRM、Rocket Launcher、Capital Missile。Fighter 只可将同型同尺寸武器编入一个 bay；Small Craft 与 DropShip 可将同 class 不同尺寸的武器混编。
- 每个 bay 单弧伤害上限 700 标准点（70 capital 点），超出须另开 bay 并尽量均分。
- Turbine（ICE）动力的 Conventional Fighter 若要装能量武器，须装 Power Amplifier，重量为能量武器总重的 10%（向上取 0.5 吨），不占格。聚变动力单位不需要。
- Fighter 不可安装 quarters，默认生命维持续航 96 小时；可用 External Consumables Pod 替代炸弹再加 96 小时，每名乘员限 1 个 pod。

---

## 十一、武器与重型装备总表（印刷页 341–348）

十一·一　Inner Sphere Heavy Weapons and Equipment Table（节选主战装备，印刷页 341–342）

格式：Heat（Aero）/ Damage（Aero）/ Min-Sht-Med-Lng（Aero）/ 每吨发数 / 重量（吨）/ 'Mech 占格 / Tech Rating / 条目页。

| 武器 | Heat | Damage | 射程 | 弹/吨 | 吨 | M 格 | Tech | 页 |
|---|---|---|---|---|---|---|---|---|
| Autocannon/2 | 1 | 2 | 4/8/16/24 | 45 | 6 | 1 | C | 208 |
| Autocannon/5 | 1 | 5 | 3/6/12/18 | 20 | 8 | 4 | C | 208 |
| Autocannon/10 | 3 | 10 | 0/5/10/15 | 10 | 12 | 7 | C | 208 |
| Autocannon/20 | 7 | 20 | 0/3/6/9 | 5 | 14 | 10 | C | 208 |
| LB 2-X AC | 1 | 2 | 4/9/18/27 | 45 | 6 | 4 | E | 207 |
| LB 5-X AC | 1 | 5 | 3/7/14/21 | 20 | 8 | 5 | E | 207 |
| LB 10-X AC | 2 | 10 | 0/6/12/18 | 10 | 11 | 6 | E | 207 |
| LB 20-X AC | 6 | 20 | 0/4/8/12 | 5 | 14 | 11 | E | 207 |
| Light AC/2 | 1 | 2 | 0/6/12/18 | 45 | 4 | 1 | D | 207 |
| Light AC/5 | 1 | 5 | 0/5/10/15 | 20 | 5 | 2 | D | 207 |
| Rotary AC/2 | 1/发 | 2/发 | 0/6/12/18 | 45 | 8 | 3 | E | 207 |
| Rotary AC/5 | 1/发 | 5/发 | 0/5/10/15 | 20 | 10 | 6 | E | 207 |
| Ultra AC/2 | 1/发 | 2/发 | 3/8/17/25 | 45 | 7 | 3 | E | 208 |
| Ultra AC/5 | 1/发 | 5/发 | 2/6/13/20 | 20 | 9 | 5 | E | 208 |
| Ultra AC/10 | 4/发 | 10/发 | 0/6/12/18 | 10 | 13 | 7 | E | 208 |
| Ultra AC/20 | 8/发 | 20/发 | 0/3/7/10 | 5 | 15 | 10 | E | 208 |
| Light Gauss Rifle | 1 | 8 | 3/8/17/25 | 16 | 12 | 5 | E | 219 |
| Gauss Rifle | 1 | 15 | 2/7/15/22 | 8 | 15 | 7 | E | 219 |
| Heavy Gauss Rifle | 2 | 25/20/10 | 4/6/13/20 | 4 | 18 | 11 | E | 218 |
| Light Machine Gun | 0 | 1 | 0/2/4/6 | 200 | 0.5 | 1 | B | 228 |
| Machine Gun | 0 | 2 | 0/1/2/3 | 200 | 0.5 | 1 | B | 228 |
| Heavy Machine Gun | 0 | 3 | 0/1/2/— | 100 | 1.0 | 1 | B | 228 |
| Flamer | 3 | 2 | 0/1/2/3 | NA | 1 | 1 | C | 218 |
| Flamer (Vehicle) | 3 | 2 | 0/1/2/3 | 20 | 0.5 | 1 | B | 218 |
| ER Small Laser | 2 | 3 | 0/2/4/5 | NA | 0.5 | 1 | E | 226 |
| ER Medium Laser | 5 | 5 | 0/4/8/12 | NA | 1 | 1 | E | 226 |
| ER Large Laser | 12 | 8 | 0/7/14/19 | NA | 5 | 2 | E | 226 |
| Small Laser | 1 | 3 | 0/1/2/3 | NA | 0.5 | 1 | C | 227 |
| Medium Laser | 3 | 5 | 0/3/6/9 | NA | 1 | 1 | C | 227 |
| Large Laser | 8 | 8 | 0/5/10/15 | NA | 5 | 2 | C | 227 |
| Small Pulse Laser | 2 | 3 | 0/1/2/3 | NA | 1 | 1 | E | 226 |
| Medium Pulse Laser | 4 | 6 | 0/2/4/6 | NA | 2 | 1 | E | 226 |
| Large Pulse Laser | 10 | 9 | 0/3/7/10 | NA | 7 | 2 | E | 226 |
| Plasma Rifle | 10 | 10 | 0/5/10/15 | 10 | 6 | 2 | E | 234 |
| Light PPC | 5 | 5 | 3/6/12/18 | NA | 3 | 2 | E | 234 |
| PPC | 10 | 10 | 3/6/12/18 | NA | 7 | 3 | D | 234 |
| Heavy PPC | 15 | 15 | 3/6/12/18 | NA | 10 | 4 | E | 234 |
| ER PPC | 15 | 10 | 0/7/14/23 | NA | 7 | 3 | E | 233 |
| Snub-Nose PPC | 10 | 10/8/5 | 0/9/13/15 | NA | 6 | 2 | E | 234 |
| LRM 5 / 10 / 15 / 20 | 2/4/5/6 | 1/枚 | 6/7/14/21 | 24/12/8/6 | 2/5/7/10 | 1/2/3/5 | C | 229 |
| SRM 2 / 4 / 6 | 2/3/4 | 2/枚 | 0/3/6/9 | 50/25/15 | 1/2/3 | 1/1/2 | C | 229 |
| Streak SRM 2 / 4 / 6 | 2/3/4 | 2/枚 | 0/3/6/9 | 50/25/15 | 1.5/3/4.5 | 1/1/2 | E | 230 |
| MRM 10 / 20 / 30 / 40 | 4/6/10/12 | 1/枚 | 0/3/8/15 | 24/12/8/6 | 3/7/10/12 | 2/3/5/7 | C | 229 |
| MML 3 / 5 / 7 / 9 | 2/3/4/5 | LRM 1、SRM 2/枚 | 按弹种 | 见原表 | 1.5/3/4.5/6 | 2/3/4/5 | E | 229 |
| Rocket Launcher 10 / 15 / 20 | 3/4/5 | 1/枚 | 见原表 | OS | 0.5/1/1.5 | 1/2/3 | B | 229 |

Artemis IV 版本的 LRM/SRM 在原表中单独列行，重量与占格各 +1 吨/+1 格左右（详见印刷页 341–342）。

关键特种装备（IS）：

| 装备 | Heat | 射程 | 弹/吨 | 吨 | M 格 | Tech | 页 |
|---|---|---|---|---|---|---|---|
| A-Pods | 0 | — | OS | 0.5 | 1 | B | 204 |
| B-Pods | 0 | — | OS | 1 | 1 | E | 204 |
| Anti-Missile System | 1 | — | 12 | 0.5 | 1 | E | 204 |
| Beagle Active Probe | 0 | 0/0/0/4 | NA | 1.5 | 2 | E | 204 |
| CASE | 0 | — | NA | 0.5 | 1 | D | 210 |
| C3 Computer (Master) | 0 | — | NA | 5 | 5 | E | 209 |
| C3 Computer (Slave) | 0 | — | NA | 1 | 1 | E | 209 |
| Improved C3 Computer | 0 | — | NA | 2.5 | 2 | E | 209 |
| Guardian ECM Suite | 0 | 0/0/0/6 | NA | 1.5 | 2 | E | 213 |
| Machine Gun Array | — | — | — | +0.5 | 1 | E | 228 |
| Narc Missile Beacon | 0 | 0/3/6/9 | 6 | 3 | 2 | E | 232 |
| Improved Narc Launcher | 0 | 0/4/9/15 | 4 | 5 | 3 | E | 232 |
| TAG | 0 | 0/5/9/15 | NA | 1 | 1 | E | 238 |
| One-Shot 选项 | — | — | OS | +0.5 | — | — | 229 |

One-Shot 选项适用于 LRM、MRM、SRM、Streak SRM、Narc 与 iNarc，加 0.5 吨并视为武器的一部分。

十一·二　Clan Heavy Weapons and Equipment Table（节选，印刷页 343）

| 武器 | Heat | Damage | 射程 | 弹/吨 | 吨 | M 格 | Tech | 页 |
|---|---|---|---|---|---|---|---|---|
| LB 2-X AC | 1 | 2 | 4/10/20/30 | 45 | 5 | 3 | F | 207 |
| LB 5-X AC | 1 | 5 | 3/8/15/24 | 20 | 7 | 4 | F | 207 |
| LB 10-X AC | 2 | 10 | 0/6/12/18 | 10 | 10 | 5 | F | 207 |
| LB 20-X AC | 6 | 20 | 0/4/8/12 | 5 | 12 | 9 | F | 207 |
| Ultra AC/2 | 1/发 | 2/发 | 2/9/18/27 | 45 | 5 | 2 | F | 208 |
| Ultra AC/5 | 1/发 | 5/发 | 0/7/14/21 | 20 | 7 | 3 | F | 208 |
| Ultra AC/10 | 3/发 | 10/发 | 0/6/12/18 | 10 | 10 | 4 | F | 208 |
| Ultra AC/20 | 7/发 | 20/发 | 0/4/8/12 | 5 | 12 | 8 | F | 208 |
| AP Gauss Rifle | 1 | 3 | 0/3/6/9 | 40 | 0.5 | 1 | F | 218 |
| Gauss Rifle | 1 | 15 | 2/7/15/22 | 8 | 12 | 6 | F | 219 |
| HAG 20 | 4 | 20 | 2/8/16/24 | 6 | 10 | 6 | F | 219 |
| HAG 30 | 6 | 30 | 2/8/16/24 | 4 | 13 | 8 | F | 219 |
| HAG 40 | 8 | 40 | 2/8/16/24 | 3 | 16 | 10 | F | 219 |
| Light Machine Gun | 0 | 1 | 0/2/4/6 | 200 | 0.25 | 1 | F | 228 |
| Machine Gun | 0 | 2 | 0/1/2/3 | 200 | 0.25 | 1 | C | 228 |
| Heavy Machine Gun | 0 | 3 | 0/1/2/— | 100 | 0.5 | 1 | C | 228 |
| ER Micro Laser | 1 | 2 | 0/1/2/4 | NA | 0.25 | 1 | F | 226 |
| ER Small Laser | 2 | 5 | 0/2/4/6 | NA | 0.5 | 1 | F | 226 |
| ER Medium Laser | 5 | 7 | 0/5/10/15 | NA | 1 | 1 | F | 226 |
| ER Large Laser | 12 | 10 | 0/8/15/25 | NA | 4 | 1 | F | 226 |
| Micro Pulse Laser | 1 | 3 | 0/1/2/3 | NA | 0.5 | 1 | F | 226 |
| Small Pulse Laser | 2 | 3 | 0/2/4/6 | NA | 1 | 1 | F | 226 |
| Medium Pulse Laser | 4 | 7 | 0/4/8/12 | NA | 2 | 1 | F | 226 |
| Large Pulse Laser | 10 | 10 | 0/6/14/20 | NA | 6 | 2 | F | 226 |
| Heavy Small Laser | 3 | 6 | 0/1/2/3 | NA | 0.5 | 1 | F | 226 |
| Heavy Medium Laser | 7 | 10 | 0/3/6/9 | NA | 1 | 2 | F | 226 |
| Heavy Large Laser | 18 | 16 | 0/5/10/15 | NA | 4 | 3 | F | 226 |
| Plasma Cannon | 7 | 0（特殊） | 0/6/12/18 | 10 | 3 | 1 | F | 235 |
| ER PPC | 15 | 15 | 0/7/14/23 | NA | 6 | 2 | F | 233 |
| ATM 3 / 6 / 9 / 12 | 2/4/6/8 | 2/枚 | 4/5/10/15 | 20/10/7/5 | 1.5/3.5/5/7 | 2/3/4/5 | F | 229 |
| LRM 5 / 10 / 15 / 20 | 2/4/5/6 | 1/枚 | 0/7/14/21 | 24/12/8/6 | 1/2.5/3.5/5 | 1/1/2/4 | F | 229 |
| SRM 2 / 4 / 6 | 2/3/4 | 2/枚 | 0/3/6/9 | 50/25/15 | 0.5/1/1.5 | 1/1/1 | F | 229 |
| Streak SRM 2 / 4 / 6 | 2/3/4 | 2/枚 | 0/4/8/12 | 50/25/15 | 1/2/3 | 1/1/2 | F | 230 |

Clan 特种装备要点：Active Probe 1 吨/1 格；Light Active Probe 0.5 吨/1 格；ECM Suite 1 吨/1 格；AMS 0.5 吨/1 格（24 发/吨）；Narc 2 吨/1 格；TAG 1 吨/1 格；Light TAG 0.5 吨/1 格；Machine Gun Array +0.25 吨/1 格。

Clan 机甲默认全部爆炸性部件受 CASE 保护，不占重量与格位。

十一·三　跨 tech base 参数差异速记

以下差异在 AU 工程判断中最常被误用，单列备查：

- ER Large Laser：IS 5 吨/2 格/伤 8/射 7-14-19；Clan 4 吨/1 格/伤 10/射 8-15-25。
- ER Medium Laser：IS 1 吨/1 格/伤 5/射 4-8-12；Clan 1 吨/1 格/伤 7/射 5-10-15。
- ER PPC：IS 7 吨/3 格/伤 10；Clan 6 吨/2 格/伤 15。
- Gauss Rifle：IS 15 吨/7 格；Clan 12 吨/6 格。伤害同为 15。
- LRM 20：IS 10 吨/5 格/最小射程 6；Clan 5 吨/4 格/无最小射程。
- Double Heat Sink：IS 3 格；Clan 2 格。散热同为 2 点。
- XL 引擎：IS 12 格（每侧躯干 3）；Clan 10 格（每侧躯干 2）。重量相同。
- Ferro-Fibrous：IS 1.12 倍 /14 格；Clan 1.2 倍 /7 格。
- Endo-Steel：IS 14 格；Clan 7 格。重量相同。
- MASC：IS 5%；Clan 4%。

---

## 十二、造价与可用性（印刷页 274–301）

十二·一　总原则

单位造价 = 结构造价 + 武器装备造价，再乘最终造价乘数。全程不取整，最终向上取到 0.01 C-bill。中间步骤可保留三位小数。

组件公式中的变量必须严格对应：例如引擎造价用的是"引擎评级 × 单位吨位"，不是引擎自身重量——混用会得出完全错误的结果。

十二·二　BattleMech 与 IndustrialMech 结构造价（印刷页 277–278）

| 组件 | 造价（C-bill） | Tech Rating | 可用性 |
|---|---|---|---|
| Cockpit: Standard | 200,000 | D | C-C-C |
| Cockpit: Small | 175,000 | E | X-X-E |
| Cockpit: Industrial（无火控） | 100,000 | C | B-C-C |
| Cockpit: Industrial（Advanced Fire Control） | 200,000 | D | D-E-E |
| Life Support | 50,000 | C | C-C-C |
| Sensors | 2,000 × 吨位 | C | C-C-C |
| Musculature: Standard | 2,000 × 吨位 | D | C-C-C |
| Musculature: TSM | 16,000 × 吨位 | E | X-X-D |
| Musculature: Industrial TSM | 12,000 × 吨位 | E | X-X-E |
| 内构: Standard | 400 × 吨位 | D | C-C-C |
| 内构: Endo-Steel | 1,600 × 吨位 | E | D-F-E |
| 内构: Industrial | 300 × 吨位 | C | C-C-C |
| Enviro. Sealing（仅 IM） | 225 × 吨位 | C | C-C-C |
| Actuator: Upper Arm | 100 × 吨位 | C | C-C-C |
| Actuator: Lower Arm | 50 × 吨位 | C | C-C-C |
| Actuator: Hand | 80 × 吨位 | C | C-C-C |
| Actuator: Upper Leg | 150 × 吨位 | C | C-C-C |
| Actuator: Lower Leg | 80 × 吨位 | C | C-C-C |
| Actuator: Foot | 120 × 吨位 | C | C-C-C |
| Engine: Standard Fusion | (5,000 × 评级 × 吨位) ÷ 75 | D | C-E-D |
| Engine: Light Fusion | (15,000 × 评级 × 吨位) ÷ 75 | E | X-X-E |
| Engine: XL Fusion | (20,000 × 评级 × 吨位) ÷ 75 | E | D-F-E |
| Engine: Compact Fusion | (10,000 × 评级 × 吨位) ÷ 75 | E | X-X-E |
| Engine: Internal Combustion | (1,250 × 评级 × 吨位) ÷ 75 | C | A-A-A |
| Engine: Fuel Cell | (3,500 × 评级 × 吨位) ÷ 75 | D | C-D-D |
| Engine: Fission | (7,500 × 评级 × 吨位) ÷ 75 | D | E-E-D |
| Gyro: Standard | 300,000 × 陀螺吨数 | D | C-C-C |
| Gyro: Compact | 400,000 × 陀螺吨数 | E | X-X-E |
| Gyro: Heavy Duty | 500,000 × 陀螺吨数 | E | X-X-E |
| Gyro: XL | 750,000 × 陀螺吨数 | E | X-X-E |
| Jump Jets: Standard | 200 × (喷口数)² × 吨位 | D | C-C-C |
| Jump Jets: Improved | 500 × (喷口数)² × 吨位 | E | X-X-E |
| MASC | 1,000 × 引擎评级 × MASC 吨数 | E | D-F-E |
| Heat Sink: Single（聚变引擎） | 2,000 × (超出 10 的数量) | C | B-B-B |
| Heat Sink: Single（非聚变） | 2,000 × 总数 | C | B-B-B |
| Heat Sink: Double | 6,000 × 总数 | E | C-E-D |
| Power Amplifiers | 20,000 × 放大器吨数 | D | B-C-B |
| Tracks | (500 × 评级 × 吨位) ÷ 75 | C | D-E-E |
| Armor: Standard/Heavy Industrial | 10,000 × 装甲吨数 | D | C-C-C |
| Armor: Ferro-Fibrous | 20,000 × 装甲吨数 | E | D-F-D |
| Armor: Light Ferro-Fibrous | 15,000 × 装甲吨数 | E | X-X-E |
| Armor: Heavy Ferro-Fibrous | 25,000 × 装甲吨数 | E | X-X-E |
| Armor: Stealth | 50,000 × 装甲吨数 | E | X-X-E |
| Armor: Commercial | 3,000 × 装甲吨数 | B | B-B-A |
| Armor: Industrial | 5,000 × 装甲吨数 | C | B-C-B |

十二·三　其他单位结构造价要点

ProtoMech（印刷页 279）：Cockpit 500,000；Life Support 75,000；Sensors 2,000 × 吨位；Musculature 2,000 × 吨位；内构 400 × 吨位；臂 actuator（每臂全肢）180 × 吨位；腿 actuator（双腿全肢）540 × 吨位；引擎 (5,000 × 评级 × 吨位) ÷ 75；Jump Jets 200 × (喷口数)² × 吨位；Myomer Booster 1,000 × 评级 × booster 吨数；热沉 2,000 × 总数；装甲 625 × 装甲点数。

Combat Vehicle（印刷页 279）：内构 10,000 × 内构吨数；控制组件 10,000 × 控制吨数；Lift/Dive 20,000 × 吨数；Rotor 40,000 × 吨数；引擎公式同机甲；热沉 2,000（聚变超 10 具部分 / 非聚变全数）；装甲 Standard 10,000、FF 20,000、Light FF 15,000、Heavy FF 25,000（均 × 装甲吨数）；Turret 5,000 × 炮塔吨数；Power Amplifier 20,000 × 吨数。

Support Vehicle（印刷页 281）：
- 底盘 = 2,500 × 底盘吨数 × 全部适用 Chassis Modifier（造价乘数与重量乘数不同，须另查：Amphibious 1.25、Armored 2.0、Bicycle 0.75、Convertible 1.1、Dune Buggy 1.25、Enviro Sealing 1.75、Hydrofoil 1.1、Monocycle 1.3、Off-Road 1.2、Omni 1.0、Prop 0.75、Snowmobile 1.3、STOL 1.5、Submersible 3.5、Tractor 1.1、Trailer 0.75、Ultra-Light 1.5、VSTOL 2.0）
- 引擎 = 5,000 × 引擎吨数 × 类型修正（Steam 0.8、ICE 1.0、Battery 1.2、Fuel Cell 1.4、Solar 1.6、Fission 3.0、Fusion 2.0）
- 装甲 = 总装甲点 × 每点造价（BAR 2 起：50 / 100 / 150 / 200 / 250 / 300 / 400 / 500 / 625，对应 BAR 2–10）
- 最终结构造价 = (底盘 + 引擎 + 装甲) × Tech Rating 造价乘数（A 0.50、B 0.75、C 1.00、D 1.25、E 1.50、F 2.00）
- 热沉、炮塔、Pintle、Power Amplifier 另计，不参与 Tech Rating 乘数

Battle Armor（印刷页 281）：
- 底盘：Exoskeleton 50,000、PA(L) 50,000、Light 50,000、Medium 100,000、Heavy 200,000、Assault 400,000
- Ground 运动：25,000 / MP（不计底盘免费 MP）
- Jump：PA(L) 与 Light 50,000、Medium 75,000、Heavy 150,000、Assault 300,000（每 MP）
- VTOL：PA(L) 与 Light 50,000、Medium 100,000（每 MP）
- UMU：PA(L) 与 Light 50,000、Medium 75,000、Heavy 100,000、Assault 150,000（每 MP）
- 机械手（每臂）：Armored Glove 2,500、Basic 5,000、Basic (Mine-Clearance) 7,500、Battle Claw 10,000、Battle Claw (Magnets) 12,500、Battle Claw (Vibro) 15,000、Heavy Battle Claw 25,000、Heavy BC (Magnets) 31,250、Heavy BC (Vibro) 30,000、Salvage Arm 50,000、Cargo Lifter 500/每 0.5 吨容量、Industrial Drill 2,500、Modular Equipment Adaptor 10,000
- 装甲（每点）：Standard 10,000、Standard Advanced 12,500、Standard Prototype 10,000、Stealth Basic 12,000、Stealth Standard 15,000、Stealth Improved 20,000、Stealth Prototype 50,000、Fire Resistant 10,000、Mimetic 15,000
- Clan Technology Multiplier：1.1 × (底盘 + 运动系统 + 机械手 + 装甲)

Aerospace Unit（印刷页 283）：Aerospace Fighter 座舱 200,000、Life Support 50,000、Sensors 2,000 × 吨位；Conventional Fighter 用 Avionics 4,000 × 控制吨数、VSTOL 5,000 × VSTOL 吨数；DropShip/Small Craft 用 Bridge 200,000 + (10 × 吨位)、Computer 200,000、Life Support 5,000 × (乘员 + 乘客)、Sensors 80,000、Fire Control Computer 100,000、Gunnery Control 10,000 × 有武器的射弧数。SI 造价：Aerospace Fighter 50,000 × SI、Conventional Fighter 4,000 × SI、DropShip/Small Craft 100,000 × SI。飞行系统：Attitude Thruster 25,000、Landing Gear 10 × 吨位、Docking Collar 10,000。DropShip 引擎分两部分：Drive Unit 500 × Safe Thrust × (吨位 ÷ 100)，Engine 1,000 × 引擎吨数。燃料箱 200 × 燃料吨数。

十二·四　最终造价公式（Final Unit Cost Formulas Table，印刷页 285）

| 单位类型 | 公式 |
|---|---|
| BattleMechs | (结构 + 武器装备) × Omni 转换成本 × (1 + [总吨 ÷ 100]) |
| IndustrialMechs | (结构 + 武器装备) × (1 + [总吨 ÷ 400]) |
| ProtoMechs | (结构 + 武器装备) × (1 + [总吨 ÷ 100]) |
| Combat Vehicle: Tracked | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 100]) |
| Combat Vehicle: Wheeled | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 200]) |
| Combat Vehicle: Hover | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 50]) |
| Combat Vehicle: VTOL | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 30]) |
| Combat Vehicle: Surface Naval | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 200]) |
| Combat Vehicle: Hydrofoil | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 75]) |
| Combat Vehicle: Submarine | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 50]) |
| Combat Vehicle: WiGE | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 25]) |
| Support Vehicle: Airship | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 10,000]) |
| Support Vehicle: Fixed-Wing | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 50]) |
| Support Vehicle: Naval（全部） | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 100,000]) |
| Support Vehicle: 其余 | 同 Combat Vehicle 对应运动类型 |
| Battle Armor | (结构 + 武器装备 + 训练成本) × 每班人数 |
| Conventional Fighters | (结构 + 武器装备) × (1 + [总吨 ÷ 200]) |
| Aerospace Fighters | (结构 + 武器装备) × Omni × (1 + [总吨 ÷ 200]) |
| Small Craft | (结构 + 武器装备) × (1 + [总吨 ÷ 50]) |
| Spheroid DropShips | (结构 + 武器装备) × 28 |
| Aerodyne DropShips | (结构 + 武器装备) × 36 |

Omni Conversion Cost = 1.25（仅 BattleMech、Combat Vehicle、Support Vehicle、Aerospace Fighter）；非 Omni 取 1。
Battle Armor Training Cost：IS 150,000 / 名；Clan 200,000 / 名。

十二·五　可用性体系（印刷页 286–288）

Availability Codes：A 极常见、B 常见、C 不常见、D 稀有、E 极稀有、F 唯一、X 该时代不存在。

三码格式对应三大时代：Age of War / Star League — Succession Wars — Clan Invasion / Jihad（3050+）。

判定单位最终可用性的核心规则：
- 单位引入年之前的一切时代自动记 X。
- 其余时代取该单位全部部件在该时代中最高（最难获得）的 Availability Code。
- 若某物件的 Clan 灭绝年落在所查时代内，其 Availability Code 提高两级（上限 F），且该时代之后的一切时代自动记 F。
- 在 IS 本不存在的时代被引入的物件（如 Ultra AC/2、AC/10、AC/20），该时代记 D，下一时代降为 C。
- 未在 Age of War / Star League 引入且无 Clan 引入年的物件，不得有 Clan 可用性评级，两个时代均记 X。
- Late-Era 修正：单位若在某时代最后 50–20 年内首发，可用性字母提高 1 级；若在最后 20 年内首发，提高 2 级。任何未灭绝时代的可用性上限为 F。可用性只能提高，不能低于其最不常见部件。
- 引入/灭绝年是绝对约束，优先于 Availability Code。例：Star League 成立（2571）之前建造的单位不可装 ER Large Laser，因该武器 2620 才问世，尽管其 Age of War / Star League 时代可用性为 E。

Unit Type Introduction Dates（印刷页 287，节选）：BattleMech 2443（Age of War）；IndustrialMech 2300（Pre-Age of War）；ProtoMech 3060；Aerodyne DropShip 2480；Spheroid DropShip 2470；Power Armor (Light) 2710（Star League）；Light Battle Armor 2870；Medium BA 2868；Heavy BA 2875；Assault BA 2877（后四者均为 Succession Wars 时代的早期 Clan）；Aerospace Fighter、WiGE、Jump Infantry、Exoskeleton、Small Craft 均为 Early Spaceflight；轮式/履带/气垫/水面/VTOL/Airship/Fixed-Wing 载具与 Foot/Motorized/Mechanized 步兵均为 Pre-Spaceflight。

代码说明：PS = Pre-Spaceflight（1950 或更早）；ES = Early Spaceflight（1951–2200）；"—" 表示无需引入或未灭绝；"NA" 表示不适用。

---

## 十三、Battle Value（印刷页 302–322）

十三·一　'Mech BV 三步法

Step 1：Defensive Battle Rating（DBR）

先相加：
- 总装甲因子 × 2.5 × 装甲类型修正
- 总内构点 × 1.5 × 内构类型修正 × 引擎类型修正
- 陀螺：机甲吨位 × 陀螺类型修正
- 全部 Defensive Equipment 的 BV 之和（在装备 BV 表中以 † 标记：active probe、AMS 含其弹药（弹药 BV 上限为系统本身 BV）、A-Pod、B-Pod、bridgelayer、ECM Suite）

再扣减（结果不得低于 1）：
- 每格爆炸性弹药 −15 点：Clan 机的 CT/腿/头；装 IS XL 引擎机甲的任意部位；装 Standard 或 Light 引擎的 IS 机的 CT/腿/头或所在部位无 CASE 保护者
- 每格爆炸性弹药 −15 点：装 Standard 或 Light 引擎的 IS 机，臂部无 CASE 保护、或 Damage Transfer Diagram 上向内的下一部位无 CASE 保护
- 每格 Gauss 类武器 −1 点：适用范围同上（Gauss 类含 Gauss Rifle、HAG、AP Gauss）

最后：当前总值 × Defensive Factor。

Defensive Factors Table（印刷页 316）：

| 目标修正 | Defensive Factor |
|---|---|
| +0 | 1.0 |
| +1 | 1.1 |
| +2 | 1.2 |
| +3 | 1.3 |
| +4 | 1.4 |
| +5 | 1.5 |
| +6 | 1.6 |
| +7 | 1.7 |
| +8 | 1.8 |
| +9 及以上 | 1 + (修正 ÷ 10) |

目标修正取该单位可达的最高值，含跳跃、MASC/TSM 增速、Stealth 装甲的最大效果（如长距修正）。不含攻击战甲时的 +1 惩罚。

修正表（印刷页 315）：

| 装甲类型 | 修正 |  | 内构类型 | 修正 |  | 引擎类型 | 修正 |  | 陀螺类型 | 修正 |
|---|---|---|---|---|---|---|---|---|---|---|
| Standard | 1.0 |  | Standard | 1.0 |  | Standard* | 1.0 |  | Standard | 0.5 |
| Ferro-Fibrous（全部） | 1.0 |  | Endo-Steel | 1.0 |  | Light | 0.75 |  | Compact | 0.5 |
| Industrial | 1.0 |  | Industrial | 0.5 |  | Compact | 1.0 |  | Extralight (XL) | 0.5 |
| Heavy Industrial | 1.0 |  | | |  | Inner Sphere XL | 0.5 |  | Heavy Duty | 1.0 |
| Commercial | 0.5 |  | | |  | Clan XL | 0.75 |  | | |
| Stealth | 1.0 |  | | |  | | | | | |

\* Standard 引擎修正含 ICE、Fuel Cell、Fission。

Step 2：Offensive Battle Rating（OBR）

先算每件武器的 Modified BV：
- Excessive Ammunition：某型武器的弹药 BV 总和不得超过该型武器（未修正）BV 总和，超出部分削减到相等。
- Rear-Firing Weapons：后向的躯干/腿/头部武器（不含其弹药）取半 BV。若前向武器未修正 BV 之和小于后向的，则改为前向取半。热量调整时同样对调前后弧。
- Artemis IV FCS：配装的导弹发射器 BV +20%，不适用于其弹药。
- Targeting Computer：链接的每件武器 BV × 1.25，不含弹药。

再算热效率与总武器热量：
- 'Mech Heat Efficiency = 6 + 散热容量 − 移动热量
- 移动热量取该机甲最耗热的移动方式（全速跑或最大跳跃）产生的热量。装 Stealth 装甲的另加 10。ICE 动力的 IndustrialMech 移动热量恒为 0。
- 总武器热量：全部进攻武器（含后向）同回合齐射的热量。Ultra 自动炮 ×2；Rotary 自动炮 ×6；Streak SRM 减半；One-Shot 武器取四分之一。Defensive Equipment 不计入。

计算 Weapon Battle Rating（从 0 起累加）：
1. 加入所有开火不产热武器的 Modified BV
2. 加入全部弹药与非 Defensive Equipment 的 BV
3. 若总武器热量 ≤ 热效率，加入其余全部武器的 Modified BV，跳到第 8 步；否则起一个热量累计值并进入第 4 步
4. 忽略不产热武器，选取 Modified BV 最高的武器（同值取产热最低者；同型多件随机取一）
5. 将该武器的 Modified BV 加入总额，其热值加入热量累计
6. 若热量累计仍小于热效率，重复 4–5；若等于或超过，进入第 7 步
7. 触发热效率上限的那件武器仍按全额 Modified BV 计；其余全部武器按半额 Modified BV 加入
8. 加入机甲总吨位（TSM 机甲吨位 ×1.5；Industrial TSM 机甲 ×1.15）

最后：OBR = Weapon Battle Rating × Speed Factor。未装 Advanced Fire Control 的 IndustrialMech，OBR 再 ×0.9。

Speed Factor Table（印刷页 316）。计算值 = Running MP + (Jump MP ÷ 2)，向上取整；有 MASC 或 TSM（非 Industrial TSM）者取其可合法产生的最大 MP。

| 计算值 | Speed Factor |  | 计算值 | Speed Factor |  | 计算值 | Speed Factor |
|---|---|---|---|---|---|---|---|
| 0 | 0.44 |  | 9 | 1.50 |  | 18 | 2.72 |
| 1 | 0.54 |  | 10 | 1.63 |  | 19 | 2.86 |
| 2 | 0.65 |  | 11 | 1.76 |  | 20 | 3.00 |
| 3 | 0.77 |  | 12 | 1.89 |  | 21 | 3.15 |
| 4 | 0.88 |  | 13 | 2.02 |  | 22 | 3.29 |
| 5 | 1.00 |  | 14 | 2.16 |  | 23 | 3.44 |
| 6 | 1.12 |  | 15 | 2.30 |  | 24 | 3.59 |
| 7 | 1.24 |  | 16 | 2.44 |  | 25 | 3.74 |
| 8 | 1.37 |  | 17 | 2.58 |  | | |

表外数值公式：Speed Factor = (1 + ((Running MP + (Jump MP ÷ 2) − 5) ÷ 10))^1.2，结果保留两位小数。

Step 3：最终 BV

最终 BV = DBR + OBR。装 Small 座舱者再 ×0.95。四舍五入到整数（.5 向上）。此值对应 Gunnery 4 / Piloting 5 的标准驾驶员。

十三·二　BV Skill Multiplier Table（印刷页 315）

行为 Gunnery，列为 Piloting / Driving / Anti-'Mech：

| G\P | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 2.42 | 2.31 | 2.21 | 2.10 | 1.93 | 1.75 | 1.68 | 1.59 | 1.50 |
| 1 | 2.21 | 2.11 | 2.02 | 1.92 | 1.76 | 1.60 | 1.54 | 1.46 | 1.38 |
| 2 | 1.93 | 1.85 | 1.76 | 1.68 | 1.54 | 1.40 | 1.35 | 1.28 | 1.21 |
| 3 | 1.66 | 1.58 | 1.51 | 1.44 | 1.32 | 1.20 | 1.16 | 1.10 | 1.04 |
| 4 | 1.38 | 1.32 | 1.26 | 1.20 | 1.10 | 1.00 | 0.95 | 0.90 | 0.85 |
| 5 | 1.31 | 1.19 | 1.13 | 1.08 | 0.99 | 0.90 | 0.86 | 0.81 | 0.77 |
| 6 | 1.24 | 1.12 | 1.07 | 1.02 | 0.94 | 0.85 | 0.81 | 0.77 | 0.72 |
| 7 | 1.17 | 1.06 | 1.01 | 0.96 | 0.88 | 0.80 | 0.76 | 0.72 | 0.68 |
| 8 | 1.10 | 0.99 | 0.95 | 0.90 | 0.83 | 0.75 | 0.71 | 0.68 | 0.64 |

ProtoMech 无 Piloting Skill，一律取第 5 列。Mechanized 步兵不能执行反机甲攻击，同样取第 5 列。非 Mechanized 常规步兵若无 Anti-'Mech Infantry Kit（印刷页 155），Anti-'Mech Skill 默认为 8 且不可提升。

十三·三　其他 BV 修正表

Unit Type Modifiers（印刷页 316）：Tracked 0.9、Wheeled 0.8、Hover 0.7、Naval 0.6、VTOL 0.7、Airship 0.7、Fixed-Wing 1.0、WiGE 0.7、Aerospace Fighter 1.2、Conventional Fighter 1.1、Small Craft 1.0、DropShip 1.0。

Offensive BV Adjustment（火控）：None 0.8、Basic 0.9、Advanced 1.0。

Defensive Factor Modifier：ProtoMech +0.1；Battle Armor +0.1；战甲装甲与装备另加 Camo +0.2、Basic Stealth +0.2、Prototype Stealth +0.2、Standard Stealth +0.2、Improved Stealth +0.3、Mimetic +0.3。

Battle Armor Unit Size Modifier（人数 → BV 倍率）：1 → 1.0；2 → 2.2；3 → 3.6；4 → 5.2；5 → 7.0；6 → 9.0。

十三·四　Battle Force 层级修正（印刷页 315）

按以下顺序应用：
1. TAG：部队中装 TAG、Light TAG 或 C3 Master Computer 的单位，按部队携带的每吨半制导 LRM 弹药的 BV 加算（取对应尺寸 LRM 发射器的弹药 BV）。仅后向安装该装备者取半。
2. C3：两个及以上装 C3 系统的单位组成网络时，网络内所有单位的总 BV 的 5% 加到每个链接单位上。
3. External Stores：航空与部分 Support Vehicle 的外挂 BV 在技能修正之前加入基础 BV。Aerospace Fighter 每 5 吨可挂 1 枚炸弹；Support Vehicle 按设计时的硬点数。
4. Skill Ratings：最后应用 BV Skill Multiplier。

十三·五　常用武器 BV 速查（印刷页 317–318）

Inner Sphere（格式：武器 BV / 弹药 BV 每吨）：

| 武器 | BV | 弹药 BV |
|---|---|---|
| ER Large Laser | 163 | — |
| ER Medium Laser | 62 | — |
| ER Small Laser | 17 | — |
| Large Laser | 123 | — |
| Medium Laser | 46 | — |
| Small Laser | 9 | — |
| Large Pulse Laser | 119 | — |
| Medium Pulse Laser | 48 | — |
| Small Pulse Laser | 12 | — |
| ER PPC | 229 | — |
| PPC | 176 | — |
| Heavy PPC | 317 | — |
| Light PPC | 88 | — |
| Snub-Nose PPC | 165 | — |
| Plasma Rifle | 210 | 26 |
| AC/2 | 37 | 5 |
| AC/5 | 70 | 9 |
| AC/10 | 123 | 15 |
| AC/20 | 178 | 22 |
| LB 2-X / 5-X / 10-X / 20-X AC | 42 / 83 / 148 / 237 | 5 / 10 / 19 / 30 |
| Light AC/2 / AC/5 | 30 / 62 | 4 / 8 |
| Rotary AC/2 / AC/5 | 118 / 247 | 15 / 31 |
| Ultra AC/2 / 5 / 10 / 20 | 56 / 112 / 210 / 281 | 7 / 14 / 26 / 35 |
| Gauss Rifle | 320 | 40 |
| Light Gauss Rifle | 159 | 20 |
| Heavy Gauss Rifle | 346 | 43 |
| Machine Gun（轻/标/重） | 5 / 5 / 6 | 1 |
| LRM-5 / 10 / 15 / 20 | 45 / 90 / 136 / 181（斜杠后为 OS 版） | 6 / 11 / 17 / 23 |
| SRM-2 / 4 / 6 | 21 / 39 / 59 | 3 / 5 / 7 |
| Streak SRM-2 / 4 / 6 | 30 / 59 / 89 | 4 / 7 / 11 |
| MRM-10 / 20 / 30 / 40 | 56 / 112 / 168 / 224 | 7 / 14 / 21 / 28 |
| Anti-Missile System | 32† | 11† |
| Beagle Active Probe | 10† | — |
| Guardian ECM Suite | 61† | — |

Clan：

| 武器 | BV | 弹药 BV |
|---|---|---|
| ER Large Laser | 248 | — |
| ER Medium Laser | 108 | — |
| ER Small Laser | 31 | — |
| ER Micro Laser | 7 | — |
| Heavy Large / Medium / Small Laser | 244 / 76 / 15 | — |
| Large / Medium / Small / Micro Pulse Laser | 265 / 111 / 24 / 12 | — |
| ER PPC | 412 | — |
| Plasma Cannon | 170 | 21 |
| Gauss Rifle | 320 | 40 |
| AP Gauss | 21 | 3 |
| HAG 20 / 30 / 40 | 267 / 401 / 535 | 33 / 50 / 67 |
| LB 2-X / 5-X / 10-X / 20-X AC | 47 / 93 / 148 / 237 | 6 / 12 / 19 / 30 |
| Ultra AC/2 / 5 / 10 / 20 | 62 / 122 / 210 / 335 | 8 / 15 / 26 / 42 |
| ATM-3 / 6 / 9 / 12 | 53 / 105 / 147 / 212 | 14 / 26 / 36 / 52 |
| LRM-5 / 10 / 15 / 20 | 55 / 109 / 164 / 220 | 7 / 14 / 21 / 27 |
| SRM-2 / 4 / 6 | 21 / 39 / 59 | 3 / 5 / 7 |
| Streak SRM-2 / 4 / 6 | 40 / 79 / 118 | 5 / 10 / 15 |
| Active Probe / Light Active Probe | 12† / 7† | — |
| ECM Suite | 61† | — |
| Anti-Missile System | 32† | 22† |

† 计入 Defensive Battle Rating。Gauss 类与 Plasma 类弹药不计为爆炸性弹药（表中标 §）。

无独立 BV 但参与计算的项：CASE、MASC、TSM、Industrial TSM（标 C）；Artemis IV 为 +20% 修正（标 B）；C3 类只在完整网络中生效（标 D）；Targeting Computer 的 BV = 其链接武器总 BV 的 25%，不含弹药，后向武器取半（IS 标 E、Clan 标 D）；Machine Gun Array 的 BV = 阵列内全部武器 BV × 0.67（标 F）；Hatchet 按伤害 ×1.5 计、Sword 与 Retractable Blade 按伤害 ×1.725 计。

---

## 十四、关键技术年代表（引入 / 灭绝 / 重获）

本节汇总印刷页 200–273 各条目开头的年代信息，以及印刷页 290–301 的总表数据。这是判断某一时代能否建造某设计的绝对约束，优先于 Availability Code。

十四·一　结构、引擎、装甲、控制

| 技术 | 引入 | IS 灭绝 | IS 重获 |
|---|---|---|---|
| BattleMech Structure | 2439（Terran Hegemony） | — | — |
| IndustrialMech Structure | 2350（Terran Hegemony） | — | — |
| Endo-Steel Internal Structure | 2487（Terran Hegemony） | 2850 | 3035（Draconis Combine） |
| Combat Vehicle Structure | 约 2470 | — | — |
| ProtoMech Structure | 3060（Clan Smoke Jaguar） | — | — |
| Military-Standard Fusion Engine | 约 2021（Western Alliance, Terra） | — | — |
| Extralight (XL) Engine | 2579（Terran Hegemony 首次列装） | 2865（最后产线毁于继承战争） | 3035（Lyran Commonwealth） |
| Light Fusion Engine | 源自 Wolf's Dragoons；Lyran 于 3050 年代末窃取，3062 列装 | — | — |
| Compact Fusion Engine | 3068（Lyran） | — | — |
| ProtoMech Engine | 3060 | — | — |
| Industrial Fission | Early Spaceflight（约 1960–2000） | — | — |
| Commercial Armor | 约 2300（Terran Alliance） | — | — |
| Industrial Armor | 2439（Terran Hegemony） | — | — |
| Standard / Heavy Industrial Armor | 2470（Terran Hegemony） | — | — |
| Ferro-Fibrous / Ferro-Aluminum | 2571（Terran Hegemony） | 2810 | 3040（Draconis Combine） |
| Light Ferro-Fibrous | 3067（Free Worlds League） | — | — |
| Heavy Ferro-Fibrous | 3069（Lyran Alliance） | — | — |
| Stealth Armor | 3063（Capellan Confederation） | — | — |
| ProtoMech Armor | 3060（Clan Smoke Jaguar） | — | — |
| Heat Sinks（基础） | 约 2022（Western Alliance, Terra） | — | — |
| Double Heat Sinks | 2567（Terran Hegemony） | 2865 | 3040（Federated Suns） |
| ProtoMech Heat Sinks | 3060（Clan Smoke Jaguar） | — | — |
| Compact Gyro | 3068（Federated Suns 与 Lyran Alliance） | — | — |
| Heavy-Duty Gyro | 3067（Draconis Combine） | — | — |
| Extralight (XL) Gyro | 3067（ComStar） | — | — |
| MASC | 2740（Terran Hegemony） | 2795 | 3035（Capellan Confederation） |
| ProtoMech Myomer Booster | 3068（Clan Blood Spirit 与 Ice Hellion） | — | — |
| Triple-Strength Myomer | 3050（Capellan Confederation） | — | — |
| Industrial TSM | 3045（Federated Suns） | — | — |
| Targeting Computer | 2860（Clan Mongoose）/ 3062（Federated Suns） | — | — |
| Omni Technology | 2854（Clan）/ 3052（IS） | — | — |

三型新陀螺（Compact、Heavy-Duty、XL）截至本书成书时 Clan 尚未复制。

十四·二　主要武器与电子装备（IS 引入 / Clan 引入 → IS 灭绝 → IS 重获）

| 装备 | IS 引入 | Clan 引入 | IS 灭绝 | IS 重获 |
|---|---|---|---|---|
| Autocannon/2 | 2300 (TH) | — | — | — |
| Autocannon/5 | 2250 (TH) | — | — | — |
| Autocannon/10 | 2460 (TH) | — | — | — |
| Autocannon/20 | 2500 (LC) | — | — | — |
| LB 10-X AC | 2595 (TH) | 2824 (CWF) | 2840 | 3035 (FC) |
| LB 2-X / 5-X / 20-X AC | 3058 (FS) | 2826/2825/2826 | — | — |
| Light AC/2 与 AC/5 | 3068 (FS) | 不适用 | — | — |
| Rotary AC/2 与 AC/5 | 3062 (FS) | 不适用 | — | — |
| Ultra AC/5 | 2640 (TH) | 2825 (CMN) | 2915 | 3035 (FC) |
| Ultra AC/2 与 AC/10 | 3057 (FW) | 2827/2825 | — | — |
| Ultra AC/20 | 3060 (LA) | 2825 (CSV) | — | — |
| Gauss Rifle | 2590 (TH) | 2828 (CBR) | 2865 | 3040 (FW) |
| Light Gauss Rifle | 3056 (FW) | 不适用 | — | — |
| Heavy Gauss Rifle | 3061 (LA) | 不适用 | — | — |
| AP Gauss Rifle | 不适用 | 3069 (CJF) | — | — |
| HAG 20 / 30 / 40 | 不适用 | 3068 / 3068 / 3069 (CHH) | — | — |
| ER Large Laser | 2620 (TH) | 2823 (CNC) | 2950 | 3037 (DC) |
| ER Medium Laser | 3058 (FW) | 2824 (CJF) | — | — |
| ER Small Laser | 3058 (FW) | 2825 (CJF) | — | — |
| ER Micro Laser | 不适用 | 3060 (CSJ) | — | — |
| Small / Medium Laser | 2300 (TA) | — | — | — |
| Large Laser | 2316 (TH) | — | — | — |
| Pulse Laser（大/中/小） | 2609 (TH) | 2824/2827/2829 | 2950 | 3037 (DC) |
| Micro Pulse Laser | 不适用 | 3060 (CSJ) | — | — |
| Heavy Laser（大/中/小） | 不适用 | 3059 (CSA) | — | — |
| CASE | 2476 (TH) | 2825 (CCY) | 2840 | 3036 (DC) |
| Guardian ECM Suite | 2597 (TH) | 2832 | 2845 | 3045 (CC) |
| Beagle Active Probe | 2576 (TH) | — | — | — |
| Narc Missile Beacon | 2587 (TH) | 2828 (CHH) | 2795 | 3035 (FW) |
| Improved Narc Launcher | 3062 (CS) | 不适用 | — | — |
| TAG | 2600 (TH) | — | 2835 | 3044 (FC) |
| Light TAG | 不适用 | 3054 (CWF) | — | — |
| C3 Computer（Master 与 Slave） | 3050 (DC) | 不适用 | — | — |
| Improved C3 Computer | 3062 (CS) | 不适用 | — | — |
| Machine Gun Array | 3068 (FS) | 3069 (CDS) | — | — |
| Anti-Missile System | 2617 (TH) | — | — | — |
| Artemis IV FCS | 2598 (TH) | — | — | — |
| Streak SRM-2 | 2647 (TH) | 约 2820 | — | — |
| MRM 系列 | 3058 (DC) | 不适用 | — | — |
| MML 系列 | 3068 (FW 系) | 不适用 | — | — |
| ATM 系列 | 不适用 | 3054 (CWF) | — | — |
| Plasma Rifle | 3068 (CC) | — | — | — |
| Plasma Cannon | 不适用 | 3069 (CDS) | — | — |
| Heavy PPC / Light PPC / Snub-Nose PPC | 3067 (DC) 一线 | 不适用 | — | — |
| ER PPC | 2751 (TH) | 2460 系谱见条目 | — | — |
| Hatchet | 3022 (LC) | 不适用 | — | — |
| Sword | 3058 (DC) | 不适用 | — | — |
| Capital Missiles（KW/WS/Barracuda） | 2305 (TA) | — | 2854–2855 | 3051 (FC) |
| AR-10 Launcher | 2550 (TH) | — | 2850 | 3051 (FC) |
| Kraken-T / KW-T / WS-T / Barracuda-T | 3057 / 3056 / 3056 / 3056 (DC) | 不适用 | — | — |
| Screen Launcher | 3055 (DC) | 不适用 | — | — |

势力代码见印刷页 292 的 Introduced (Affiliation) Key：TH = Terran Hegemony、TA = Terran Alliance、LC = Lyran Commonwealth、LA = Lyran Alliance、FS = Federated Suns、FC = Federated Commonwealth (3030–3057)、FW = Free Worlds League、DC = Draconis Combine、CC = Capellan Confederation、CS = ComStar、WB = Word of Blake、RW = Rim Worlds Republic、TC = Taurian Concordat、MC = Magistracy of Canopus、MH = Marian Hegemony、FR = Free Rasalhague Republic、OA = Outworlds Alliance、WA = Western Alliance (Terra)。Clan 代码另列（CWF = Wolf、CJF = Jade Falcon、CSJ = Smoke Jaguar、CSA = Star Adder、CHH = Hell's Horses、CDS = Diamond Shark/Sea Fox、CNC = Nova Cat、CGB = Ghost Bear、CCY = Coyote、CMN = Mongoose、CSV = Steel Viper、CBR = Burrock、CGS = Goliath Scorpion、CSR = Snow Raven、CBS = Blood Spirit、CIH = Ice Hellion、CCC = Cloud Cobra、CFM = Fire Mandrill、CWM = Widowmaker、CWV = Wolverine、CWX = Wolf-in-Exile）。

十四·三　主要装备造价速查（印刷页 292–294）

| 装备 | 造价（C-bill） | 可用性（AoW-SW-3050+） |
|---|---|---|
| Autocannon/2 / 5 / 10 / 20 | 75,000 / 125,000 / 200,000 / 300,000 | C-D-D / C-C-D / C-D-D / D-E-D |
| LB 2-X / 5-X / 10-X / 20-X AC | 150,000 / 250,000 / 400,000 / 600,000 | X-X-E / X-X-E / E-F-D / X-X-E |
| Light AC/2 / AC/5 | 100,000 / 150,000 | X-X-F |
| Rotary AC/2 / AC/5 | 175,000 / 275,000 | X-X-E |
| Ultra AC/2 / 5 / 10 / 20 | 120,000 / 200,000 / 320,000 / 480,000 | X-X-E / D-F-D / X-X-E / X-X-E |
| Gauss Rifle | 300,000 | D-F-D |
| Light Gauss Rifle | 275,000 | X-X-E |
| Heavy Gauss Rifle | 500,000 | X-X-E |
| AP Gauss Rifle | 10,000 | X-X-E |
| HAG 20 / 30 / 40 | 400,000 / 500,000 / 600,000 | X-X-E |
| Machine Gun（轻/标/重） | 5,000 / 5,000 / 7,500 | X-X-C / A-A-B / X-X-C |
| Flamer | 7,500 | B-B-B |
| ER Micro / Small / Medium / Large Laser | 10,000 / 11,250 / 80,000 / 200,000 | X-X-D / X-X-D / X-X-D / E-F-D |
| Small / Medium / Large Laser | 11,250 / 40,000 / 100,000 | B-B-B / B-B-B / C-D-C |
| Micro / Small / Medium / Large Pulse Laser | 12,500 / 16,000 / 60,000 / 175,000 | X-X-D / E-F-D / E-F-D / E-F-D |
| Heavy Small / Medium / Large Laser | 20,000 / 100,000 / 250,000 | X-X-D |
| CASE | 50,000 | C-F-D |
| C3 Master / Slave / Improved C3 | 1,500,000 / 250,000 / 750,000 | X-X-E |
| Guardian ECM Suite | 200,000 | E-F-D |
| Narc Missile Beacon / iNarc | 100,000 / 250,000 | E-F-D / X-X-E |
| TAG / Light TAG | 50,000 / 40,000 | E-F-D / X-X-F |
| Targeting Computer（每吨） | 10,000 | X-X-E |
| Machine Gun Array | 1,250 | X-X-F |
| Hatchet（每吨） | 5,000 | X-F-D |
| Sword（每吨） | 10,000 | X-X-D |

工业装备与运输舱造价见印刷页 294–296，重型武器弹药造价（格式为 每吨 / 每发）见印刷页 296 起。

---

## 十五、检索速查索引

按需求反查页码：

| 我要查 | 去哪 |
|---|---|
| 某吨位机甲的内构与最大装甲 | 印刷页 47（本报告三·一） |
| 任意引擎评级的各型重量 | 印刷页 49（本报告三·二） |
| 引擎/陀螺/装甲/热沉的占格数 | 印刷页 50、50、56、54（本报告三·二至三·三） |
| 载具的 Suspension Factor | 印刷页 100（本报告六·三） |
| 载具最大装甲 | 印刷页 105（本报告六·五） |
| 支援载具 Tech Rating 与底盘修改 | 印刷页 122–123（本报告七·二至七·三） |
| 战甲重量类与装甲类型 | 印刷页 163、169（本报告九·一、九·三） |
| 航空单位引擎与 SI | 印刷页 185、187（本报告十·二至十·三） |
| 某武器的重量、占格、射程、热量 | 印刷页 341–348（本报告十一） |
| 某武器的 in-universe 描述与特殊建造规则 | 印刷页 200–273（各条目 Ref 栏指向） |
| 某装备的引入/灭绝/重获年代 | 印刷页 292–301（本报告十四） |
| 某部件的 C-bill 造价 | 印刷页 277–285（本报告十二·二至十二·三） |
| 最终造价乘数 | 印刷页 285（本报告十二·四） |
| 可用性判定规则 | 印刷页 286–288（本报告十二·五） |
| BV 三步法与全部修正表 | 印刷页 302–316（本报告十三） |
| 武器 BV 数值 | 印刷页 317–318（本报告十三·五） |

跨书衔接提示（仅作检索定位，不含任何 AU 判断）：
- Advanced 与 Experimental 级技术（Improved 类内构、非标准装甲、大型/超重单位等）不在 TechManual 内，应查 Tactical Operations 与 Interstellar Operations。
- WarShip、JumpShip、Mobile Structure、Drone Control System、燃料与后勤的战役级规则应查 Strategic Operations。
- Dark Age 时代新装备与四码可用性体系应查 Field Manual: 3145 与 Era Report 3145（本项目已有对应报告）。
- 弹射、Through Armor Critical、特殊弹药等战斗侧规则应查 Total Warfare。

---

作者附注：本文件全部内容为 BattleTech 第一层正史规则数据，逐项核对自 TechManual 原文，标注印刷页码。未做任何 AU 推演，未向 外天体AU设定对话录 或任何设定参照文件添加内容。文中出现的 XL 引擎、Endo-Steel、Ferro-Fibrous 等技术的年代与参数，仅为正史事实，不构成外天体AU 中 Improved 系列变体的任何既定设定；相关关联性判断属分析层，须经明确裁定后方可进入 AU 记录。
