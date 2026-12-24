# OS Laser Rework — 完整改动计划草案

> **文档定位**: 统一汇总所有**尚未落地**的 OS 激光 (及相关系统) 改动计划,作为 §12-§15 四大 PLAN
> section 的**单文档查询入口**。所有改动都在 `OS_TECHBASE_DEVELOPMENT_PLAN.md` 有对应条目索引。
>
> **配套文档**:
> - 设计源头: `OS_TECHBASE_DEVELOPMENT_PLAN.md` §12 / §13 / §14 / §15
> - 当前代码数值 (未改动前): `OS_WEAPONS_VALUES_AND_MECHANICS.md`
> - **假设所有改动落实后的武器机制与数值全貌**: `OS_WEAPONS_POST_REWORK_SNAPSHOT.md`
> - 议题日志: `开发日志.md` 2026-11-17 / 2026-11-17(续)
>
> **本文档不改代码**。代码落地动作应在 implementation phase 阶段按 PLAN 的 phase 清单推进。

---

## 目录

- [§A 集束激光系 + 高能激光系架构重构 (PLAN §12)](#A)
- [§B MML Validation UI 增强 (PLAN §13)](#B)
- [§C Laser Family Rework (PLAN §14)](#C)
- [§D Introductory 武器 Obsolete 批次 (PLAN §15)](#D)
- [§E 跨块依赖与推进顺序](#E)
- [§F 2026-12-24 已批准非脉冲基线与下一段脉冲复核](#F)
- [§G 2026-12-24 已批准中型脉冲三档](#G)

---

<a id="A"></a>
## §A 集束激光系 + 高能激光系架构重构 (PLAN §12)

**状态**: 设计定稿 2026-11-13, 开放问题 2026-11-17 全部决议, 代码未实施。

### A.1 技术线拆分

原"异种集束激光系"拆为两条独立技术线:

- **集束激光系** (Advance tier, modular medium-range platform)
  - Base: Binary / Trinary Laser System (Resonance 剥离)
  - 3 可选模组 (全 2t/2c, Advance, TR F, 3060/3070/3080): **RM / LEM / LEC**
  - 互斥关系: **RM ⊥ LEM** (都改武器光学); LEC 跟二者兼容
- **高能激光系** (Experimental tier, 3 变体)
  - **Large HPER Laser (base)** 28 dmg / 32 heat / 12-24-36-50 / 8t 6c / BV 900
  - **Large HPER Laser Extended** (新) 24 / 28 / **14-28-42-60** / 8t 6c / BV 780 — 延伸射程 + 降功率
  - **Large HPER Laser Close** (新) 36 / 32 / **8-16-24-32** / 10t 7c / BV 1050 — 近距 punch
  - 必需: HSM (2t/2c) + C-2500 Combat Computer Core (1t/2c)
  - **BCS 网络激活精度**: ER -1 全距 / EXR Long -1 Ext -2 / Heavy Short -2 Med -1; 不入网零加成
- **删除**: ER Binary / ER Trinary (职能并入 HPER Laser)
- **推迟**: Hyper PPC → 走 "Heavy PPC 超重 mech 演化" 独立批次

### A.2 三模组规格

| 模组 | 内部名 | t/c | 兼容 | 效果 | BV 修正 |
|---|---|---|---|---|---|
| **RM** (Resonance) | `OSLaserResonanceModule` | 2/2 | Binary/Trinary (一对一) | vs 标装 Binary ×1.30 / Trinary ×1.50 伤害; vs 特种装甲无加成; 触发回合 Binary +2 / Trinary +4 heat | **flat +80 BV** |
| **LEM** (EM Modulator) | `OSLaserEnergyModulator` | 2/2 | Binary/Trinary (⊥ RM) | **Armor Reconfiguration**: 绕过 Reflective/Reactive/Hardened/Ferro-Lamellor/HHFL/Energy Absorption 的伤害削减 | 武器 **×1.15** + 模组自身 **+30** |
| **LEC** (Energy Capacitor) | `OSLaserEnergyCapacitor` | 2/2 | Binary/Trinary (全兼容) | 充能 1 回合 (占 crit 不开火); 下次开火 **+5 dmg / +5 heat**; 充能态被爆头 5 伤 + 2d6 crit (类 PPC Capacitor 殉爆) | **flat +60 BV** |

### A.3 §12.6 已决议开放问题 (2026-11-17)

- **Q1 ✅ 必需组件 gate** → 构造期 (`TestMek.correctCriticals`, 走 Artemis `TestEntity.java:1985-2006` 配对校验 pattern)
- **Q2 ✅ LEC 充能状态** → 复用 PPC Capacitor (`Mounted.chargeState` ChargeLevel 三态 + 新 `MODE_LEC_CHARGED` 模式字符串; handler 继承 `PPCCapacitorHandler`)
- **Q3 ✅ RM 触发检测** → `weapon.getLinkedBy()` 一对一 linking + 新武器 flag `F_OS_LASER_RESONANCE_COMPATIBLE` (Artemis precedent, 7 层触点清单见 PLAN §12.7)
- **Q4 ✅ Modular BV 记账** → RM flat +80 / LEM ×1.15 + flat +30 / LEC flat +60 (分治: 条件均匀→flat; 决定性稀少→乘数; 周期性→flat)

### A.4 实施路线 (PLAN §12.5)

| Phase | 内容 | 预估 |
|---|---|---|
| **P0** | **§13 MML Validation UI Phase A (前置)** | Low-Medium |
| **P1** | 3 个 MiscType 模组 + 挂载约束 | Medium |
| **P2** | Binary/Trinary handler 剥 Resonance 改 RM 触发 | Medium |
| **P3** | LEM handler (绕过装甲 reduction) + LEC handler (充能状态机) | Medium-high |
| **P4a** | HPER Laser 新 2 变体 (EXR + Heavy) 武器类 | Low |
| **P4b** | 删 HPER Laser `-1` 内建精度, 换为 BCS 网络条件精度 block | Medium |
| **P4c** | TestMek 构造期 HSM + C-2500 强制校验 | Medium |
| **P4d** | HSM 兼容范围扩展到三 Hyper 变体 | Low |
| **P4e** | equipmentmessages.properties 文案 | Low |
| **P5** | 删 ER Binary / ER Trinary + addLookupName 存档兼容 + compile + MML lint + 实测 | Low |

---

<a id="B"></a>
## §B MML Validation UI 增强 (PLAN §13)

**2026-12-23 更新（优先于下方原始草案）**：用户确认 Phase A+B 同批，范围扩大至所有装备类别。
已实现统一类别色条/淡色背景、独立错误红框和结构化装备校验信息；10 项回归测试及独立编译通过。
同日续：mm-data 已恢复，三仓正式编译及启动数据同步通过，实机验收仍未完成。详情与最终配色见 PLAN §13
及开发日志 2026-12-23。下方仅保留原始设计背景；“尚未实施”、覆盖背景红色和旧四类配色已被本次实现取代。


**状态**: 设计定稿 2026-11-17, 代码未实施。**P0 前置于 §12 任何 construction-time gate 代码**。

### B.1 Driver 与现状

§12 HPER Laser + 集束 lasers 引入 5 件 linking-dependent 模组 (HSM / C-2500 / RM / LEM / LEC)。
现 MML 只有单一 "unit invalid" label (`StatusBar.java:232`), 无 per-component 粒度 → 玩家无法定位
故障槽。没有 per-cell UX 支撑, §12 构造期 gate 会 silent failure。

### B.2 Phase A — Invalid 红框 (P0 前置)

| Scope | File | 改动 |
|---|---|---|
| 新色键 | `CConfig.java` | 加 `GUI_COLOR_INVALID` (默认红 `#E53935`) |
| 错误解析 | `StatusBar.java` 或新 helper | 把 `testEntity.correctEntity(sb)` 输出解析为 `Map<Mounted, String>` — 推荐走路 2 (新 `correctEntityDetailed(List<ValidationFinding>)` API, 不走 regex-parse 字符串) |
| 单槽着色 | `CritCellUtil.formatCell` 签名加 `Set<Mounted> invalidMounts` + `Map<Mounted, String> errors`; 若 invalid 覆盖背景色 + tooltip 显示 error | 核心改动 |
| 刷新 wiring | MekLab tabs | `refresh()` 触发 Critical Slots 重绘 |

### B.3 Phase B — MechWarrior 风武器分色

现 `GUI_COLOR_WEAPONS` 拆 4 子类:

| 子类 | 默认色 | 调度规则 |
|---|---|---|
| `GUI_COLOR_WEAPON_ENERGY` | 青蓝 `#4FA8D8` | Laser / PPC / Flamer / Plasma Cannon |
| `GUI_COLOR_WEAPON_BALLISTIC` | 橙金 `#E89B3F` | AC / Gauss / MG / HVAC |
| `GUI_COLOR_WEAPON_MISSILE` | 深红 `#C04F4F` | LRM / SRM / MRM / MML / ATM / Narc |
| `GUI_COLOR_WEAPON_PHYSICAL` | 棕 `#8B6B3F` | Sword / Hatchet / TSM 等 |

### B.4 Phase C — 右键修复建议 (deferred)

Invalid 槽右键 → "Missing: HSM — add from Unallocated / move Artemis to same location / …"。
Requires `ValidationFinding` 带 `List<RepairAction>`。A+B 实战验证后再定。

### B.5 实施路线

| Phase | 预估 | 阻塞 |
|---|---|---|
| **P0.1** (Phase A fundamental) | Low-Medium | **阻塞 §12 playtest** |
| P0.2 (Phase B subcolor) | Low | 独立; nice-to-have |
| (deferred) Phase C | Medium-high | A+B 实战验证后 |

---

<a id="C"></a>
## §C Laser Family Rework (PLAN §14) — 6 大设计块

**状态**: 设计定稿 2026-11-17, 代码未实施。独立于 §12 (不同 weapon subset), 无阻塞依赖。

### C.1 Block A — Heavy / Heavy Pulse 两族分化

**Heavy Laser**: 保持 canon 定位 (伤害换射程 + 精度 + 热), 数据不变:

| 武器 | dmg | heat | 射程 | toHit | t/c | BV |
|---|---|---|---|---|---|---|
| OSHeavyLaserLarge | 16 | 18 | 5/10/15 | +1 | 4t/3c | 244 |
| OSHeavyLaserMedium | 10 | 10 | 3/6/9 | +1 | 2t/2c | ~120 |
| OSHeavyLaserSmall | 6 | 4 | 2/4/6 | +1 | 1t/1c | ~60 |

**Heavy Pulse 系** (新 UAC-style 双发机制):

| 武器 | dmg | heat | 射程 | toHit | t/c | BV (base × 1.30) |
|---|---|---|---|---|---|---|
| **OSLargeHeavyPulseLaser** | 12 | 11 | 3/6/9 | -1 (净) | 7t/2c | **~235** |
| **OSMediumHeavyPulseLaser** | 8 | 6 | 2/4/6 | -1 (净) | 4t/2c | ~115 |
| **OSSmallHeavyPulseLaser** | 5 | 2 | 1/2/3 | -1 (净) | 2t/1c | ~55 |

**命中**: Pulse 加成 -2 + Heavy 罚 +1 = 净 -1 (跟 canon Clan Heavy Pulse 一致)。

**双发机制**:
- `setModes({MODE_LASER_SINGLE, MODE_LASER_DOUBLE_TAP})`
- Single mode: 单发, canon pulse behavior
- Double tap mode: **single attack roll** 解算 2 发伤害 (mirror UAC `UACWeapon.java:68`)
- **Nat 2 → jam** (类 UAC): 下一回合不可用, 需要 unjam
- **热量 double** (double-tap heat = 2× single-tap heat)
- 命中: 2 发共享 attack roll (命中率不 double)

**命名调整**:
- 原 `name = "Heavy Large Pulse Laser"` → **`"Large Heavy Pulse Laser"`** (Large 做形容词修饰 Heavy Pulse)
- 原内部名 `OSHeavyLargePulseLaser` → `OSLargeHeavyPulseLaser`
- 加 `addLookupName("Heavy Large Pulse Laser")` 做存档兼容

**BV 乘数 ×1.30** (对齐 UAC): Pulse 加成已在 base BV 里体现, double-tap 本身的价值跟 UAC 对等。

### C.2 Block B — ER Pulse / EXR Pulse 严格对标氏族射程

> **2026-12-24 状态校正**：下表 EXR 是早期方案；后续 §C.3 明确仅确定更名、数值 pending。不要将 10/13、8t/3c、-2 视为最新已批准值。脉冲谱系统一复核见 §F。

| 系列 | Canon 对标 | dmg | heat | 射程 | toHit | t/c (OS) |
|---|---|---|---|---|---|---|
| **OS ER Pulse Large** (改) | Clan Large Pulse | 10 | 10 | **6/14/20** | -2 | 6t/2c |
| **OS EXR Pulse Large** (新) | Clan ER Large Pulse | 10 | 13 | **7/15/23** | -2 | **8t/3c** |

(Medium / Small 按 Clan 对标件 scaling, 详见 SNAPSHOT 文档)

### C.3 Block C — Enhanced ER 系列 rename 为 EXR + 定位重设 (2026-11-17 修订)

**修订背景 (2026-11-17)**: 原方案 "新加 EXR 家族" 跟后续"HPER Laser 家族 (原 Hyper Laser)"的命名冲突,且重复 Enhanced ER 的生态位。本轮收敛为:
- **原 Enhanced ER Laser 系列 rename 为 EXR Laser 系列** (命名风格: `EXR + size + Laser`, 对应内部类 `OSEXRLargeLaser` / `OSEXRMediumLaser` / `OSEXRSmallLaser`)
- **定位重设**: 从原 Enhanced ER 的"-1 命中加成" **转为** "高伤 (激光范畴内) + 高射程 + 低热 + 大吨位大 crit 代价 + Gauss-式殉爆"
- 去掉 -1 命中加成 (该签名废弃)
- 加 `F_EXPLOSIVE` 殉爆机制 (Large / Medium 加, Small 不加)
- **Enhanced ER Pulse 系列同步 rename 为 EXR Pulse Laser 系列**, 但本轮**仅 rename**, 数值和定位调整 pending (待后续处理)

**EXR Laser 数值**:

| 武器 | dmg | heat | 射程 | toHit | **t/c** | **BV** | **殉爆** | 变化 (vs 原 Enhanced ER) |
|---|---|---|---|---|---|---|---|---|
| **EXR Large Laser** | **12** | **10** | **9/17/28/38** | **0** (去 -1) | **8 / 3** | ~**320** | **10 dmg + 2d6 crit** | +1 dmg / -4 heat / 射程 +1/+2/+6/+8 / +3.5t / 持平 crit / +60 BV |
| **EXR Medium Laser** | **9** | **5** | **5/11/17/24** | **0** (去 -1) | **2 / 2** | ~**170** | **5 dmg + 1d6 crit** | +1 dmg / -1 heat / 射程 持平/+1/+2/+4 / +1t / +1c / +25 BV |
| **EXR Small Laser** | **6** | **2** | **3/6/10/14** | **0** (去 -1) | **1 / 2** | ~**65** | **无** (Small 激光 scale 不符殉爆) | +1 dmg / -1 heat / 射程 持平/+1/+2/+4 / +0.5t / +1c / +15 BV |

**殉爆机制细节** (类 Gauss `F_EXPLOSIVE`):
- crit hit 命中 EXR Laser 槽位 → 触发 internal explosion
- Large: **10 dmg internal + 2d6 额外 crit roll**
- Medium: **5 dmg internal + 1d6 额外 crit roll**
- Small: 不加殉爆 (激光介质 scale 过小)
- 叙事: EXR 的"更为先进的冷却与热排系统" = 精密液冷管路 + 激光二极管高压过冷却;crit hit 下易冷却剂泄漏 + 激光介质殉爆

**EXR 对标 Clan ER Large 验证**:

| 维度 | Clan ER Large | **新 EXR Large** |
|---|---|---|
| dmg | 10 | **12** (+2) |
| heat | 12 | **10** (-2) |
| range | 8/15/25 | **9/17/28** (+1/+2/+3) |
| t/c | 4 / 1 | **8 / 3** (+100% 吨位 / +200% crit) |
| BV | 248 | **~320** |
| BV/WSC_t | 24.8 | **24.6** (公平定价) |
| 殉爆 | 无 | **10 dmg** |

**EXR vs OS ER PPC 对比** (保持 ER PPC 存在空间):
- EXR Large 综合碾压 ER PPC (伤 / 热 / 射程 / min range 均优), 但:
  - 吨位 +1t (7 vs 8t)
  - BV +91 (229 vs 320)
  - 殉爆风险 (ER PPC 无)
  - ER PPC 可配 PPC Capacitor 增强到 15/20 dmg
  - ER PPC 是 Standard tier (2805), EXR 是 Enhanced tier (3000) — 200 年早期优势
- 两者不同 tier 不直接竞争, 玩家选择矩阵成立

**叙事**: EXR = "以吨位和 crit 换取更为先进的冷却与热排系统"。精密液冷激光二极管 + 过冷却光学腔 → 低热 + 高伤 + 长射三重优势, 代价是双倍吨位、三倍 crit 占位, 以及冷却管路被 crit 时的殉爆风险。

### C.4 Block D — VSP Laser (新加 Enhanced tier, 单件 + 可加装模组)

**基础 VSP** (canon-style fixed range curve, 装车即用):

| 武器 | dmg (S/M/L) | heat | 射程 | toHit (S/M/L) | t/c |
|---|---|---|---|---|---|
| **OS VSP Laser Small** | 3 / 2 / 1 | 3 | 2/4/6 | **-3 / -2 / -1** | 2t / 1c |
| **OS VSP Laser Medium** | 9 / 7 / 5 | 7 | 2/5/9 | **-3 / -2 / -1** | 4t / 2c |
| **OS VSP Laser Large** | 11 / 9 / 7 | 10 | 4/8/15 | **-3 / -2 / -1** | 9t / 4c |

- Flag: `F_VSP` (canon 保留, 零 handler/BV/UI 改动)
- 血统叙事: "OS 液态激光介质 + 战术计算机辅助频率调制" (**独立于 WoB VSP** 技术线)
- **不做** ER / EXR 变体 (工程边界已到 Enhanced 上沿)

**VSPFMC 模组** (`OSCCSVSPController`) — CCS 子生态新件:

| 属性 | 值 |
|---|---|
| 吨位 / Crit | 1.5t / 2c |
| Tier / TR / SL | Enhanced / F / ADVANCED |
| Intro | 3000 / 3010 / 3020 |
| 挂载约束 | 与 VSP 武器同躯干部位 |
| MiscType flag | 新 `F_OS_CCS_VSP_CONTROLLER` |
| BV | 挂装 VSP ×1.15 + 模组 flat +60 |

**效果三档** (host 电子栈决定):

| Host 配置 | 效果 |
|---|---|
| 裸 VSP (无 VSPFMC) | canon 范围精度 S -3 / M -2 / L -1 |
| VSP + VSPFMC (无 BCS/CCS) | +**Fire Mode 切换** (4 模式) |
| VSP + VSPFMC + **BCS + CCS Energy FCM** | +Fire Mode + **-1 额外命中** (叠加 canon 范围精度) |

**Fire Mode 矩阵** (以 Large 为例):

| Fire Mode | **Short** (dmg/toHit/heat) | **Medium** (dmg/toHit/heat) | **Long** (dmg/toHit/heat) |
|---|---|---|---|
| `MODE_BALANCED` (default) | 11 / -3 / 10 | 9 / -2 / 10 | 7 / -1 / 10 |
| `MODE_SHORT_FOCUS` | **13 / -4 / 13** | 9 / -2 / 10 | **5 / 0 / 7** |
| `MODE_MED_FOCUS` | 10 / -3 / 9 | **11 / -3 / 12** | 6 / -1 / 9 |
| `MODE_LONG_FOCUS` | **5 / 0 / 7** | 9 / -2 / 10 | **9 / -2 / 13** |

Focus 段: +2 dmg / +1 toHit 加成 / +3 heat; 衰减段: -2 dmg / toHit 变差 1 / -3 heat; 中性段保持 Balanced 值。

**MM 实施**: 复用 §12 Q3 `weapon.getLinkedBy()` Artemis precedent + §9.6 OSNetworkDesignators 协调加成的 to-hit block 结构。Handler 内查 `entity.hasBCS()` && `entity.hasCCSEnergyFCM()`。

### C.5 Block E — Scattered Laser 弃置

→ 概念 pivot 为**散射 Plasma**, 存入 `OS_SHELVED_IDEAS.md`。详见该文档的 "Scattered Plasma 预研" 段。

### C.6 Block F — BV 乘数

- Heavy Pulse Double-Tap: **×1.30** (对齐 UAC `UACWeapon.java` canon 定价; Pulse 加成已在 base BV)
- VSPFMC 挂装 VSP 武器: **×1.15** + 模组自身 flat **+60** (参考 §12.6 Q4 LEM 决策的乘数+flat 分治)

### C.7 实施路线 (PLAN §14.2)

| Phase | 内容 | 预估 |
|---|---|---|
| **P1** | Heavy Pulse 双发: 3 件武器类 + handler + mode switch + jam + BV ×1.30 | Medium |
| **P2** | ER Pulse 射程数据重调 + EXR Pulse 新建 3 件 | Low-Medium |
| **P3** | **Enhanced ER Laser 系列重命名为 EXR + 定位重设 + 殉爆** (2026-11-17 修订, 不再是"新建"): 3 件 rename `OSEnhancedERLaser* → OSEXR*Laser`, 数值更新 (见 §C.3), 加 `F_EXPLOSIVE` flag + explosion dmg; Enhanced ER Pulse → EXR Pulse Laser 仅 rename | Medium |
| **P4** | VSP Laser 基础 3 件 | Low-Medium |
| **P5** | VSPFMC 模组: MiscType + handler + BCS+CCS gating + Fire Mode | Medium |
| **P6** | MML lint + unit test + playtest | Low |

---

<a id="D"></a>
## §D Introductory 武器 Obsolete 批次 (PLAN §15)

**状态**: 设计定稿 2026-11-17, 代码未实施。22 件清单 + 批量 extinct 2885 + 新建 13 件 + Plasma Cannon tier 调整。

### D.1 22 件 Intro 清单

| # | 武器 | 现状 | 动作 | Canon 数据参考 |
|---|---|---|---|---|
| **现有 9 件 (加 extinct 2885)** | | | | |
| 1 | OSLaser Small | ✓ | `setISAdvancement(2300, 2316, 2320, **2885**, DATE_NONE)` | 3/1/1-2-3 |
| 2 | OSLaser Medium | ✓ | 同上 | 5/3/3-6-9 |
| 3 | OSLaser Large | ✓ | 同上 | 8/8/5-10-15 |
| 4 | OSPPC | ✓ | 加 extinct 2885 | 10/10/3-6-12-18 (min 3) |
| 5 | OSMachineGun | ✓ | 加 extinct 2885 | 2/0/1-2-3 (0 heat) |
| 6 | OSAC 2 | ✓ | 加 extinct 2885 | 2/1/4-8-16-24 (min 4) |
| 7 | OSAC 5 | ✓ | 加 extinct 2885 | 5/1/3-6-12-18 (min 3) |
| 8 | OSAC 10 | ✓ | 加 extinct 2885 | 10/3/0-5-10-15 |
| 9 | OSAC 20 | ✓ | 加 extinct 2885 | 20/7/0-3-6-9 |
| **移出 Intro 1 件** | | | | |
| — | OSPlasmaCannon | SL=INTRO | **升 SL=ADVANCED, 日期 2900/2930/2960, extinct 不设** | — |
| **新建 13 件 Intro 级** | | | | |
| 10 | OSFlamer | — | 新建 | 2/3/1-2-3 anti-infantry+heat |
| 11 | OSSmallPulseLaser | — | 新建 | 3/2/1-2-3 -2 toHit |
| 12 | OSMediumPulseLaser | — | 新建 | 6/4/2-4-6 -2 toHit |
| 13 | OSLargePulseLaser | — | 新建 | 9/10/3-7-10 -2 toHit |
| 14 | OSLRM 5 | — | 新建 | 1/2 per missile / 2 heat / 6-7-14-21 (min 6) |
| 15 | OSLRM 10 | — | 新建 | 10 missile / 4 heat / 6-7-14-21 |
| 16 | OSLRM 15 | — | 新建 | 15 missile / 5 heat / 6-7-14-21 |
| 17 | OSLRM 20 | — | 新建 | 20 missile / 6 heat / 6-7-14-21 |
| 18 | OSSRM 2 | — | 新建 | 2 missile (2 dmg each) / 2 heat / 0-3-6-9 |
| 19 | OSSRM 4 | — | 新建 | 4 missile / 3 heat / 0-3-6-9 |
| 20 | OSSRM 6 | — | 新建 | 6 missile / 4 heat / 0-3-6-9 |
| 21 | OSNarcIntro | — | 新建 (MiscType / AmmoType pair, 照抄 canon Narc) | — |
| 22 | OSArtemisIVIntro | — | 新建 (MiscType, 照抄 canon Artemis IV FCS) | — |

### D.2 时间线语义

- **extinct = 2885** (2880-2890 中点)
- **reintro = DATE_NONE** (永不复用)
- **Intro → Improve 15 年 gap (2885-2900)**: 叙事性紧张期保留 — "OS 军队渡过技术断层焦虑期", 为 Improve 系列的技术突破铺叙事意义

### D.3 实施路线 (PLAN §15.3)

| Phase | 内容 | 预估 |
|---|---|---|
| **P1** | 现有 9 件 setISAdvancement 批量加 extinct 2885 | Low |
| **P2** | OSPlasmaCannon tier 调整 INTRO → ADVANCED, 日期 2900/2930/2960 | Low |
| **P3** | 新建 13 件 Intro 武器, 全部 TechBase.OUTER_SPHERE, Faction.LEGION, SL=INTRO, extinct=2885 | Medium |
| **P4** | MekFileParser lookup 名对齐 `addLookupName`, 存档兼容 | Low |
| **P5** | MML / MekHQ UI 过滤器显示 "Obsolete" 标签 (如果 UI 支持) | Low (可能自动) |

---

<a id="E"></a>
## §E 跨块依赖与推进顺序

### E.1 依赖图

```
                §B Phase A (MML Validation UI 红框)
                        │
                        │ 阻塞 (construction-time gate 的 UX 前置)
                        ▼
                ┌───────┴───────┐
                │               │
            §A §12 集束/高能  §C §14 Laser Rework
            (RM/LEM/LEC +     (Heavy Pulse / EXR /
             Hyper 3 变体)      VSP + VSPFMC)
                │               │
                └───────┬───────┘
                        │
                        ▼
                §D §15 Intro Obsolete
                (独立, 无阻塞依赖)
```

### E.2 推进顺序建议

**最优路径**:

| Session | 任务 | 阻塞 / 收益 |
|---|---|---|
| **S1** | **§B Phase A** — MML Validation UI 红框 | 阻塞所有 construction-time gate, 2 session 内完 |
| S2 | **§D P1** — 现有 9 件 Intro 武器加 extinct 2885 | 独立, 1 session 内完 |
| S3 | **§D P3** — 新建 13 件 Intro 武器 | 独立 |
| S4-5 | **§A P1-P3** — 集束激光系 3 模组 + 剥 Resonance + handler | §B Phase A 完成后启动 |
| S6-7 | **§A P4a-e** — HPER Laser 3 变体 | 承 S4-5 |
| S8 | **§C P1** — Heavy Pulse 双发 | §B Phase A 完成后启动 |
| S9 | **§C P2-P3** — ER/EXR Pulse + EXR Laser | 独立 |
| S10 | **§C P4-P5** — VSP + VSPFMC | 独立 |
| S11 | 收官: compile + MML lint + 实测 | 全部 |

**插队机会**: WSC 洼地 BV 调整 (2026-11-08 诊断的 5 件) 零依赖, 任意 session 穿插。

### E.3 估计总 session

- **~11 session** 可完成所有 §A-§D 的代码落地 + 实测
- 实际推进会按用户节奏和 playtest 反馈调整; 本估计仅作参考

---

**文档版本**: 2026-11-17 v1.0 (初始归档)
**下次更新触发**: 任一 §A-§D phase 代码落地时, 把该 phase 从本文档"pending"状态标记为"✅ 已实施"

<a id="F"></a>
## §F 2026-12-24 已批准非脉冲基线与下一段脉冲复核

**设计已批准，代码未实施；本节覆盖上述旧稿中相同型号的不同数据。**

| 武器 | 伤害 | 热量 | 近／中／远／极远射程 | 吨位 | Crit | 额外命中修正 |
|---|---:|---:|---|---:|---:|---:|
| Improve Small Laser | 4 | 1 | 1／2／3／4 | 0.5 | 1 | 0 |
| Improve Medium Laser | 6 | 3 | 3／6／9／12 | 1 | 1 | 0 |
| Improve Large Laser | 9 | 7 | 5／10／15／20 | 4 | 1 | 0 |
| Improve ER Small Laser | 5 | 2 | 2／4／6／10 | 0.5 | 1 | 0 |
| Improve ER Medium Laser | 6 | 5 | 5／11／17／23 | 1 | 1 | 0 |
| Improve ER Large Laser | 9 | 12 | 8／16／24／32 | 4 | 2 | 0 |

普通 Large 的最终修订是 4t/1c，ER 为 4t/2c；不采用前一候选的普通 5t/2c。
BV、成本和派生值未定。完整决议及源码差异见 [本轮归档](OS_ENERGY_BALANCE_REVIEW_2026-12-24.md)。

**下一段（未定案）**：普通 Improve Pulse → Improve ER Pulse → EXR Pulse，先审 Medium。
需要统一当前源码、旧目标快照与更名后的技术阶梯，特别是 ADV Legacy 的保留/合并、EXR 的 -3
命中修正与殉爆代价。不能将本轮对非脉冲六件的批准扩展为对脉冲旧稿的批准。

<a id="G"></a>
## §G 2026-12-24 已批准中型脉冲三档

本节覆盖 §C/§F 中 Medium 的旧候选；S/L 不属于此次批准范围。设计已批准，代码未实施。

| 武器 | 伤害 | 热量 | 近／中／远／极远射程 | 吨位 | Crit | 命中修正 |
|---|---:|---:|---|---:|---:|---:|
| OS ER Medium Pulse | 6 | 4 | 4／8／12／16 | 1.5 | 1 | -2 |
| OS Improve ER Medium Pulse | 7 | 5 | 4／8／12／16 | 1.5 | 1 | -2 |
| OS EXR Medium Pulse | 7 | 7 | 5／10／15／21 | 2 | 1 | -1 |

以轻量化/紧凑安装区分 OS 与 Clan，而非复制或同时堆叠伤害、射程、精度。
中型 EXR 的 -1 已确定；此前“EXR 全线 rename only”现在仅适用于未定案的其他尺寸。
BV、成本、日期、派生值、实战仍待处理。下一步重审普通 Improve Medium Pulse，再展开 S/L。
详情与源码差异见 [决议归档 §7](OS_ENERGY_BALANCE_REVIEW_2026-12-24.md)。
