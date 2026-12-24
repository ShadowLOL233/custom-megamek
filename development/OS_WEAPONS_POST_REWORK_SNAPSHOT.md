# OS 武器 — 改动落实后的机制与数值快照

> **文档定位**: 假设 `OS_LASER_REWORK_DRAFT.md` 所有改动计划 (§A §12 集束/高能 + §B §13 UI +
> §C §14 Laser Rework + §D §15 Intro Obsolete) **全部落实后**, OS 激光武器与相关系统的目标状态。
>
> **用途**:
> - **Playtest 校对**: 实际在 MML / 游戏里测的时候, 跟本文档对照看数值是否跟目标一致
> - **Design review**: 让人一眼看完"改完之后长啥样", 而不用看 4 份不同的改动计划
> - **归档基线**: 当某个 phase 实际 landed 时, 比对本文档确认落地完整性
>
> **配套文档**:
> - 当前代码数值 (未改动前): `OS_WEAPONS_VALUES_AND_MECHANICS.md`
> - 完整改动草案: `OS_LASER_REWORK_DRAFT.md`
> - 设计源头: `OS_TECHBASE_DEVELOPMENT_PLAN.md` §12-§15
>
> **本文档不改代码**, 不是实现清单 — 是"假设都完成后"的终态描述。

---

## 目录

- [§1 OS 激光武器完整目录 (落实后)](#1)
- [§2 Introductory 武器清单 (22 件, extinct 2885)](#2)
- [§3 OS 电子子系统与武器协同](#3)
- [§4 OS 武器时间线概览](#4)
- [§5 跟 Canon / Clan 武器的对标汇总](#5)

---

<a id="1"></a>
## §1 OS 激光武器完整目录 (落实后)

落实后 OS 激光谱系按 **size × 子族** 展开。总计 ~70 件激光武器 (含 Pulse / Heavy / ER / EXR / VSP / Hyper 变体 + 2 件集束激光)。

### 1.1 基础激光 (Small / Medium / Large) — Introductory

> 这些是**内战前 (2786 前) 量产**的 IS 等效件, SL=INTRO, extinct=2885。

| 武器 | dmg | heat | 射程 | toHit | t/c | BV | Intro / Extinct |
|---|---|---|---|---|---|---|---|
| OSLaser Small | 3 | 1 | 1/2/3 | 0 | 0.5t / 1c | 9 | 2300 / **2885** |
| OSLaser Medium | 5 | 3 | 3/6/9 | 0 | 1t / 1c | 46 | 2300 / **2885** |
| OSLaser Large | 8 | 8 | 5/10/15 | 0 | 5t / 2c | 123 | 2316 / **2885** |

### 1.2 基础 Pulse Laser (Small / Medium / Large) — Introductory (新建)

> Star League 中期量产件 (2609), 走 canon IS SPL/MPL/LPL 数据。

| 武器 | dmg | heat | 射程 | toHit | t/c | BV | Intro / Extinct |
|---|---|---|---|---|---|---|---|
| OSSmallPulseLaser | 3 | 2 | 1/2/3 | -2 | 1t / 1c | 12 | 2609 / **2885** |
| OSMediumPulseLaser | 6 | 4 | 2/4/6 | -2 | 2t / 1c | 48 | 2609 / **2885** |
| OSLargePulseLaser | 9 | 10 | 3/7/10 | -2 | 7t / 2c | 119 | 2609 / **2885** |

### 1.3 Improve Laser — 2026-12-24 用户批准目标，代码待实施

| 武器 | dmg | heat | S/M/L/E | toHit | t/c | tier |
|---|---|---|---|---|---|---|
| OSImproveLaserSmall | 4 | 1 | 1/2/3/4 | 0 | 0.5t / 1c | Improve |
| OSImproveLaserMedium | 6 | 3 | 3/6/9/12 | 0 | 1t / 1c | Improve |
| OSImproveLaserLarge | 9 | 7 | 5/10/15/20 | 0 | 4t / 1c | Improve |

普通型以低热持续输出为主；Large 与 ER 同重，普通型少占 1 Crit。
覆盖旧快照的普通 S/M 射程和 Large 5t/2c。BV/成本未定，尚未实测。
完整决议见 [本轮归档](OS_ENERGY_BALANCE_REVIEW_2026-12-24.md)。

### 1.4 Improve Pulse Laser (Small / Medium / Large)

> 旧目标草案，未在 2026-12-24 六件非脉冲决议中批准；中型 ER/EXR 已另行批准；本普通 Pulse 家族仍待优先复核，见[讨论起点](OS_ENERGY_BALANCE_REVIEW_2026-12-24.md)。

| 武器 | dmg | heat | 射程 | toHit | t/c |
|---|---|---|---|---|---|
| OSImprovePulseLaserSmall | 4 | 2 | 1/3/4 | -2 | 1t / 1c |
| OSImprovePulseLaserMedium | 7 | 4 | 2/5/8 | -2 | 2t / 1c |
| OSImprovePulseLaserLarge | 10 | 10 | 3/8/12 | -2 | 7t / 2c |

### 1.5 ER Laser — 2026-12-24 用户批准 Improve ER 目标，代码待实施

沿用此前谱系决议：STD ER Small/Medium 从目标谱系删除（现有代码仍保留），Improve ER S/M/L 为 OS 本土 Improve 同期产品。
STD ER Large 不在本轮调整范围，下表保留先前 9/11 草案，不意味着本轮重新批准其数值或来源描述。

| 武器 | dmg | heat | S/M/L/E | toHit | t/c | 状态 |
|---|---|---|---|---|---|---|
| OSERLaserLarge | 9 | 11 | 7/14/19/28 | 0 | 5t / 3c | 既有 STD 草案，本轮未审 |
| OSImproveERLaserSmall | 5 | 2 | 2/4/6/10 | 0 | 0.5t / 1c | 本轮批准 |
| OSImproveERLaserMedium | 6 | 5 | 5/11/17/23 | 0 | 1t / 1c | 本轮批准 |
| OSImproveERLaserLarge | 9 | 12 | 8/16/24/32 | 0 | 4t / 2c | 本轮批准 |

ER 以热量与部分槽位换射程，Large 不再比普通 Improve 更轻。
本表覆盖三续的 Small/Medium heat 1/4，以及更早 Large 10/10、4t/1c；BV 待定。
Clan ER Large 源码射程为 8/15/25/37，OS 的局部优势是中距 16，而非极远射程。
氏族数值是设计参照，不是已证明的物理极限。EXR 非脉冲三件归 §1.7，不在此重复列出。

### 1.6 ER / Improve ER Pulse — 中型 2026-12-24 已批准；S/L 待复核

| 武器 | dmg | heat | S/M/L/E | toHit | t/c | 状态 |
|---|---|---|---|---|---|---|
| OSERPulseLaserMedium | 6 | 4 | 4/8/12/16 | -2 | 1.5t / 1c | 已批准，待实现 |
| OSImproveERPulseLaserMedium | 7 | 5 | 4/8/12/16 | -2 | 1.5t / 1c | 已批准，待实现 |

基础 ER 以少 1 伤换比 Clan Medium Pulse 轻 0.5t；Improve 补到 7 伤，以额外热量支付轻量化收益。
不再直接复制氏族数值；不延用旧 Medium 7/4、2t 或当前 Improve Medium 8/8、2t/2c。
**Small/Large 本轮没有定案**；此前 ER S 3/2、2/4/6、1t/1c 和 L 10/10、6/14/20、6t/2c、
均 -2 的表仅为旧草案，不得作为本次批准值。相关 Improve S/L 同样待独立讨论。
EXR Medium 见 §1.8；完整决议与代码差异见 [本轮归档 §7](OS_ENERGY_BALANCE_REVIEW_2026-12-24.md)。

### 1.7 EXR Laser (Enhanced ER rebrand + 定位重设, 2026-11-17 修订)

> **2026-11-17 修订**: 从原 "新加 EXR 家族" 方案转为 **原 Enhanced ER Laser 系列 rename + 定位重设**。
>
> **新定位**: 高伤 (激光范畴内) + 高射程 + 低热 + **大吨位大 crit 代价** + **Gauss-式殉爆机制**。去掉原 Enhanced ER 的 -1 命中加成签名。
>
> **命名风格**: `EXR + size + Laser` (对应 `OSEXRLargeLaser` / `OSEXRMediumLaser` / `OSEXRSmallLaser`)

| 武器 | dmg | heat | 射程 | toHit | t/c | BV | 殉爆 |
|---|---|---|---|---|---|---|---|
| **EXR Small Laser** (`OSEXRSmallLaser`) | 6 | 2 | 3/6/10/14 | 0 | 1 / 2 | ~65 | 无 |
| **EXR Medium Laser** (`OSEXRMediumLaser`) | 9 | 5 | 5/11/17/24 | 0 | 2 / 2 | ~170 | 5 dmg + 1d6 crit |
| **EXR Large Laser** (`OSEXRLargeLaser`) | **12** | **10** | **9/17/28/38** | 0 | **8 / 3** | **~320** | **10 dmg + 2d6 crit** |

**殉爆机制** (类 Gauss `F_EXPLOSIVE`): crit hit 命中 EXR 槽位 → 内部爆炸。
叙事: EXR 的精密液冷管路 + 激光二极管高压过冷却 → crit 下易殉爆。
- Large: 10 dmg internal + 2d6 额外 crit roll
- Medium: 5 dmg internal + 1d6 额外 crit roll
- Small: 无 (激光介质 scale 过小)

**对标 Clan ER Large 验证**:
- Clan ER Large: 10/12/8-15-25/4t 1c/BV 248 (BV/WSC_t = 24.8)
- EXR Large: 12/10/9-17-28/8t 3c/BV 320 (BV/WSC_t = 24.6) — **公平定价**
- EXR 用 2× 吨位 / 3× crit / 殉爆风险 换 +2 dmg / -2 heat / +1-3 格射程

**对标 OS ER PPC**: EXR Large 综合碾压 ER PPC, 但 +1t / BV +91 / 殉爆 / 无 PPC Capacitor 增强 / 晚 200 年才问世 — 两者不同 tier 不直接竞争, 保持存在空间。

### 1.8 EXR Pulse — 中型 2026-12-24 已批准；S/L 待复核

EXR 承接原 Enhanced ER Pulse 家族的更名与重定位，不与旧家族并存。

| 武器 | dmg | heat | S/M/L/E | toHit | t/c | BV |
|---|---|---|---|---|---|---|
| EXR Medium Pulse（拟 OSEXRMediumPulseLaser） | 7 | 7 | 5/10/15/21 | -1 | 2t / 1c | 待重算 |

以 Clan ER Medium Pulse 为同级参照：多 1 热，M/L 各延长 1 格，武器占位少 1c。
这不代表整机一定净省槽位，额外散热仍要计算。相对 Improve ER，它更远，但更重、更热且精度较低。
覆盖旧 Medium 10/12、4/8/12/16、2t/2c、-3；也覆盖此前未定案的 9 伤候选。
不自动沿用旧 BV 240，不额外批准新的殉爆机制。

**Small/Large 尚未定案**。仅为历史记录，当前 Enhanced ER Pulse 源码是 Small 5/4、3/5/7/10、
1t/1c、-3；Large 14/18、6/14/22/30、6t/4c、-3，不能将其视为已批准 EXR 目标。

### 1.9 Heavy Laser 系列 (保持 canon dmg 换 range 曲线)

| 武器 | dmg | heat | 射程 | toHit | t/c | tier |
|---|---|---|---|---|---|---|
| OSHeavyLaserSmall | 6 | 4 | 2/4/6 | +1 | 1t / 1c | Standard |
| OSHeavyLaserMedium | 10 | 10 | 3/6/9 | +1 | 2t / 2c | Standard |
| OSHeavyLaserLarge | 16 | 18 | 5/10/15 | +1 | 4t / 3c | Standard |
| OSImproveHeavyLaserLarge | 18 | 16 | 5/11/17 | +1 | 4t / 3c | Improve |
| OSERHeavyLaserLarge | 16 | 20 | 7/14/22 | +1 | 5t / 3c | Improve |

### 1.10 Heavy Pulse Laser (改) — 新 UAC-style 双发机制

> **命名**: 原 "Heavy Large Pulse Laser" → **"Large Heavy Pulse Laser"** (Large 做形容词修饰 Heavy Pulse)
>
> **新机制**: `setModes({MODE_LASER_SINGLE, MODE_LASER_DOUBLE_TAP})`;
> double tap = single roll double damage (mirror UAC); nat 2 → jam; heat 2× in double mode。
>
> **BV**: base × **×1.30** (对齐 UAC, Pulse 加成已在 base BV)

| 武器 | dmg | heat (single) | heat (double) | 射程 | toHit | t/c | BV (double) |
|---|---|---|---|---|---|---|---|
| **OSSmallHeavyPulseLaser** | 5 | 2 | 4 | 1/2/3 | -1 (净) | 2t / 1c | ~55 |
| **OSMediumHeavyPulseLaser** | 8 | 6 | 12 | 2/4/6 | -1 (净) | 4t / 2c | ~115 |
| **OSLargeHeavyPulseLaser** | 12 | 11 | 22 | 3/6/9 | -1 (净) | 7t / 2c | **~235** |

(Improve Heavy Pulse 按比例 scaling)

### 1.11 VSP Laser (新加 Enhanced tier)

> **基础 VSP** = canon fixed range curve (range-based damage + range-based toHit),
> 数据对标 canon ISVSPL。叙事血统 = OS 液态激光介质 (独立于 WoB)。

| 武器 | dmg (S/M/L) | heat | 射程 | toHit (S/M/L) | t/c | BV |
|---|---|---|---|---|---|---|
| **OSVSPLaserSmall** | 3 / 2 / 1 | 3 | 2/4/6 | -3 / -2 / -1 | 2t / 1c | ~50 |
| **OSVSPLaserMedium** | 9 / 7 / 5 | 7 | 2/5/9 | -3 / -2 / -1 | 4t / 2c | ~123 |
| **OSVSPLaserLarge** | 11 / 9 / 7 | 10 | 4/8/15 | -3 / -2 / -1 | 9t / 4c | ~272 |

### 1.12 集束激光系 (剥离 Resonance 后) + 3 模组

> Binary / Trinary 基础武器**不再内建 Resonance**, 走 modular 平台设计。

| 武器 | dmg (base) | heat | 射程 | toHit | t/c | BV (base) |
|---|---|---|---|---|---|---|
| **BinaryLaserSystem** | 16 | 16 | 5/10/15 | 0 | 7t / 4c | ~200 |
| **TrinaryLaserSystem** | 24 | 24 | 5/10/15 | 0 | 11t / 6c | ~310 |

**3 可选模组** (全 2t/2c, Advance, TR F, 3060/3070/3080):

| 模组 | 效果 (on Binary 16 dmg) | BV 修正 |
|---|---|---|
| **RM** (Resonance) | vs 标装 ×1.30 → 21 dmg; vs 特种装甲无加成; +2 heat (Binary) / +4 (Trinary) | **+80 BV** |
| **LEM** (EM Modulator) | Armor Reconfiguration (绕过 Reflective/Reactive/Hardened/Ferro-Lamellor/HHFL 削减) | 武器 ×1.15 + **+30 BV** |
| **LEC** (Energy Capacitor) | 充能 1 回合 → 下次 +5 dmg / +5 heat; 充能态殉爆 5 dmg + 2d6 crit | **+60 BV** |

**组合示例** (Binary + 模组):

| Build | vs Standard | vs HHFL | 定位 |
|---|---|---|---|
| Binary base | 16 | 6.4 | 中性 |
| Binary + RM | **21** | 6.4 | 反标装特化 |
| Binary + LEM | 16 | **16** | 反精英装甲 |
| Binary + LEC (已充能) | 21 | 11.4 | 节奏爆发 |
| Binary + RM + LEC | 26 | 11.4 | 反标装爆发 |
| Binary + LEM + LEC | 21 | **21** | 反精英爆发 |
| Binary + RM + LEM | **INVALID** (optics mutex) | — | — |

### 1.13 高能激光系 (HPER Laser 3 变体) — Experimental

> **必需堆**: HSM (2t/2c) + C-2500 Combat Computer Core (1t/2c) — host Mek 不装 → MML 构造期拒绝。
>
> **精度**: **只在 host 挂 BCS 时激活** (network-conditional)。不入网 = 零加成, 走标准 BT range 罚。

| 变体 | dmg | heat | 射程 | t/c | BV (本体) | 系统 BV | BCS 精度 (入网) |
|---|---|---|---|---|---|---|---|
| **Large HPER Laser (base)** | 28 | 32 (+1d6 t3+) | 12/24/36/50 | 8t / 6c | 900 | ~1000 | **-1 全距** |
| **Large HPER Laser Extended** (新) | 24 | 28 (+1d6 t3+) | **14/28/42/60** | 8t / 6c | 780 | ~880 | **Long -1 / Ext -2** |
| **Large HPER Laser Close** (新) | 36 | 32 (+1d6 t3+) | **8/16/24/32** | 10t / 7c | 1050 | ~1150 | **Short -2 / Med -1** |

**删除**: `OSERBinaryLaserSystem`, `OSERTrinaryLaserSystem` (职能并入 HPER Laser)。

---

<a id="2"></a>
## §2 Introductory 武器清单 (22 件, extinct 2885)

**定义**: 内战前 (2786 前) 量产的 IS 等效件, SL=INTRO, extinct=2885, reintro=DATE_NONE。

### 2.1 完整清单

| # | 武器 | dmg | heat | 射程 | toHit | t/c |
|---|---|---|---|---|---|---|
| **激光 (6)** | | | | | | |
| 1 | OSLaser Small | 3 | 1 | 1/2/3 | 0 | 0.5t / 1c |
| 2 | OSLaser Medium | 5 | 3 | 3/6/9 | 0 | 1t / 1c |
| 3 | OSLaser Large | 8 | 8 | 5/10/15 | 0 | 5t / 2c |
| 4 | OSSmallPulseLaser | 3 | 2 | 1/2/3 | -2 | 1t / 1c |
| 5 | OSMediumPulseLaser | 6 | 4 | 2/4/6 | -2 | 2t / 1c |
| 6 | OSLargePulseLaser | 9 | 10 | 3/7/10 | -2 | 7t / 2c |
| **能量其他 (3)** | | | | | | |
| 7 | OSPPC | 10 | 10 | 3/6/12/18 (min 3) | 0 | 7t / 3c |
| 8 | OSFlamer | 2 | 3 | 1/2/3 | 0 | 1t / 1c |
| 9 | OSMachineGun | 2 | 0 | 1/2/3 | 0 | 0.5t / 1c |
| **弹道 (4)** | | | | | | |
| 10 | OSAC 2 | 2 | 1 | 4/8/16/24 (min 4) | 0 | 6t / 1c |
| 11 | OSAC 5 | 5 | 1 | 3/6/12/18 (min 3) | 0 | 8t / 4c |
| 12 | OSAC 10 | 10 | 3 | 0/5/10/15 | 0 | 12t / 7c |
| 13 | OSAC 20 | 20 | 7 | 0/3/6/9 | 0 | 14t / 10c |
| **导弹 (7)** | | | | | | |
| 14 | OSLRM 5 | 1 × 5 cluster | 2 | 6/7/14/21 (min 6) | 0 | 2t / 1c |
| 15 | OSLRM 10 | 1 × 10 cluster | 4 | 6/7/14/21 | 0 | 5t / 2c |
| 16 | OSLRM 15 | 1 × 15 cluster | 5 | 6/7/14/21 | 0 | 7t / 3c |
| 17 | OSLRM 20 | 1 × 20 cluster | 6 | 6/7/14/21 | 0 | 10t / 5c |
| 18 | OSSRM 2 | 2 × 2 cluster | 2 | 0/3/6/9 | 0 | 1t / 1c |
| 19 | OSSRM 4 | 2 × 4 cluster | 3 | 0/3/6/9 | 0 | 2t / 1c |
| 20 | OSSRM 6 | 2 × 6 cluster | 4 | 0/3/6/9 | 0 | 3t / 2c |
| **导弹火控 (2)** | | | | | | |
| 21 | OSNarcIntro (MiscType + AmmoType) | — | — | — | — | 3t / 2c |
| 22 | OSArtemisIVIntro (MiscType) | — | — | — | — | 1t / 1c |

### 2.2 时间线语义

```
2300 ─── 基础激光/AC/LRM/SRM intro
  ...
2460 ─── OSPPC intro
  ...
2609 ─── IS Pulse 激光 intro (Star League era)
  ...
2786 ─── Star League 内战 ──────────────┐
2821 ─── Succession Wars 开始            │  本批次件在此前量产
                                        │
  ...                                   │
2885 ────────────────────────────────── X  ← 全线 extinct (22 件一致)
  ...                        ╱╲
             15 年 gap     叙事性紧张期: OS 军队技术断层焦虑
  ...                        ╲╱
2900 ─── OSImprove* 激光普及 ──────── 新的技术突破窗口
  ...
2950 ─── OSEnhanced*
  ...
3000 ─── VSP / VSPFMC / Advance 系列 (Binary/Trinary + RM/LEM/LEC)
  ...
3045 ─── HPER Laser 系列 (Experimental)
```

---

<a id="3"></a>
## §3 OS 电子子系统与武器协同

### 3.1 BCS / CCS / 武器依赖关系

| 武器 / 组件 | 依赖 | 效果 |
|---|---|---|
| **HPER Laser (3 变体)** | 必需 HSM + C-2500 (构造期 gate) | TestMek 校验; 不装 → MML 拒绝保存 |
| HPER Laser | 可选 BCS 入网 | **激活精度加成** (ER -1 全距 / EXR L-1 E-2 / Heavy S-2 M-1); 不入网零精度 |
| HPER Laser | 可选 CCS Energy FCM | 叠加 -1 命中 (独立于 BCS 精度) |
| **VSP Laser** | 可选 VSPFMC (`F_OS_CCS_VSP_CONTROLLER`) | 无 VSPFMC → canon 范围精度; 挂 VSPFMC → +Fire Mode 切换 |
| VSP + VSPFMC | 可选 BCS + CCS Energy FCM | VSPFMC 额外 **-1 命中** (若 host 装齐 BCS+CCS Energy FCM) |
| **Binary / Trinary Laser** | 可选 RM / LEM / LEC 模组 (任意组合, RM ⊥ LEM) | 见 §1.12 |

### 3.2 §9.6 Network Coordination Cap 交互

- **HPER Laser BCS 精度**: **独立于** `networkCoordinationToHit` 路径, 不受 §9.3 -2 总上限约束 — EXP tier 件"破上限 privilege"
- **VSPFMC CCS 协调 -1**: **独立于** network cap, 不走 Kestrel/Shrike 协调路径
- **CCS Energy FCM** (挂 HPER Laser 或 VSP 的): 独立叠加

### 3.3 Modular 武器 BV 记账 (§12.6 Q4 决议)

| 模组 / 加成件 | BV 记账方式 |
|---|---|
| RM | 系统 flat **+80** |
| LEM | 武器 **×1.15** + 模组自身 flat **+30** |
| LEC | 系统 flat **+60** |
| HSM (Hyper 必需) | 自身 BV + 不加乘数 (必需堆的 BV 都走 flat) |
| C-2500 (Hyper 必需) | 同 HSM |
| VSPFMC | 武器 **×1.15** + 模组自身 flat **+60** |
| Heavy Pulse Double-Tap (mode switch) | base weapon **×1.30** (对齐 UAC) |

---

<a id="4"></a>
## §4 OS 武器时间线概览

### 4.1 Tier × Intro 日期 (激光家族为主)

| Tier | Intro / Prod / Common | Extinct | 代表件 |
|---|---|---|---|
| **Intro (SL=INTRO)** | 2300-2609 / … / … | **2885** | OSLaser S/M/L, OSAC 2/5/10/20, OSPPC, OSPulseLaser S/M/L, OSLRM/SRM, OSFlamer, Narc, Artemis IV |
| **Standard (SL=STANDARD)** | 2805 / 2820 / 2840 | DATE_NONE | OSHeavyLaser 系列, OSPlasmaCannon (旧 Intro 升级), OSERLaser 基础 |
| **Improve (SL=ADVANCED)** | 2900 / 2930 / 2960 | DATE_NONE | OSImproveLaser 系列, OSImproveHeavyLaser, OSImproveERPulse, OSPlasmaCannon (新 tier 后) |
| **Enhanced (SL=ADVANCED)** | 3000 / 3010 / 3020 | DATE_NONE | OSEnhancedERLaser, **OSEXRLaser, OSEXRPulseLaser, OSVSPLaser + VSPFMC** |
| **Advance (SL=ADVANCED)** | 3060 / 3070 / 3080 | DATE_NONE | **Binary/Trinary + RM/LEM/LEC**, OSEnhancedERPulse |
| **Experimental (SL=EXPERIMENTAL)** | 3045 / 3050 / 3055 | DATE_NONE | **HPER Laser 3 变体** (ER / EXR / Heavy) |

### 4.2 关键观察

1. **2885 extinct**: 22 件 Intro 武器一致绝迹, 后续 OS 军队**不可生产或重装**。这些件在 2885 后的战场只在**旧机甲残骸**中出现。
2. **2900 Improve 普及**: Intro 绝迹后 15 年 gap, 填补这个 gap 的是 **OSImprove* 系列** (更先进的激光 + 新 AC + 新导弹)。
3. **3000 Enhanced**: OS 技术成熟期, VSP / EXR / EXR Pulse 都在此 tier。
4. **3045 Experimental** (HPER Laser): **比 Advance (3060) 早** — 代表 OS 技术边缘的"原型件", 虽然诞生早但规模化推迟; Advance (3060) 才是量产成熟期。

---

<a id="5"></a>
## §5 跟 Canon / Clan 武器的对标汇总

### 5.1 OS 激光 vs Canon IS 激光

| OS 武器 | 对标 Canon IS | 数据关系 |
|---|---|---|
| OSLaser S/M/L | ISLaser S/M/L | 照抄 |
| OSSmallPulseLaser / Medium / Large | ISSmallPulse / Medium / LargePulse | 照抄 |
| OSHeavyLaser Large | ISHeavyLaser Large (canon ISLargeHeavyLaser) | 照抄 canon IS Heavy 系 |
| **OSLargeHeavyPulseLaser** | *(canon IS 无对应件)* | **OS 原创 — 双发 Heavy Pulse** |

### 5.2 OS 激光 vs Clan 激光

| OS 武器 | 对标 Clan | 数据关系 |
|---|---|---|
| **OSERPulseLaserLarge** | CLLargePulse (**不是** CLERLargePulse) | **对标 Clan Pulse** (6/14/20) |
| **OSEXRLaserLarge** | CLERLargeLaser | **超越**: +1 dmg +2-3 格; 代价 2× 吨位 / 3× crit |
| **OSEXRPulseLaserLarge** | CLERLargePulse | **数据对标**: 7/15/23 完全一致; 代价 2× 吨位 / 3× crit |
| **OSVSPLaserLarge** | ISVSPLLarge (canon WoB) | **数据对标** (11/9/7 @ 10h / 4-8-15); 血统叙事不同 |
| **OSHeavyLaserLarge** | CLHeavyLargeLaser | 照抄 Clan Heavy 数据 |

### 5.3 OS 独有件 (无 Canon 对应)

- **Binary Laser System + RM/LEM/LEC 模组**: OS 独创 modular 中距平台
- **HPER Laser ER / EXR / Heavy**: OS 独创 Experimental 超距狙击/爆发件
- **VSPFMC**: OS 独创 VSP 增强模组 (BCS/CCS-gated)
- **OSLargeHeavyPulseLaser (双发)**: OS 独创 Heavy Pulse 机制

---

**文档版本**: 2026-11-17 v1.0 (初始快照)
**下次更新触发**: 任一 phase 实际 landed 时, 比对本文档确认落地数值与机制与目标一致; 若有偏差,
更新本文档以反映实际状态或调整 DRAFT 以纠正方向。
