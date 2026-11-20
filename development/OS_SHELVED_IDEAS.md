# Outer Sphere — Shelved / Deferred Ideas

Design avenues parked out of the active development plan (`OS_TECHBASE_DEVELOPMENT_PLAN.md`) to keep it
lean. Nothing here is cancelled — these are recorded to revisit later.

---

## HVAC tier classification (from plan section 6.3, shelved 2026-06-13)
HVAC's tier label (Improve vs Enhanced vs Advance) is **deferred**. Resolve alongside plan section 6.2
(the Advance->Enhanced audit) and the HVAC stat finalization (plan section 2). HVAC is the
electrothermal-chemical AC; its heavy "range-over-weight" profile leans Advance, but its
arms-consolidation lore leans earlier — undecided.

---

## Mobility-enhancement line — myomer / AES / equivalents (from plan section 6.5, shelved 2026-06-13)
Recorded as a planned design avenue. Background: in BT, ground SPEED is engine-rating-bound (not
myomer-bound), so the OS mobility levers are NOT "faster baseline myomer" but: actuator-enhancement
(precision/agility), myomer overclock (burst speed at risk), and strength/heat myomer variants.
- **Canon reference points:** Myomer (electroactive artificial muscle, engine-powered), TSM
  (heat>=9 -> ~2x physical strength), MASC (overclocks myomer for burst run MP, lock-up risk),
  RISC Super-Cooled Myomer, and AES (Actuator Enhancement System — per-limb actuator boost; arm AES
  +physical-attack accuracy, leg AES needs ALL legs; incompatible with MASC / Targeting Computer /
  advanced myomers; `MiscType.createISAES`, TO:AUE p.91).
- **OS design avenue (TBD):** OS-flavored AES / safer-MASC / next-gen myomer (improving strength,
  cooling, reliability or agility — NOT breaking the engine-bound speed cap). Tier per plan section 0.2.
- Note: OS already has the MASC/Supercharger line (movement boosters) — extend from there.

---

## Scattered Plasma 预研 (parked 2026-11-17, originally Scattered Laser)

**Origin**: 2026-11-17 session (`§14 Laser Family Rework`) 讨论"散射激光"武器概念。结论: 散射概念
跟 BT 激光物理学不兼容 (canon 激光被描述为严格 collimated beam, "针锐光束"), 但跟 Plasma 武器的
"过热等离子团溅射"物理叙事非常契合。概念 pivot 为**散射 Plasma**, parked 作为未来 OS Plasma 批次的
预研素材。

### 核心 flavor / 机制草案

**灵感来源**: 高达 UC 世界观的"扩散式米加光束炮" - 一次开火覆盖扇形区域, 对群体目标同时造成伤害。

**BT 实现思路**: 单发 Plasma 武器 → 覆盖**锥形 3-6 hex** 内全部单位 (角度展开, 按射程扩散); damage
用 cluster table 分摊 (类似 HAG, 但按 angular spread 分配); heat application 只对主目标 full strength,
副目标减量。

### 两件候选武器

- **OS Scattered Plasma Rifle** (Advance tier):
  - 主目标 damage ~10 / heat +5
  - 锥形展开 60° / 覆盖 3-5 hex (`clusterTable` 分摊 damage)
  - 副目标 damage ~3-5 each / heat +2 each
  - Anti-drone-swarm / anti-infantry cluster
- **OS Scattered Plasma Cannon** (Advance tier, heavier):
  - 主目标 damage ~15 / heat +7
  - 锥形展开 90° / 覆盖 5-7 hex
  - 走 canon Plasma Cannon 的"随距离衰减"曲线

### 跟 §12 高能激光系的 doctrinal 协同

§12 的 Hyper Laser 定位是 **反 Ascended drone swarm 的单点狙击**(少数高价值目标)。
Scattered Plasma 将是 **反 Ascended drone swarm 的 area denial**(低价值目标群)。
两者 tactical complement, 强化"OS 对抗 drone swarm 的双向工具包"的叙事。

### 启动触发

等到 OS 决定启动 Plasma 武器批次时, 作为该批次的起始设计点。无明确时间表。

