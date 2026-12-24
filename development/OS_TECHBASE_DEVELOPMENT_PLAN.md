# Outer Sphere (OS) Tech Base — Development Plan

Branch: `au-0.50.12` (forks: custom-megamek / Custom-megameklab / custom-mekhq).
This document tracks planned and in-progress work for the custom **Outer Sphere (OS)** tech base.
It is a living planning doc — update it as items land.

---

## Contents

Quick index — jump to a section instead of scanning the whole file.

- **⭐⭐ TOP PRIORITY (2026-08-01) — Alpha Strike Formation Bonus → Total Warfare:** see the dedicated section directly below the Contents. **#2 priority = playtesting the new OS components** (see the Playtest priority queue). Improve C3 Point focus-fire (§9.6) is queued behind those.
- **Section 0 — Design philosophy**: tier ladder, BV methodology, TechRating, implementation mapping (durable reference).
- **Section 1 — Status snapshot**: what is implemented in code (some lines pending tier-revision).
- **Section 2 — OS HVAC**: **✅ REPURPOSED 2026-07-31 → long-barrel precision anti-armor AC** (calibers 10/12/14/16, dedicated `HVAC_OS` ammo, range-scaling to-hit bonus, BV 165/195/225/255).
- **Section 3 — Planned: superheavy unit-cap extensions** [active]: >100t vehicles / VTOL / fighters.
- **Section 4 — Dev focus: OS versions of canon special equipment** [active]: MiscType catalogue (priority A/B/C/E/G/I).
- **Section 5 — Open tuning / review items** [active].
- **Section 6 — Naming & tier-reclassification work items** [active]: §6.4 engine/structure/armor Advance→Enhanced rename **✅ DONE 2026-07-06**; subsections 6.3 & 6.5 shelved (see below).
- **Section 7 — Planned: BF & RF AC variants** [active]: being reclassified to **Inner Sphere** (not OS).
- **Section 8 — Electromagnetic Lance & kinetic apex**: Coil Augmented Railgun **✅ IMPLEMENTED**; Electromagnetic Lance (power-gated coilgun supergun) **✅ IMPLEMENTED 2026-07-31 — 6 munitions**; also holds the (now ✅ done) HVAC-repurpose & Heavy-missile-Ultra decisions.
- **Section 9 — OS Modular Electronics: BCS & CCS** [active/DESIGN]: two systems — **BCS** (Battle Computer System: info/command/EW, Tacticon B-2500 lineage, modular track + Advance specialized cores C-X280/Raven/G-X100) and **CCS** (Combat Computer System: single-mech fire control, C-2500 core + weapon-type modules + Composite). Dissolves canon AES⊥TC / AES⊥MASC / standalone-C3 into a modular ecosystem balanced by a two-core tonnage tax. **§9.6** adds a C3-network target-designator sub-family (Kestrel / Shrike / Lodestar).
- **OS missile munitions + range redesign (2026-07-31):** SRM/LRM/MRM special munitions **✅ done**; the SRM/MRM/LRM range-specialization triad (MRM medium -1 / LRM long -1) **✅ done**. Detail under "⭐ Development priority" below.
- **Section 11 — OS Actuator & Motive Systems (AES-I & AMS-I)** [design, not coded]: Improve-tier AMS-I (vehicle, −2 motive-crit, lighter) + a reconceived Mek-only AES-I (mobility/handling: −1 to-hit when run/jump, offsets Hardened/Modular Armor MP penalties; no TC/BCS/CCS/MASC exclusion).
- **Section 12 — 集束激光系 + 高能激光系 modular architecture** [design 2026-11-08, refined 2026-11-13, §12.6-12.8 resolved 2026-11-17, not coded]: splits the former "异种集束激光系" into two independent tech lines. Base Binary/Trinary (Resonance stripped) + 3 optional modules (RM / LEM / LEC, all 2t/2c, RM ⊥ LEM). **HPER Laser repositioned as 3-variant Experimental anti-Ascended coordination weapon** (ER base / EXR extended-range / Heavy close-punch, lineage changed from "naval micro-ization" to "Binary + Heavy hybrid"), each with mandatory HSM + C-2500 components, and **BCS network-activated precision** (not inherent; ER −1 all brackets / EXR Long −1 Ext −2 / Heavy Short −2 Med −1). ER Binary/Trinary deleted; Hyper PPC deferred to a separate "Heavy PPC super-heavy evolution" batch. Supersedes 2026-11-07 PLM/ACJ designs (both superseded/废弃). §12.6 resolves 4 implementation questions (Artemis / PPC Capacitor precedent); §12.7 lists 7 implementation touchpoints.
- **Section 13 — MML Validation UI enhancement** [design 2026-11-17, not coded]: extend the current single "unit invalid" label into **per-Critical-Slot red highlighting + tooltip** for illegal components. Phase A is a **P0 prerequisite for §12 playtesting** (all linking-dependent OS components would otherwise fail silently). Phase B adds MechWarrior-style weapon subcolor (Energy/Ballistic/Missile/Physical); Phase C (right-click repair) deferred.
- **Section 14 — Laser Family Rework** [design 2026-11-17, not coded]: 6-block overhaul of OS lasers. (a) Heavy/Heavy Pulse 两族分化,Heavy Pulse 加 UAC-style 双发;(b) ER Pulse / EXR Pulse 严格对标 Clan Pulse / Clan ER Pulse 射程;(c) **Enhanced ER 系列 rename 为 EXR + 定位重设** (高伤+高射+低热+大吨位大 crit+Gauss-式殉爆; 2026-11-17 修订: 原 "新加 EXR 家族" 方案废弃);(d) VSP 单件 Enhanced + 新模组 VSPFMC(BCS+CCS gated);(e) Scattered 激光 ⇒ 弃置转 Plasma 预研(见 `OS_SHELVED_IDEAS.md`);(f) BV 乘数 Heavy Pulse 双发 ×1.30 对齐 UAC。**完整草案见 `OS_LASER_REWORK_DRAFT.md`**,落实后快照见 `OS_WEAPONS_POST_REWORK_SNAPSHOT.md`。
- **Section 15 — Introductory 武器 Obsolete 批次** [design 2026-11-17, not coded]: 内战前(2786 前)量产的 IS 武器全部归 SL=INTRO + extinct=2885。现有 10 件 + 新建 12 件(Flamer / Pulse 3 / LRM 4 / SRM 3 / Narc / Artemis IV) = **22 件 Intro 清单**。Plasma Cannon 移出 Intro 升 Improve。Intro→Improve 15 年 gap(2885-2900)保留作叙事性紧张期。
- **Section 16 — OS Heat Management & Modular Subsystem 设计原则** [design 2026-11-17 (四续), lore-only 归档, no code]: 建立 OS fork 的**散热体系 + modular 件生态 + 跟 Clan 的 technology ceiling 关系** 三大原则。核心内容:(a) §16.1 **Modular Ecosystem Design Principles** — OS modular 件必须服务 DHS 不替代的功能,micro-DHS (武器专用散热模组) 因被 standard DHS strictly dominate 而被工程学 NPV 判定为 "不该做";(b) §16.2 **THS/QHS 定位 + OS Chassis Universal Coolant Adapter** — THS/QHS 保持可外挂 + engine integrated 双重身份,用 "OS chassis 一贯模块化 ethos" 作为 lore 叙事兜住 canon "单一 HS 类型" convention 的突破;(c) §16.3 **OS vs Clan Technology Ceiling 关系** — 分 tier 突破原则,Standard/Improve 守 Clan ceiling,Enhanced/Experimental 可 selective 突破(走 canon Experimental tier + lore gate pattern);(d) §16.4 **开发工作流原则** — Rule-first vs Lore-first 分件处理,现有件按 canon positioning 选对应 pattern;(e) §16.5 **搁置项记录** — Dual Coolant Bus / ER 家族 modular 深入讨论 / Improve ER Small-Medium heat 校订。**配套修订**: Improve ER Large 中间档数值 10/10 → **9/12/8-16-24-32/4t/2c/~195 BV**(对齐 Clan heat 12 ceiling,签名 "推射程+轻量化+crit-light")。

Shelved ideas are parked in **[OS_SHELVED_IDEAS.md](OS_SHELVED_IDEAS.md)**. Splitting this plan into
per-topic files (weapons / units / equipment) is **deferred** until it grows further.

## ⭐⭐ TOP PRIORITY — Alpha Strike Formation Bonus → Total Warfare (added 2026-08-01)

**Goal:** bring Alpha Strike's *Formation Bonus* into the TW (classic) engine — a **force** whose composition
matches a formation type (Battle / Assault / Striker-Cavalry / Fire / Recon / Pursuit / Command / …) grants its
member units a standing bonus for the battle.

**How AS does it (for reference):** in the AS Companion you organize units into a formation (lance/star), and if
its composition (unit count + **unit roles**, sometimes size/movement) matches a formation type, the whole
formation gains a **Formation Bonus** — mostly delivered as free **SPAs** granted to members, plus a few flat
effects (e.g. Recon/Command → initiative; Fire → long-range/indirect help). *(Exact AS Companion values must be
transcribed when we spec the table — do not guess them.)*

**Feasibility in this engine: HIGH — most infrastructure already exists; only the formation ruleset is missing.**
- **Unit roles ✓:** `UnitRole` (`common/units/UnitRole.java`) already carries the AS role set — AMBUSHER, BRAWLER,
  JUGGERNAUT, MISSILE_BOAT, SCOUT, SKIRMISHER, SNIPER, STRIKER (+ aero). `Entity.getRole()` exposes it. AS
  formation qualification keys off exactly these roles.
- **Force grouping ✓:** `common/force/Force` + `Forces`; `Entity.getForceId()`. A "formation" = a **Force**
  (lance level), NOT a Team. Enumerate members via `Force.getEntities()` → `game.getInGameObjects(...)`.
- **Bonus hooks ✓:** initiative via `InitiativeBonusBreakdown` (add a `formation` component, mirroring the `bcs`
  one); to-hit via `ComputeAttackerToHitMods` / `ComputeToHit`; per-round / per-team effects via the phase-prep
  managers.
- **Gap ✗:** there is **no** Formation-type / Formation-Bonus logic yet (the repo's Alpha Strike code is
  stat-conversion + card tooling, not a TW ruleset) — must be built from scratch.

**Conceptual challenge (AS abstract → TW granular):** AS bonuses are balanced for AS's coarse scale; some port
1:1 (initiative, free SPAs — TW already has the SPA system), but others (range/damage-band effects) need a
TW-native re-expression. Expect a *curated* subset + re-tuning, not a blind copy.

**Design questions to settle before coding:**
1. **Which formation types + exact bonuses** to include (transcribe AS Companion; decide SPA-grant vs flat-mod per bonus).
2. **Detection granularity/timing:** per-Force, evaluated at game start (re-check on unit loss?); composition
   rules (count, role mix, weight/movement) per type.
3. **Bonus scope + interaction:** initiative only, or also to-hit / movement / morale? How it stacks with the OS
   BCS/C3 network bonuses and the §9.3/§9.6 network-coordination cap.
4. **Canon vs AU:** gate behind a **game option** so vanilla TW is unchanged by default (recommended).

**Proposed phasing:** (P1) `Formation`/`FormationType` model + per-Force detection from `UnitRole`; (P2)
initiative-bonus formations first (simplest hook — `InitiativeBonusBreakdown`); (P3) to-hit / movement formations;
(P4) lobby UI showing a Force's detected formation + bonus; (P5) game-option gate + docs.

**Status:** ⏳ **ANALYSIS DONE (2026-08-01); SOURCE DATA TRANSCRIBED (2026-08-01)** — the full AS Commander's
Edition formation list + Formation Bonuses (pp. 116–123) and every referenced SPA/SCA effect (pp. 92–103) are now
transcribed in `development/FORMATION_BONUS_REFERENCE.md`. That doc also records: (a) the extra MekBay formations
(Berserker/Close, Rifle, Hunter, …) are canon from **Campaign Operations**, already implemented (composition only,
no bonus) in `megamek/client/ratgenerator/FormationType.java`, reusable for the eligibility layer; (b) which
formations have CE bonuses vs which need AS Companion. **Scope decided (2026-08-01, two tiers):** Tier 1 (coding
started) = the non-CamOps AS CE Formation Bonuses; Tier 2 (next) = the CamOps-only formations (Berserker/Close, …),
whose bonuses need AS Companion or custom design. **Implementation approach (reference doc §6):** grant the
equivalent *existing* TW pilot option (`Crew.getOptions()`) to a qualifying Force's members, gated by a new game
option — most AS SPAs (Sniper, Oblique Attacker, Weapon Specialist, Blood Stalker, Multi-Tasker, Tactical Genius,
Forward Observer, Maneuvering Ace, Edge) already exist and are honored by the TW rules engine.

---

## ⭐ Playtest priority queue — #2 DEV PRIORITY (2026-07-31, reprioritized 2026-08-01)

**This entire queue is the #2 development priority, immediately below the Formation Bonus port above** — every OS
component shipped so far compiles and passes the equipment-init unit tests **only**; none has had an in-game
playtest. Testing priority order (newest OS components first, per the 2026-08-01 reprioritization):

1. **P1 — OS missile redesign + special munitions (this session) — UNTESTED.** The SRM/MRM/LRM range-
   specialization triad (MRM medium −1 / LRM long −1) and the full SRM/LRM/MRM special-munition catalogue.
   Check: the bracket −1s fire in the right range brackets; MRM special-munition effects resolve; the new BVs feel right.
2. **P2 — Kestrel / Shrike / Lodestar network designators (§9.6) — UNTESTED.** Kestrel network −1 (LOS + Lodestar-
   beacon paths), Shrike −1/−3 crit, Lodestar beacon attach + LRM indirect-fire enable, and the non-stacking
   network-coordination cap (only the deepest of Kestrel/Shrike/B-2500 applies; a CCS module −1 still stacks to −2).
   Verify the effects vanish off-network / off-beacon / under ECM.
3. **P3 — BCS/CCS modular electronics (§9).** The larger prior initiative; §9.5 lists its still-UNTESTED
   mechanics (Demon debuff, the network-cap raise, the Advance cores, …).
4. **P4 — Earlier weapon equipment — UNTESTED.**
   - **HVAC precision repurpose (§2)** — the range-scaling to-hit bonus (0 / −1 / −1 / −2) and the new
     10/12/14/16 calibers / `HVAC_OS` ammo.
   - **Ultra Heavy LRM/SRM (§8)** — Single/Ultra mode switching, the 2-volley resolution + heat doubling,
     and the natural-2 double-tap jam.
   - **Electromagnetic Lance (§8)** — the per-munition power-gate (range + damage switching), inherent AP
     on the full-power rounds, and Precision's −2 vs target movement.

---

## ⭐ Development priority (added 2026-07-31)

### OS missile special munitions — SRM ✅ / LRM ✅ / MRM ✅
The OS missile line (LRM / SRM / MML / Streak / ER-LRM / Heavy families — ammo in `AmmoType.java`,
`createOS*Ammo`) shipped **STANDARD ammo only**; this initiative brings it up to the canon missile-munition
catalogue with OS-native variants. Method: define `OS_*_MUNITION_MUTATOR`s (canon `Munitions.M_*` + weight
ratio, OS Standard tier 2805/2820/2840, rating E, `Faction.LEGION`) and apply them via `createMunitions`.
Because MegaMek's munition mechanics are driven by the `Munitions` enum + generic handlers (which only check
`munitionType.contains(M_*)`, tech-base-agnostic), the OS variants reuse canon mechanics with **no handler
work**.
- **SRM — ✅ DONE (2026-07-31):** full canon set (Inferno, Fragmentation, Smoke, Tandem-Charge, Narc-capable,
  Heat-Seeking, Listen-Kill, Mine-Clearance, Anti-TSM, Dead-Fire, ARAD, Acid) on SRM 2/4/6 + MML-SRM. Artemis
  is applied by the separate OS Artemis block. Streak / Heavy-SRM excluded; Torpedo (naval) deferred.
- **LRM — ✅ DONE (2026-07-31):** full canon set — Follow-the-Leader, Semi-Guided, Swarm, Swarm-I, the
  Thunder/FASCAM family (Thunder / -Active / -Augmented / -Vibrabomb / -Inferno), plus the shared Fragmentation,
  Smoke, Narc, Heat-Seeking, Listen-Kill, Mine-Clearance, Anti-TSM, Dead-Fire, ARAD — on LRM 5/10/15/20/30 +
  MML-LRM. Artemis applied separately. **Incendiary LRM deferred** (canon builds it as separate ammo via
  `createIncendiaryVariants`, not a mutator); Tandem-Charge / Acid are SRM-only in canon; ER-LRM / MRM excluded.
- **MRM — ✅ DONE (2026-07-31):** OS-original subset (canon MRM has none): Fragmentation, Smoke, Narc-capable,
  Heat-Seeking, Listen-Kill, Anti-TSM, Mine-Clearance, Dead-Fire on Improve MRM 10/20/30/40 (Streak MRM
  excluded). Because the plain `MRMHandler` doesn't branch on munition, effect dispatch is wired via the new
  `OSMRMWeapon` base (reuses the LRM cluster-missile handlers). Thunder/FASCAM stays LRM-only.

Tiering: all at OS Standard for now; the user may later promote select munitions to Advance. **UNTESTED
in-game** — compiles + equipment-init / AmmoType tests pass.

### OS missile range specialization — SRM / MRM / LRM triad (redesign, 2026-07-31)
Reworks the three cluster-missile families into a short / medium / long specialization triad (OS §0 "reject
do-everything"): SRM = short brawler, MRM = medium specialist, LRM = long-range bombardment. Range brackets are
data-only field changes; the bracket-conditional to-hit bonuses are wired in `ComputeToHit` (mirroring the HVAC
range-scaling block), gated on new flags `F_OS_LRM_LONG_SPEC` / `F_OS_MRM_MEDIUM_SPEC`.

| Family | min | short | medium | long | ext | signature |
|---|---|---|---|---|---|---|
| SRM (unchanged) | 0 | 3 | 6 | 9 | 12 | dmg 2/missile, short brawler |
| MRM (core) | 0 | 3 | 13 | 16 | 20 | **-1 to-hit in the huge medium bracket** (Diana III FCS stacks a further -1); canon +1 penalty removed |
| LRM (core) | 6 / 0 | 7 | 14 | 24 | 30 | **-1 to-hit in the long bracket**, indirect-fire bombardment |

**Variant positioning (where the LRM sub-families sit in the new triad):**
- **Core LRM (Heavy / Improve / Enhanced):** the only family with 7/14/24 + long -1 (`F_OS_LRM_LONG_SPEC`). **BV +15%.**
- **Streak LRM (+ Improve Streak):** precision no-waste long — adopts the new 7/14/24 range, keeps lock-on, **no
  long -1** (its edge is guaranteed hits, not the accuracy bonus). **BV +5%.**
- **ER-LRM:** the extreme-reach axis (12/22/38, Artemis) — unchanged; trades the long -1 for raw distance.
- **Extended Streak LRM:** apex reach + lock-on (12/22/38) — unchanged.
- **Dragon Piercer:** a Thunderbolt single-warhead AP strike — orthogonal to the cluster triad, unchanged (no
  bracket -1, no range change).
- **MML (LRM mode):** the generalist — stays baseline canon 7/14/21, **no** long -1 (flexibility is its tradeoff;
  specialization is not rewarded). This also sidesteps the dual-mode gating complexity.
- **Core MRM (Improve 10/20/30/40):** the medium specialist (`F_OS_MRM_MEDIUM_SPEC`); **BV held**. **Streak MRM**
  adopts the new 3/13/16 ranges, no medium -1, BV held.

**BV scheme applied:** value = damage + range + accuracy (OS methodology). Core LRM +15% (long +3 reach + long
-1): Improve 5/10/15/20 = 52/104/156/208; Enhanced = 59/117/177/236; Heavy 10/20/30 = 155/316/472. Streak LRM
+5% (range only): 5/10/15/20 = 91/182/273/363. MRM held (medium -1 + huge bracket ≈ the old flat -1).

**Implementation:** `WeaponTypeFlag.F_OS_LRM_LONG_SPEC` / `F_OS_MRM_MEDIUM_SPEC` (+ WeaponType bare aliases);
`ComputeToHit` bracket blocks; new `OSMRMWeapon` base (medium-spec accuracy baseline + special-munition
dispatch). Compiles; equipment-init / AmmoType tests pass. **UNTESTED in-game** (to playtest: verify the long/
medium -1 fire in the right brackets, MRM special-munition effects resolve, and the new BVs feel right).

---

## 0. Design philosophy (applies to all new OS gear)

OS is a **premium** tech base: higher damage / lighter / longer range than IS, at higher BV & cost.

### 0.1 Core engineering value — maintainability & modularity first
OS weapon engineering prizes per-weapon **maintainability (整备性)** and **modularity** ABOVE raw
performance. This is a deliberate cultural choice and the main reason OS tech advances **slower than
the Clans** (the Clans sacrifice serviceability for performance; OS refuses to until the Advance /
Experimental tiers). Because serviceability/modularity is built into every OS weapon, OS **rejects
"do-everything / integrated" weapons**: combining functions (e.g. an Ultra+LB-X+HVAC platform) costs
extra weight + crit slots and forfeits the family's low-weight/low-crit advantage to buy a flexibility
the modular line ALREADY provides — 本末倒置. Specialized, modular, serviceable weapons are preferred
over multi-role monoliths.

### 0.2 Design-tier ladder (a weapon family may exist at several tiers)
1. **Standard** — OS's first / baseline implementation of a technology (an attempt or preliminary
   result). Naming: no prefix ("AC/10", "ER PPC").
2. **Improve** — refines Standard: raises maintainability & modularity AND appropriately **reduces
   weight & crit**, at comparable performance. Naming: "Improve X".
3. **Enhanced** *(NEW tier — not yet in code)* — refines Improve, in ONE of two directions:
   (a) further reduce weight & crit at Improve performance; OR (b) keep Improve's weight/crit + high
   maintainability and push raw **performance** as high as possible. Naming: "Enhanced X".
4. **Advance** — OS's most cutting-edge, most radical, most **Clan-like** design: abandons the
   maintainability + weight/crit discipline to **maximize performance**, but still reaches
   **mass production**. Naming: "Advance X".
5. **Experimental** — OS's most radical tier: more radical than Advance; routinely abandons OS's
   traditional **safety AND maintainability**; ignores weight/crit entirely. **Dating rule (revised
   2026-07-06):** Experimental gear is usable from **~3050** (`3045/3050/3055`) by default — it is NOT
   auto-locked to the post-war era. Only items **explicitly designated as reverse-engineered Ascended
   tech** are locked to **3140+**; everything else in this tier is indigenous. Naming: TBD.

### 0.3 Implementation mapping (tentative — reconcile before mass edits)
- Rating/level (tentative): Standard E/Standard · Improve E/Standard · Enhanced E–F/Standard–Advanced
  · Advance F/Advanced · Experimental F–G/Experimental.
- **Naming collision warning:** the DESIGN-tier "Experimental" ≠ the code field
  `SimpleTechLevel.EXPERIMENTAL`. Keep the two concepts distinct in code/docs.
- Tier timeline — concrete `ISAdvancement(prototype/production/common)` triplets (APPLIED to all OS
  weapons 2026-07-06): Standard `2805/2820/2840` · Improve `2900/2930/2960` · Enhanced `3000/3025/3050`
  *(CONFIRMED — RoOS early-unification era; no weapons tagged Enhanced yet)* · Advance `3060/3070/3080` ·
  Experimental `3045/3050/3055` (indigenous, usable from ~3050). **Ascended reverse-engineered** gear is
  a separately-flagged exception dated **3140+ / 3180–3195**. (Fragmentation slowed Standard→Improve;
  OSR unification ~3000–3059 accelerated Enhanced→Advance — the "unification dividend".)
- **HVAC's tier — SHELVED** (decision deferred 2026-06-13). HVAC is the electrothermal-chemical AC
  (mag-rail + chemical boost + LB-X-style elongated barrel for maximum muzzle velocity); it is heavy
  (11t/7crit) and performance-pushing, yet its lore is an OSR-unification-era arms-consolidation bridge.
  Tier label (Improve vs Enhanced vs Advance) is parked — see §6.3.
- **Re-dating — DONE (2026-07-06):** all 218 dated OS weapons were re-dated onto the triplets above,
  classified by name token (Improve/Advance/Hyper) with a `SimpleTechLevel` fallback for untokened
  weapons. Counts at re-dating: Standard 65 · Improve 67 · Advance 71 · Experimental 15.
- **Advance→Enhanced weapon reclassification — DONE (2026-07-06):** all 20 `OSAdvance*`-named weapons
  renamed `OSEnhanced*` ("Enhanced X"), re-dated to Enhanced `3000/3025/3050`, EXPERIMENTAL-static ones
  dropped to ADVANCED; old internal/display names kept as `addLookupName` for save-compat. Engine &
  structure Advance→Enhanced is still pending (see §6.4).

OS gear lives in `outerSphere` subpackages (e.g. `weapons/autoCannons/outerSphere`) or `OS_*` constants.

**Build/run reminder:** after editing an enum (e.g. `TechBase`) or engine, the running JVM never
hot-reloads jars — do a full clean rebuild + restart: `cd megameklab && .\gradlew.bat clean run`.

---

## 1. Status snapshot (implemented in code; several lines now PENDING tier-revision)

- **Faction:** Republic of the Outer Sphere (`RoOS`). — stable
- **Engines:** full OS lineup (Standard/Improve/Advance × Fusion/Light/XL/XXL/Compact + superheavy)
  is in code; the old "Advance" engines were **renamed → Enhanced (✅ 2026-07-06, §6.4)**. Still ⏳PENDING:
  designing the new **Advance / Experimental** engine tiers (see §6.4).
- **Weapons (~224 files under `weapons/**/outerSphere`):** energy (lasers, PPCs incl. rotary/hyper,
  plasma, flamers), kinetics (autocannons, gauss, MGs), full missile line (+3 FCS: Diana III, Orion V)
  are in code — **but DESIGN STATUS is now ⏳TBD/PENDING for energy, kinetic AND missile families:** the
  **Advance** tier must be (re)designed under §0.2, and many "Advance"-named weapons reclassified →
  **Enhanced** (§6.2). Treat these families as under revision, not finished.
- **Armor / structure:** OS structure + damage-reduction armor BV multipliers wired — **but the
  structure "Advance" line was **renamed → Enhanced (✅ 2026-07-06, §6.4)**; new Advance/Experimental structure redesign still ⏳PENDING (§6.4).**
- **Movement boosters:** OS MASC / Supercharger line (per-equipment failure mechanics). — stable
- **Tech rating G** added to `enums/TechRating.java`, wired into MekHQ maintenance & parts cost. — stable

---

## 2. OS HVAC (High-Velocity Autocannon) — REPURPOSED to a precision anti-armor AC (2026-07-31)

> **REPURPOSED 2026-07-31 — was an explosive-gamble aero AC, now a long-barrel precision anti-armor AC.**
> The single-slug OS HVAC no longer competes with LB-X on an explosive/aero-gamble axis; it is now a high-BV
> **precision** piece whose long, high-velocity barrel walks concentrated slugs onto distant targets.
> - **Calibers re-based `12/14/16/18` → `{10,12,14,16}`** (dropped 18, added 10 — cuts family tonnage/crit).
>   Old `OSImprove/EnhancedHVAC18` deleted; old display names kept as `addLookupName` on the survivors.
> - **Signature — range-scaling to-hit bonus** (in `ComputeToHit`, gated on `OSHVACWeapon`): short **0**,
>   medium **−1**, long **−1**, extreme **−2**. A milder, longer-reaching cousin of the Burst-Fire gradient;
>   priced into a high BV (unlike BF's BV-neutral −1). Tuned down from a first draft of med −2 / long −3.
> - **Stats (Improve / Enhanced share BV per the ratified policy):** dmg = caliber; ranges /10 8/16/24/32 ·
>   /12 7/14/21/28 · /14 7/13/20/27 · /16 6/12/19/26; **Improve** t/crit/heat 10/6/3 · 11/7/4 · 12/8/5 · 13/8/6;
>   **Enhanced** −2t/−2crit/−1heat (8/4/2 · 9/5/3 · 10/6/4 · 11/6/5); **BV 165/195/225/255**; aero AV = dmg,
>   maxRange = EXT; single-slug, non-explosive (`explosive=false`, plain `ACWeaponHandler`).
> - **Ammo — dedicated `HVAC_OS` enum (idx 139)**, NOT canon `HYPER_VELOCITY` (avoids the caliber-10 cross-load
>   with canon HVAC/10). Low ammo/ton **7/6/5/4** (mech-level tax); intro 2900 covers both tiers.
> - Migrated the tracked design `os-designs/Atlas AS7-OS_T HVAC.mtf` off the deleted HVAC/18 → HVAC/16
>   (tonnage/crit-neutral swap). Compiles; equipment tests pass; **not yet playtested**. BV is the main tuning knob.

> **NOTE:** the *Design decision / Concept / DRAFT stats / Tech fields / Implementation notes* below are the
> **pre-repurpose historical record** (the explosive-gamble era) — kept for rationale, superseded by the above.

### Design decision
- OS HVAC is rooted in **OS Improve AC + Improve LB-X** (NOT IS HVAC).
- **Only heavy calibers 12 / 14 / 16 / 18.** OS will **NOT** make a base-tier HVAC 2/5/10. Reasons:
  1. **Tier inversion** — "base" sits below "Improve"; deriving a base weapon from Improve LB-X is
     backwards. A base HVAC would root in base AC/LB-X instead.
  2. **Redundancy** — 2/5/10 is already saturated in OS (base AC, Improve AC, Assault AC, Ultra ×3
     tiers, LB-X ×3 tiers, Rotary). A base HVAC there adds no unique value.
  3. **HVAC's value only pays off at heavy calibers** — long reach + aero AV + ammo-explosion gamble
     matter when throwing a big single slug far. OS introduces HVAC purely to fill the heavy
     long-range niche, not to mirror IS's catalog.

### Concept
Improve-AC mechanism (single slug, `explosionDamage = damage`) + LB-X-class range pushed further,
traded against **high heat**. Aerospace-capable (`AV = damage` all brackets, `maxRange = EXT`).
Premium = light + high BV/cost.

### DRAFT stats (NOT final — pending fine-tuning)

| Model            | heat | dmg | short/med/long/ext | tons | crits | BV  | cost  | AV  | maxRange | explDmg |
|------------------|:----:|:---:|:------------------:|:----:|:-----:|:---:|:-----:|:---:|:--------:|:-------:|
| Improve HVAC/12  |  5   | 12  |   7/14/21/28       |  11  |   7   | 195 | 420k  | 12  |   EXT    |   12    |
| Improve HVAC/14  |  6   | 14  |   6/13/20/26       |  12  |   8   | 230 | 480k  | 14  |   EXT    |   14    |
| Improve HVAC/16  |  8   | 16  |   6/12/19/25       |  13  |   8   | 265 | 540k  | 16  |   EXT    |   16    |
| Improve HVAC/18  |  9   | 18  |   5/11/18/24       |  14  |   9   | 300 | 600k  | 18  |   EXT    |   18    |

Reference baselines (OS Improve, from code):
Improve AC/10 heat2 dmg10 5/10/15/20 10t 6c BV123 240k · Improve AC/20 heat6 dmg20 4/8/12/16 12t 9c BV237 360k ·
Improve LB10-X heat2 dmg10 6/12/18/24 10t 5c BV148 520k · Improve LB20-X heat5 dmg20 5/10/15/20 12t 8c BV296 780k.

### Tech fields (mirror OS Improve siblings)
`TechBase.OUTER_SPHERE`, rating **E**, availability `X/X/F/E`, `ISAdvancement(3128, 3133, 3138)`,
`Faction.LEGION`, `SimpleTechLevel.STANDARD`.

### Implementation notes
- Extend `weapons/autoCannons/HVACWeapon` (inherits HVAC jam/rapid-fire handler + BattleForce override).
- New ammo `AmmoType.AmmoTypeEnum.AC_HVAC_OS` (explodes) recommended over reusing `AC_IMP_OS`
  (avoids semantically sharing magazines with Improve AC).
- Package: `weapons/autoCannons/outerSphere/OSImproveHVAC{12,14,16,18}.java`.
- Naming: `name = "Improve HVAC/12"`, sortingName pattern `"AC OS 3 HVAC 2 Imp 12"`.

---

## 3. Planned: superheavy unit-cap extensions (>100t units)

These all mirror the existing OS BattleMek approach
(`megameklab` `BMChassisView.refreshTonnage` + `Mek.getOSSuperheavyChassisTechAdvancement()`),
which OS-gates the cap and adds an OS superheavy TechAdvancement so a pure-OS unit isn't flagged mixed.

| Target | Current cap & where | Plan |
|---|---|---|
| **OS superheavy ground vehicles** | `verifier/TestTank.maxTonnage(mode, superheavy)` — tracked 100/200, hover 50/100, VTOL 30/60, wheeled 80/160; reads ONLY mode + superheavy flag, no tech-base check. UI: `megameklab` `combatVehicle/CVChassisView.refreshTonnage`. | Add an OS superheavy vehicle TechAdvancement on `Tank`; OS-gate the cap in `CVChassisView`; possibly raise the `maxTonnage` ceiling for OS. |
| **Igor superheavy VTOL** (apocryphal MW5, ~51t cargo VTOL) | VTOL cap 30/60t — 51t already fits the 60t superheavy-VTOL bracket. | Build on the OS superheavy-vehicle work above; prefer an OS-flavored superheavy VTOL for tech-base consistency. |
| **OS superheavy aerospace fighters (>100t)** | `verifier/TestAero.getMaxTonnage(aero, faction)` returns 50 (conv) / 100 (aero), no tech-base logic. UI: `megameklab` `fighterAero/ASChassisView.refreshTonnage` (`max = conventional ? 50 : 100`), spinner hard-init `(20,5,100,5)`. Fighters have NO vanilla "superheavy" doubling — 100t is a hard ceiling. | OS-gate the cap in `ASChassisView` + raise the ceiling in `TestAero.getMaxTonnage` for OS, with an OS fighter TechAdvancement to avoid mixed-tech flagging. Note BT lore: >100t flying craft are Small Craft / DropShips (`largeAero`), not fighters — this is a deliberate OS rules-breaking extension (same nature as the OS 200t Mek). |

---

## 4. Development focus: OS versions of canon special equipment (MiscType)

Source of truth: `megamek/src/megamek/common/equipment/MiscType.java` (394 misc items) +
`equipment/enums/MiscTypeFlag.java`. The full Mek/combat-vehicle special-equipment catalogue below is
the reference pool for building **OS-flavored versions** (apply the base/Improve/Advance tiering + the
premium philosophy in §0).

> Note: AMS, TAG, Narc, M-Pod/B-Pod are rules-"weapons" (WeaponType), and Coolant Pod is ammo — not in
> MiscType. Listed here for completeness but tracked separately if OS versions are wanted.

### PRIORITY categories for upcoming development: **A, B, C, E, G, I**

**A. Electronics / EW / Sensors  ⭐PRIORITY**
Guardian ECM (IS/CL), Angel ECM, Beagle Active Probe (+proto), Clan/Light Active Probe, Bloodhound
Probe, Watchdog CEWS, Nova CEWS, IS EW Equipment, Improved Sensors.

**B. Fire Control / Targeting / C3  ⭐PRIORITY**
Targeting Computer (IS/CL), Artemis IV/V (+proto, OS), Apollo MRM FCS, PPC Capacitor, C3 Slave /
Emergency Master / Boosted (C3SBS), C3i, Naval C3, Diana III / Orion V (OS), Basic/Advanced Fire
Control, Command Console / Tank Command Console / Collapsible Command Module.

**C. Movement / Mobility  ⭐PRIORITY**
MASC, Supercharger (OS line exists), Jump Jet / Improved / Extended (+proto), Jump Booster /
Mechanical Jump Booster, Partial Wing (IS/CL), UMU, Tracks, Vehicular Jump Jet, VTOL Jet Booster,
TSM / Industrial TSM / proto, RISC Super-Cooled Myomer.

**D. Heat Management** (OS heat sinks already done; lower priority)
Single / Double (IS/CL +proto) / Compact / Laser / Radical Heat Sink, Laser Insulator,
RISC Emergency Coolant System.

**E. Defensive / Survivability  ⭐PRIORITY**
CASE / CASE II / proto / OS CASE, Modular Armor, Heavy Armor, Blue Shield Particle Field Damper,
Null / Void Signature System, Chameleon Light Polarization Shield, HarJel / II / III, Armored Motive
System, AP Pod, Chaff Pod, Spikes, RamPlate, Booby Trap, Ejection Seat / Escape Pod,
Neural Interface / DNI Cockpit.

**F. Internal Structure** (OS structure line largely done; lower priority)
Endo Steel / Endo-Composite / Composite / Reinforced / Industrial (+ OS structure line).

**G. Physical Weapons / Melee / Manipulators  ⭐PRIORITY**
Hatchet, Sword, Mace, Lance, Retractable Blade, Vibroblade S/M/L, Chain Whip, Flail, Claw, Talons,
Clubs; industrial-as-melee tools (Chainsaw, Backhoe, Dual Saw, Rock Cutter, Spot Welder, Mining Drill,
Buzzsaw, Pile Driver, Wrecking Ball, Salvage Arm, Lift Hoist); Shields S/M/L, AES, Manipulator.

**H. Industrial / Utility** (lowest priority)
Cargo/containers, lift/hitch/trailer/dumpers, bulldozer, bridge layers, sprayers, MASH, field kitchen,
mobile field base, mobile/ground HPG, searchlights, imagers, comms gear, mine/sensor dispensers,
batteries, fuel tanks, drone/SDS systems.

**I. Vehicle Chassis Mods  ⭐PRIORITY**
Amphibious (full/limited), Environmental Sealing, Off-Road, Dune Buggy, Flotation Hull, Hydrofoil,
Submersible, STOL/VSTOL, Convertible, Monocycle/Bicycle, Snowmobile, Ultra-Light, Prop, Omni Chassis,
Tractor/Trailer, Armored/Heavy Chassis, Turrets (Head/Quad/Shoulder/Sponson/Pintle), Mast Mount.

---

## 5. Open tuning / review items

- **✅ FIX LANDED 2026-08-29 (unplaytested) — was a blocking bug: OS armors lost their type on MTF save+load, so
  every type-based armor effect silently failed.** Symptom (in-game, after a clean rebuild): Hardened Heavy
  Ferro-Lamellor shows **no** damage reduction at all — no Hardened halving, no Ferro-Lamellor −20%, and the new
  yellow report `1275` never fires. **Root cause:** the MTF round-trip keys off the armor's **display name**,
  which is *not* a lookup key.
  - **Save:** `EquipmentType.getArmorTypeName(type)` (EquipmentType L935) → `ArmorType.of(type).getName()` → the
    display name, e.g. `"Hardened Heavy Ferro-Lamellor (OS)"`, written as the MTF `Armor:<name>(<techlevel>)` line.
  - **Load:** `MtfFile` (L419-422) strips only the trailing tech paren → `"Hardened Heavy Ferro-Lamellor (OS)"` →
    `Entity.setArmorType(String)` (L11723) → `EquipmentType.get("Hardened Heavy Ferro-Lamellor (OS)")`.
  - `EquipmentType.get` resolves **only internalName / lookup names, NOT the display `name`** (see its javadoc at
    EquipmentType L847; `addLookupName` L842-844; `get` L856-861). OS armors register internalName `"OS <X>"` +
    "Legion …" lookups but **never the display `"<X> (OS)"`** → `get(displayName)` returns **null** →
    `setArmorType(T_ARMOR_UNKNOWN)`.
  - Net: at runtime `getArmorType(loc)` is `T_ARMOR_UNKNOWN` (not 66/67/68), so `TWDamageManager.updateArmorTypeMap`
    never flags hardened/ferroLamellor and no reduction/report runs. **Affects ALL OS armors on save/load; only
    *visible* for reduction armors (Ferro-Lamellor / Reactive / Hardened / …).** HHFL is just the first
    reduction-carrying OS armor that got combat-tested.
  - **Fix (LANDED):** one central change in `ArmorType.addArmorType` — for OS-tech-base armors, also
    `at.addLookupName(at.getName())` so the display name `"<X> (OS)"` becomes an `EquipmentType.get` key. Covers
    all current + future OS armors in one spot; `:megamek:compileJava` + `*EquipmentType*`/`*ArmorType*` tests pass.
    **Still needs an in-game verify:** build a Hardened-Heavy-Ferro-Lamellor mek → save → reload → confirm
    `getArmorType(0)` is the OS type and the Hardened/Ferro-Lamellor reductions + report `1275` now fire.
  - **BLK** (`BLKFile` L463/912 stores the numeric `getArmorType()` per location) should already round-trip, but
    verify. With the round-trip fixed, the earlier Ferro-Lamellor stacking + report `1275` now take effect.
    (Independent: the megameklab head-armor >9 fix is unaffected.)
- ~~HVAC stat tables (§2)~~ — **DONE (2026-07-06):** user-approved draft shipped as Enhanced HVAC (§2).
- ~~Decide OS HVAC ammo~~ — **DONE:** reused canon `HYPER_VELOCITY` (HVAC base/handler keyed to it), not a
  dedicated enum.
- For each PRIORITY equipment category (A/B/C/E/G/I): decide which items get OS versions and design
  per the §0.2 tier ladder.
- Earlier memory note said "base/Improve → static Advanced"; corrected to **STANDARD** per code — keep
  this in mind when copying tech fields.
- **Reporting convention — yellow "special armor mitigation active" notice [rollout TODO, added 2026-08-29]:**
  whenever a special *damage-reducing* armor mitigates a hit, print a **yellow** round-report line confirming
  its defensive mechanic engaged, so players can verify at a glance that it is working. **Established** for
  Hardened Heavy Ferro-Lamellor (`report-messages.properties` 1275, inline `<font color='FFCC00'>`, fired in
  `TWDamageManager.applyEntityArmorDamage` on non-AP hits). **TODO: extend to every reduction armor** — canon
  Reflective / Reactive / Ferro-Lamellor / Ballistic-Reinforced / Hardened and the OS variants (Imp Reactive,
  Energy Absorption, Laser Reflective, OS Ferro-Lamellor / Heavy Ferro-Lamellor, OS Hardened family) — each
  getting its own yellow confirmation line beside the existing reduction report (6067/6068/6073/6069/6088 …).

---

## 6. Naming & tier-reclassification work items (added 2026-06-13)

### 6.1 Rename OS weapons that collide with canon names BUT diverge in design concept
Where an OS weapon reuses a canon **Clan/IS weapon NAME** but its **design concept differs** from that
canon weapon, it MUST be **renamed** — so the name doesn't imply it behaves like the canon namesake.
- **Known cases to rename:** **ATM**, **HAG / HHAG** (the OS designs diverge from the canon Clan ATM /
  Hyper-Assault Gauss concepts).
- **Do NOT rename** weapons whose function/design is genuinely close to canon — Laser, PPC, Gauss,
  LRM/SRM, etc. No pointless renaming.
- TODO: audit all OS weapon names for canon collisions; flag the conceptually-divergent ones; propose
  new OS-specific names for those.

### 6.2 Reclassify "Advance"-named weapons that are really Enhanced — DONE (2026-07-06)
Under the §0.2 ladder, **Advance** = the most radical / "Clan-like" tier. Per user decision, **ALL 20
`OSAdvance*`-named weapons were reclassified to Enhanced** (none kept as Advance): renamed `OSEnhanced*`
/ "Enhanced X", re-dated to Enhanced `3000/3025/3050`, EXPERIMENTAL-static → ADVANCED, old names kept as
`addLookupName` for save-compat. Compiles.
- Weapons reclassified: Enhanced Ultra AC (2/5/10/20), Enhanced ER PPC, Enhanced ER (Large/Medium/Small)
  Laser, Enhanced ER (Large/Medium/Small) Pulse Laser, Enhanced Gauss Rifle, Enhanced Heavy Gauss Rifle,
  Enhanced LRM (5/10/15/20), Enhanced SRM (2/4/6).
- Note: the "Advance" tier now holds only untokened `ADVANCED`-static weapons (PPC-X, Rotary Light PPC,
  etc.); a *new*, genuinely-radical Advance line can be designed later under §0.2.

### 6.3 HVAC tier classification — DECIDED: Improve + Enhanced (re-tiered 2026-07-08)
Originally shipped as a single **Enhanced** tier (2026-07-06). On review the draft stats read as too heavy
for Enhanced, so they were rebased as **Improve HVAC** and a lighter/cooler **Enhanced HVAC** (−2 t / −2 crit
/ −1 heat, BV +10) was added above it. Two tiers now: `OSImproveHVAC*` + `OSEnhancedHVAC*` — see §2.

### 6.4 Engines & internal structure — rename, reclassify, and redesign (added 2026-06-13)
- **✅ DONE (2026-07-06) — renamed ENGINES, INTERNAL STRUCTURE & armor "Advance" → "Enhanced".** Per user
  decision, also re-dated to Enhanced `3000/3025/3050` and included the 2 OS Advance armors. Details:
  - **Engines (5):** `OS_ADVANCE_*_ENGINE` → `OS_ENHANCED_*_ENGINE` (constant **values 14/16/17/27/30 kept**);
    `TYPE_KEYS` + `messages.properties` display → "Enhanced X (OS)"; `getEngineTypeByString` parser now
    matches `enhanced X` **and keeps** `advance X`/`adv. X` for save-compat; 5 TAs re-dated to 3000/3025/3050.
  - **Internal structure (3):** `T_STRUCTURE_OS_ADV_*` → `T_STRUCTURE_OS_ENH_*` (**IDs 8/13/15 kept**);
    `structureNames` → "Enhanced …(OS)"; old "Advance …(OS)" (+IS/Clan) added as `addLookupName`; TAs re-dated.
  - **Armor (2):** "Advance Ferro-Fibrous (OS)" / "Advance Hardened Ferro-Fibrous (OS)" → "Enhanced …";
    old internal/display names kept as `addLookupName`; re-dated.
  - Both `:megamek` and `:megameklab` compile. Internal `F_OS_ADV_*` MiscType flags + `createOSAdv*` factory
    method names were left as-is (deep-internal, not user-visible / not save-critical). Static tech levels
    left unchanged (structure Reinforced ES + Hardened FF armor remain EXPERIMENTAL — flag for review vs the
    Enhanced-tier = Standard–Advanced convention). Genuinely-radical Advance engine/structure lines can be
    (re)designed later under §0.2.
- **Revisit naming (decided):** review the engine & structure naming overall for consistency with the
  §0.2 ladder (Standard/Improve/Enhanced/Advance/Experimental) — current code uses "base/Improve/Advance".
- **Redesign the now-vacant Advance tier** for engines & structure under §0.2 (genuinely radical /
  "Clan-like", performance-max, mass-produced).
- **Design a new Experimental tier** (Ascended-derived) for engines & structure.

**Engine-physics design question — DECIDED (2026-07-06).** OS *may* break the fusion ceiling: Advance
engines stay within fusion; only Experimental (Ascended reverse-engineered) engines exceed it. The
Ascended black-tech engine details are deferred (to finalize later). Accepted direction:
- **Advance engines stay WITHIN fusion** — the indigenous pinnacle of fusion engineering (max power
  density; sacrifices the conservative safety/maintainability margins for output; still mass-produced).
  No new physics — this keeps OS believable and "slower than the Clans" (who never broke the fusion
  ceiling). "Cold-fusion"-style flavor (cleaner/denser fusion) fits HERE, if a flavor name is wanted.
- **Only EXPERIMENTAL engines exceed fusion** — reverse-engineered from captured **Ascended** power
  tech (candidate principles: **antimatter / matter-antimatter annihilation**, and/or a
  **Lithium-Fusion-burst core** derived from the Ascended Super-Jumpdrive's energy-handling). The
  literal **"借妖之力以败妖"**: monstrous power-to-weight, catastrophic instability (abandons safety),
  barely producible. This is the ONLY OS power plant that breaks the ceiling — and it came from the
  ENEMY, not OS genius, which fits the AU theme (OS humility vs Ascended hubristic transcendence).

### 6.5 Mobility-enhancement line — myomer / AES / equivalents — SHELVED
Moved to [OS_SHELVED_IDEAS.md](OS_SHELVED_IDEAS.md).

---

## 7. Planned: BF (Burst-Fire) & RF (Rapid-Fire) AC variants — same-BV flavor sidegrades (added 2026-07-05)

> **Reclassification & status (updated 2026-07-05):** BF & RF are **Inner Sphere** tech, not OS. Resolved:
> names use the MW5 form **"AC/N BF" / "AC/N RF"**; classes/handlers are `IS*` in the `innerSphere` package
> (`ISRapidFireACHandler`, `ISBurstFireACHandler`); **every tech field mirrors the same-caliber standard IS
> AC** (TechBase IS, TechRating C, IntroLevel, canon intro dates — a Succession-Wars field modification);
> **faction unrestricted**; no special OS gating (Mixed-OS access is handled by the mixed-tech system).
> **RF is implemented & compiles** — `ISRapidFireAC{2,5,10,20}` + `ISRapidFireACWeapon` + `ISRapidFireACHandler`,
> registered right after `ISAC20`. **BF is implemented & compiles too** — `ISBurstFireAC{2,5,10,20}` + marker `ISBurstFireACWeapon`, plus the
> range-gradient block in `ComputeToHit` right after the PPC-X block; **no handler needed** (the to-hit
> modifier runs before any weapon handler).

### Design intent
BF and RF are **not** new power tiers or niches. They are **flavor / playstyle sidegrades of the standard
IS AC**, carrying **identical BV, tonnage and ammo** (heat ≈ standard) to the same-caliber standard AC. Players pick
them for feel, not power. Calibers 2 / 5 / 10 / 20 for both. This scheme **removes the existing Assault AC
line** (superseded — see below).

### BF (Burst-Fire) — accuracy-shaped AC
Identical to the standard IS AC in every stat. The only difference is a **range-bracket to-hit gradient**
stacked on top of the normal range modifiers:
- short **0**, medium **0**, long **−1** (a sustained burst that walks onto distant targets).
- **DECIDED (2026-07-06): BV stays = standard AC.** The long-range -1 only softens the -4 long bracket to
  -3 — a minor, situational bonus not worth repricing. BF ships at BV = standard.

Implementation (Option A — mirror the existing PPC-X):
- Add a block in `actions/compute/ComputeToHit.java` mirroring the `PPCXWeapon` range-dispersion block
  (~L1526-1543), gated on `weaponType instanceof ISBurstFireACWeapon`. Only the FIRST `getToHitModifier`
  site (main compile) — the second (~L1814) is the artillery path, not relevant.
- Marker base class `ISBurstFireACWeapon extends ACWeapon`; weapons `ISBurstFireAC{2,5,10,20}` (names "AC/N BF").
- Shares standard AC ammo — no new ammo enum.
- Princess bot NOT patched (it will slightly misjudge, same as PPC-X — accepted).

### RF (Rapid-Fire) — 3-round burst via cluster
Fires a **3-round burst**: one to-hit roll (**no penalty**), then the **Cluster Hits Table (size 3,
expected exactly 2.0 hits)** decides how many rounds land, each rolling its own hit location.

Per-shot damage = **standard AC damage ÷ 2**. Because cluster-3 averages exactly 2.0,
`2.0 × (std ÷ 2) = std` → effective damage equals the standard AC **at every range**, so BV = standard,
exactly and range-independently. **No +1 penalty, no jam** (either would push effective below standard and
break BV = standard).

| Model    | shots × dmg | nominal | effective (×2.0) | vs std | BV          |
|----------|:-----------:|:-------:|:----------------:|:------:|:-----------:|
| RF AC/2  |    3 × 1    |    3    |        2         |  = std | = std AC/2  |
| RF AC/5  |    3 × 3    |    9    |        6         | ~120%* | = std AC/5  |
| RF AC/10 |    3 × 5    |   15    |       10         |  = std | = std AC/10 |
| RF AC/20 |   3 × 10    |   30    |       20         |  = std | = std AC/20 |

\* AC/5: std ÷ 2 = 2.5 has no integer split; **3 × 3** chosen (effective 6 vs std 5, ~120%). Accepted as a
deliberate minor over-tune; BV kept at standard AC/5.

Implementation:
- Build on the **Rotary engine** (`AC_ROTARY` ammo). Required: shot-count / heat are hardwired to the
  `AC_ULTRA` / `AC_ROTARY` enums, and the cluster-count mechanic is what yields the 2.0 average. Do **NOT**
  use the old Assault "independent-hit" mechanic — 3 independent to-hits = 1.5× standard, which breaks
  BV = standard.
- Handler `ISRapidFireACHandler extends RACHandler`, overridden to fix **3 shots**, use cluster
  hits, and **skip the jam roll**.
- Per-shot damage on the weapon `damage` field; weapons `ISRapidFireAC{2,5,10,20}` (names "AC/N RF").
- RF shares `AC_ROTARY` ammo with the Rotary line (engine coupling).
- Naming: MML "AC/10 RF"; on the record sheet show the burst (e.g. "5×3" = 5 dmg × 3 shots) so
  players don't misread the nominal (15) as concentrated damage.

### Dedicated ammo for BF & RF (implemented — 2026-07-05)
**Shipped & compiles:** enums `AC_BF`(135) / `AC_RF`(136); 8 ammo entries ("AC/N BF Ammo" / "AC/N RF Ammo")
via the `createDedicatedACAmmo` helper (not added to `acAmmos`, so no munition variants); `getNumShots`
patched to include `AC_RF` (path A) so RF's per-shot heat still scales x3; weapons wired
(`ISBurstFireACWeapon` -> `AC_BF`, `ISRapidFireACWeapon` -> `AC_RF`).

Background: BF fed standard `AC` ammo and RF fed `AC_ROTARY` ("Rotary AC/N Ammo") — the latter mislabels an
RF weapon and lets both cross-load with unrelated ACs. Plan: give each its own ammo type so bins are
labelled correctly and not shared with standard / Rotary AC.
- **New enums** `AC_BF`, `AC_RF` (IS, no OS suffix). New entries "AC/N BF Ammo" / "AC/N RF Ammo";
  shots/ton = standard AC (45 / 20 / 10 / 5); tech fields mirror standard AC ammo.
- **Wire**: set `ammoType` on the marker bases (`ISBurstFireACWeapon` → `AC_BF`, `ISRapidFireACWeapon` → `AC_RF`).
- **RF heat fix (engine, 1 line):** `Mounted.getNumShots` (~L892) keys the multi-shot count off the ammo enum
  (AC_ULTRA / AC_ROTARY); a dedicated `AC_RF` would fall through → `getCurrentShots() = 1` → per-shot heat
  stops scaling. Fix = add `AC_RF` to the `AC_ROTARY` branch (mirrors the MG_OS precedent), keeping per-shot
  heat 0/0/1/2. *Alternative:* no patch, set RF base heat to the total 0/0/3/6 and accept `getCurrentShots()=1`.
- Firing / cluster / ammo-consumption are handler + mode driven — unaffected by the enum change.
- AmmoTypeEnum uses explicit indices — pick free ones (the freed `AC_ASSAULT_OS` slot is a candidate once
  Assault is removed).

### OS AC-family native ammo — Standard / Ultra / Rotary (implemented — 2026-07-08)
**Audit:** most OS ammo-using families already had OS-native bins (Improve AC `AC_IMP_OS`, LB-X `LBX_OS`,
all Gauss/HAG `*_OS`, HVAC `HYPER_VELOCITY` OS entries, MML/Streak/MRM/ER-LRM/ATM reuse-enum bins). The only
families still falling back on canon (IS/Clan) ammo were **Standard AC**, **Ultra AC** (Std/Improve/Enhanced),
and **Rotary AC**. Ultra's canon IS ammo also goes *extinct 2915-3035*, straddling the Improve/Enhanced tiers.

**Shipped & compiles:**
- **Standard AC** → dedicated enum `AC_STD_OS`(137) (single-shot ⇒ no engine coupling, mirrors `AC_IMP_OS`).
  4 entries via `makeOSACAmmo`, dates 2805, values mirror canon AC ammo. Weapons `OSAC{2,5,10,20}` wired to it.
- **Ultra AC** → **reuses canon `AC_ULTRA`** (double-tap heat is hard-keyed to that enum — see the enum-decl
  note; a dedicated enum would need patching `getNumShots`, `HeatTrackingBVCalculator`, `Compute`,
  `ASDamageConverter`, UAC/RAC handlers, unjam in `TWGameManager` — ~8 files). 4 OS entries, TechBase OS,
  intro **2805** (covers all three tiers continuously, no extinction). Weapons unchanged.
- **Rotary AC** → **reuses canon `AC_ROTARY`** (same rationale). 4 OS entries, intro **3060** (matches the
  OS Rotary weapon). Weapons unchanged.
- Display names for all 12 share canon calibers, so tagged `(OS)` via a `tagOS` helper to disambiguate in MML.
- **Rule confirmed (house convention):** behaviour-coupled AC mechanisms (Ultra/Rotary, like OS missiles)
  *reuse* the canon ammoType enum; only behaviour-simple ones (standard AC, class-driven HAG) get a dedicated
  `*_OS` enum. Documented inline at the `AmmoTypeEnum` declaration.
- Save-compat: `OSAC{2,5,10,20}` now use `AC_STD_OS`; existing custom units may need standard-AC ammo re-picked.

### OS missile-family native ammo — LRM / SRM standard racks (implemented — 2026-07-08)
**Audit (all ~85 OS missile weapons):** every family whose *canon* ammo is introduced late already has an
OS-native bin, so **no intro-date gaps remain** — ER-LRM (`EXLRM`), Streak LRM/SRM (`LRM_STREAK`/`SRM_STREAK`),
MRM, MML, Dragon Piercer (`TBOLT_*`), ATM (SRTM/APTM/LRTM), Narc/Munin all covered. The only OS missile
weapons still on canon ammo were **plain LRM at rack 5/10/15/20** (OSHeavy/Improve/Enhanced LRM) and **plain
SRM at rack 2/4/6** (OSHeavy/Improve/Enhanced SRM); the OS designers had only built OS ammo for the *non-canon*
racks (LRM30, SRM8/12). Canon LRM/SRM ammo is ancient (~2400/2370, never extinct) ⇒ **no functional gap**;
adding OS ammo here is purely self-containment (same rationale as standard AC).

**Shipped & compiles:** 7 entries via `makeOSClusterMissileAmmo` — `createOSLRM{5,10,15,20}Ammo` (reuse `LRM`)
+ `createOSSRM{2,4,6}Ammo` (reuse `SRM`), TechBase OS, intro **2805** (covers Heavy 2805 / Improve 2900 /
Enhanced 3000), values mirror canon, `(OS)`-tagged names. **Weapons unchanged.**
- **Reuse is mandatory for missiles** (unlike the dedicated `AC_STD_OS` used for standard AC): a dedicated
  `LRM_OS`/`SRM_OS` enum would break Artemis IV / Narc / FCS bonuses, which are keyed to the `LRM`/`SRM` enum.
  Consequence: OS LRM/SRM weapons load *both* canon and OS ammo (they keep their canon ammoType).

### OS AC special munitions — Phase 1: Standard AC (implemented — 2026-07-08)
**Scope decided:** munitions are AU-tiered. Standard AC (`AC_STD_OS`) gets the canon AC munitions **minus
Precision** (Precision is reserved for the Enhanced tier), plus one OS-original round. LB-X / Ultra specials
are **Phase 2** (need handler plumbing — see below).

**Shipped & compiles:** 6 munitions on `OSAC{2,5,10,20}` via `createMunitions(osStdAcAmmos, …)` with new OS
mutators (`OS_AC_*_MUTATOR`, TechBase OUTER_SPHERE, all intro 2805 so no gap):
- **Armor-Piercing** (½ shots, +1 to-hit, `makeArmorPiercing` crit boost), **Caseless** (2× shots, jam/
  destroy on natural-2 roll), **Flak** (flak table + 5-fragment cluster), **Flechette** (anti-infantry +
  2× vs woods), **Tracer** (−1 dmg, −1 night to-hit), **Rocket-Propelled** (OS-original, see below).
- Effects work because `ACWeapon.getCorrectHandler` dispatches on munition (independent of the `AC_STD_OS`
  enum). Enum-gated to-hit effects were threaded: `AC_STD_OS` added to the AP `+1` check
  (`ComputeToHit`), the Tracer/incendiary night check (`AbstractAttackAction`), and the munition
  cost/BV + name-switch blocks in `AmmoType.createMunitionType`.

**Rocket-Propelled (`M_ROCKET_PROPELLED`, custom):** +1 to-hit at short range, −1 at long/extreme
(`ComputeToHit`, mirrors the BF gradient); all range bands ×1.2 when loaded (`WeaponType.getRanges`,
mirrors the ATM ammo-range mechanism). Plain slug damage (no special handler). Weight ratio 1.

### OS AC special munitions — Phase 2: LB-X / Ultra — IMPLEMENTED (2026-07-09)
Decision (2026-07-08): LB-X and Ultra get **bespoke, family-specific** munitions (NOT the generic Phase 1
set). Numbers below are the shipped values (per the OS BV/cost methodology — still tunable).

> **Shipped & compiles (2026-07-09).** All 5 munitions (18 ammo entries) live under the reused `LBX_OS` /
> `AC_ULTRA` enums via explicit creation (`makeOSLBXSpecialAmmo` / `makeOSUltraSpecialAmmo`); 4 new `Munitions`
> values `M_GAAM` / `M_ANTI_MYOMER` / `M_IMP_CASELESS` / `M_APDS` (Precision reuses canon `M_PRECISION`).
> **Handler dispatch (the core blocker) resolved:** `LBXACWeapon.getCorrectHandler` now calls a shared
> `getOSLBSpecialHandler` (routes `M_GAAM`→`OSGAAMHandler`, `M_ANTI_MYOMER`→`OSAntiMyomerHandler`) — reused by
> the 3 `OSUltraLB{5,10,20}XAC` overrides so both plain and double-tap LB-X honor the munition;
> `UACWeapon.getCorrectHandler` routes `M_APDS`→`OSUltraAPDSHandler` (keeps the Ultra double-tap).
> - **GAAM** → `OSGAAMHandler extends ACAPHandler` (single guided round, AP crit); min-range no-arm + medium
>   +25% dmg in the handler; range profile in `WeaponType.getRanges` (LBX_OS + M_GAAM); to-hit −1 med / +1 long
>   in `ComputeToHit`.
> - **Anti-Myomer** → `OSAntiMyomerHandler extends LBXHandler`: `usesClusterTable()` forced true (base keys it
>   to M_CLUSTER, which this round lacks), per-pellet AP crit via an `initHit` override (`makeArmorPiercing`),
>   forced PSR vs falling Meks in `doChecks`; ammo carries the −1 to-hit.
> - **Precision** → no handler: `−2` vs target movement mod wired by threading `AC_ULTRA` into
>   `ComputeTargetToHitMods`; half shots come from the ammo.
> - **Improved Caseless** → no handler: the default (non-PLAYTEST3) Ultra jam path already only jams (never
>   destroys); being `M_IMP_CASELESS` (not `M_CASELESS`) it can't enter the PLAYTEST3 destroy branch. Value =
>   the ~1.5× shots-per-ton in the ammo.
> - **APDS** → `OSUltraAPDSHandler extends UltraWeaponHandler`: `calcDamagePerHit ×0.8` (floored) + AP crit via
>   an overridden `handleEntityDamage`, double-tap preserved.
> **Validated:** `:megamek:compileJava` + the AmmoType/EquipmentType/EquipmentTypeLookup tests pass (the 18 new
> ammos initialize with no duplicate-name/tech-field errors). In-game behavior not yet playtested.
> **Open tuning:** the per-pellet Anti-Myomer AP crit may read stronger than "slight" (≈7 crit-biased pellets on
> an LB10-X spread) — revisit after a playtest. APDS/2 (1 dmg) shipped; confirm it earns its slot.

**Base reference (existing OS slug/cluster ammo):** LB-X 5/10/20 → shots 22/10/6, ammoBV 11/16/24, cost
9k/15k/24k · Ultra 2/5/10/20 → shots 45/20/10/5, ammoBV 7/14/26/35, cost 1k/9k/12k/20k.

**LB-X specials (calibers 5/10/20-X; reuse `LBX_OS` enum):**
- **GAAM** (Guided Anti-Armor Missile, `M_GAAM`, intro 2900): single guided projectile at rack damage;
  ranges **min 6 · 7/10/25/30**; to-hit **medium −1 / long +1**; **medium hit +25% dmg**; **≤6 hex hit = 0
  dmg** (can't arm); **AP crit**. Data /5·/10·/20: dmg 5·10·20 (med 6·12·25), shots 11·5·3, ammoBV
  14·20·32, cost 30k·50k·90k. → new `OSGAAMHandler` + getRanges + ComputeToHit gradient.
- **Anti-Myomer Flechette** (`M_ANTI_MYOMER`, intro 2900): **Cluster** (cluster table) + **forces a PSR on
  the target on hit** + slight AP crit. Data /5·/10·/20: cluster 5·10·20, shots 20·9·5, ammoBV 13·19·28,
  cost 18k·30k·48k. → handler extends `LBXHandler` (add PSR + AP).

**Ultra specials (calibers 2/5/10/20; reuse `AC_ULTRA` enum):**
- **Precision** (`M_PRECISION`, intro **3000** = Enhanced era): cancels target movement mod **−2**; **half
  shots** (canon). shots 22/10/5/2, ammoBV = base, cost ×6 (6k/54k/72k/120k).
- **Improve Caseless** (`M_IMP_CASELESS`, intro 2900): jam **never destroys the weapon** (only jams); shots
  **≈1.5× slug** (between slug and canon caseless's 2×): 67/30/15/7; ammoBV = base; cost ×1.5.
- **APDS** (`M_APDS`, intro 2900): **damage ≈−20% (floored) + AP crit + shots ≈1.35×** (discarding sabot).
  dmg 1/4/8/16, shots 61/27/14/7; ammoBV ≈ base; cost ×3.

**Tiering = date-soft-limit (hard per-weapon restriction is NOT possible):** Improve & the top tier of each
family share one ammo enum + rackSize, so ammo can't hard-gate by weapon. Specials intro 2900 (Precision
3000) so they surface at the Improve/Enhanced era; standard-tier weapons *can* technically load them once
that era arrives (accepted). LB-X tiers are Standard/Improve/**Ultra-LB** (no Enhanced LB); Ultra AC tiers
are Standard/Improve/**Enhanced**.

**Implementation surface (all DONE 2026-07-09 — kept as a map of the touched code):**
- **Handler dispatch (the core blocker) — DONE:** `LBXACWeapon.getOSLBSpecialHandler` (shared with the 3
  `OSUltraLB*` overrides) + `UACWeapon` APDS route; the Ultra path keeps the double-tap.
- **3 new handlers — DONE:** `OSGAAMHandler` (extends `ACAPHandler`), `OSAntiMyomerHandler` (extends
  `LBXHandler`), `OSUltraAPDSHandler` (extends `UltraWeaponHandler`).
- **Ammo — DONE:** explicit creation (not the canon mutator system) + 4 new `Munitions` values
  (`M_GAAM`, `M_ANTI_MYOMER`, `M_IMP_CASELESS`, `M_APDS`; Precision reuses `M_PRECISION`).
- **To-hit/range — DONE:** GAAM `getRanges` + `ComputeToHit` gradient; `AC_ULTRA` threaded into the
  Precision −2 gate in `ComputeTargetToHitMods`.
- **Remaining:** in-game playtest; retune Anti-Myomer AP crit if it over-performs; confirm APDS/2 slot.

### Assault AC removal
- Delete weapons `OSAssaultAC{2,5,10,20}` + their `addWeapon` registration.
- Delete handler `OSAssaultACHandler` (its independent-hit logic is not reused by RF).
- Ammo enum `AC_ASSAULT_OS` (idx 121): **deprecate / leave as placeholder** — do NOT remove the enum value
  (ordinal shift would break old saves).
- Save-compat: custom units referencing `OSAssaultAC*` will fail to load — confirm they are cleaned up.

### Reference math (for tuning)
- 2d6 to-hit P(≥TN): 7 → 58.3%, 8 → 41.7%, 9 → 27.8% (a ±1 modifier shifts one row).
- `Compute.clusterHitsTable`: size 3 → rolls 2-4 = 1, 5-9 = 2, 10-12 = 3; P(1/2/3) = 16.7 / 66.7 / 16.7%;
  **E = 2.00**. Size 2 (Ultra) → rolls 2-7 = 1, 8-12 = 2; E = 1.42.

---

## 8. Planned: Electromagnetic Lance — Advance-tier Gauss variant (added 2026-07-10)

**Status: IMPLEMENTED — 6 munitions (2026-07-31, passes 1 + 2).** One weapon `OSElectromagneticLance` (Advance,
extends `GaussWeapon`) + dedicated `EM_LANCE_OS` ammo enum (idx 140). The power-gate is a `getRanges` override on
the weapon (no core-method change): full-power rounds keep the long profile (min3 / 9 / 18 / 26 / 34); low-power
rounds collapse to 0 / 5 / 10 / 15 / 20 and lose AP.
- **Full power:** **EM Slug** (default → `ACAPHandler`, inherent AP, full dmg) · **APDS**
  (`OSEMLanceAPDSHandler`, inherent AP + ×0.8 dmg, more shots/ton — the rugged sabot penetrator).
- **Low power (no AP, dmg drop):** **Flak** (`ACFlakHandler`, anti-air fragments — range-only penalty so far) ·
  **Flechette** (`OSEMLanceFlechetteHandler`, ×0.6, anti-infantry) · **Precision** (`OSEMLancePrecisionHandler`,
  ×0.6, cancels up to −2 of the target movement mod — wired via `M_PRECISION` + `EM_LANCE_OS` in
  `ComputeTargetToHitMods`) · **Incendiary/HE** (`OSEMLanceIncendiaryHandler`, ×0.6, sets fires).
- Chassis: dmg 20 · heat 3 · 18 t · 11 crit · BV 480 · 3060/3070/3080 · TechRating F · LEGION. Compiles;
  equipment tests pass; **not yet playtested**.
- **Still deferred:** Flak's low-power damage drop (cluster nature), a manual throttle mode, an EM-Lance to-hit
  gradient, and final stat/BV tuning after playtest.

### Concept
An **Advance-tier variant of the OS Gauss family**: a coil-accelerated ferrous-slug supergun that fuses the
Gauss coilgun mechanism with AC-style munition variety. Signature = **range exceeding the OS Gauss line**,
**energy-adjustable output**, **inherent armor-piercing**, and — at throttled power — access to **AC munitions**.

### Tier & tech
**Advance, NOT Experimental.** It stays within known electromagnetic-accelerator physics — no fusion-ceiling
break, no Ascended reverse-engineering — so it is OS's *indigenous* electromagnetic-weapon pinnacle, not stolen
tech (fits "OS advances slower than the Clans, but on its own"). TechRating **F** (candidate), Faction LEGION.
Heavy tonnage / high crit / high BV & cost — the Advance "abandons serviceability & safety discipline for raw
performance" tax. Contrast: the **Railgun/Railcannon** idea (see below) would be the *Experimental* step beyond.

### Core mechanic — power-gated munitions (the engineering problem turned into a feature)
- **Physical basis:** launch acceleration ∝ muzzle energy. A full-power coil launch imposes thousands of g —
  fine for rugged inert penetrators, **fatal to fuzed / payload / electronic rounds**.
- **FULL power = rugged kinetic rounds only** (standard slug, AP/APDS): max range, max damage, inherent AP —
  the "Gauss-killer" profile. **LOW power = fragile/payload rounds survive** (Flak, Flechette, HE/incendiary,
  Precision) but **both range AND damage drop**.
- This **converts an intractable materials problem** (harden every exotic round against hypersonic launch)
  **into a tractable control-system + doctrine problem** (throttle down so the round survives). It sidesteps
  the problem honestly rather than hand-waving it.
- **Gate is by round RUGGEDNESS, not special-vs-standard:** AP is a "special" round but stays full-power (it is
  a hardened penetrator), preserving the full-range AP signature.
- **Edge cases to settle:** Caseless (casing, not fragility → likely full-power), Rocket-Propelled (own rocket
  motor → maybe disallowed on EM Lance), Tracer (TBD).

### Implementation path (when coding)
Map onto the **existing ATM variable-profile mechanism** — the loaded ammo type selects the range/damage
profile, exactly like ATM ER/Standard/HE in `WeaponType.getRanges` (`M_EXTENDED_RANGE` / `M_HIGH_EXPLOSIVE`
blocks). Kinetic rounds → "ER/full-power profile"; payload rounds → "low-power/short profile + effect". The
player's "output selection" = which ammo bin is fired; an optional manual throttle mode can be layered later.
AP via `makeArmorPiercing` (ACAPHandler pattern, as used in Phase 2).

### Lore anchors
**Silver Bullet Gauss** (proves Gauss can fire sabot-delivered non-standard projectiles), **HAG**, **Magshot** —
the design space is canon-explored; EM Lance pushes the Silver-Bullet sabot/payload idea to its limit plus
variable coil output. Single hardest in-universe problem = munition survival under coil launch (solved by the
power-gate above).

### Philosophy (§0.1) resolution
EM Lance *looks* like the "do-everything" weapon OS rejects — but the power-gate means it can **never** have
versatility AND performance in the same shot. It **pays the "no do-everything" tax continuously, shot by shot**,
rather than escaping it. That makes the Advance-tier exception self-consistent (internalizes the OS creed into
the mechanism, not just into a high BV).

### Open (before coding)
Confirm Advance tier; exact ranges vs the OS Gauss line; how hard the low-power range/damage penalty is; final
munition→power-tier assignment; heat model (coil discharge → more heat than a standard Gauss's ~1?); shared AC
ammo enum vs dedicated EM Lance ammo.

### Successor concept — Coil Augmented Railgun (hybrid) — SPECCED (design pinned 2026-07-24)
**Status: IMPLEMENTED — committed as `b64ff86193` + round-report / shed-barrel follow-ups (the doc had simply lagged the code; corrected in the 2026-07-31 sync).** The hybrid that fuses coilgun + railgun and is
arguably **the single most "OS" weapon in the tech base** — the real-engineering hybrid *is* the
maintainability-first way to build a railgun. **Base version name = Coil Augmented Railgun.**

**Real engineering basis (both routes borrow the coil to cure the rail's flaw):** the railgun's death is
**rail self-erosion** (megaamp current + hypervelocity sliding contact). Two real mitigations, both coil-based:
1. **Field augmentation** — external coils boost field B; since F = J×B, the same force needs far **less current
   J** → less arcing/ablation → dramatically longer rail life.
2. **Coil pre-acceleration + short rail final stage** — the coilgun launches the slug contactlessly to high
   speed, so it enters rail contact only for the **last brief stage** → minimal contact time/erosion.
Both leverage OS's coilgun mastery to tame the railgun's erosion while keeping its higher muzzle-velocity ceiling.

**Why it's "most OS" (§0.1):** OS engineers a flaw away rather than accepting it (Clan) or avoiding it (raw) — it
reclaims most of the railgun's violence *within* the maintainability creed, grown from the EM Lance (§8) as its
successor.

**Tier & placement (CONFIRMED):** **Advance — the crown of OS's *serviceable* electromagnetic line, ABOVE EM
Lance.** Raw **Railgun / Railcannon = SHELVED** for now (the hybrid is OS's accepted answer; the raw rail may
return later as the Experimental creed-abandoning extreme).

**Identity vs EM Lance — TRADES flexibility for pure kinetic supremacy (NOT a strict upgrade):**
- **EM Lance = flexible premium:** power-gated variable output + multi-munition, lighter, cheaper, zero erosion.
- **Coil Augmented Railgun = pure single-slug AP penetrator apex:** longest range + highest single-shot damage +
  inherent AP, but fires **ONE munition only** (a rugged AP kinetic slug) — **NO munition variety, NO variable
  output**. It gives up the EM Lance's entire flexibility to buy raw performance; both stay relevant.
  *(Corrects the earlier draft that had the hybrid "inherit" the power-gated munitions.)*

**Pinned stats:**
| field | value |
|---|---|
| Damage | **30**, flat (no range falloff) |
| Range | **min 0 — no minimum-range penalty** / S 9 / M 18 / L 27 / E 36 |
| Heat | **6** (hottest Gauss-family — residual rail ohmic/contact heat) |
| Tonnage | **22** |
| Crit slots | **13** |
| Ammo | **dedicated NEW Railgun ammo, 3 shots/ton** — inert AP slug, does NOT explode |
| Weapon crit-explosion | **30** (= damage); bigger than EM Lance, milder than raw rail |
| To-hit modifier | **none** at baseline (accuracy lane belongs to the repurposed precision HVAC) |
| BV / cost | ≈ 700+ / ≈ 1.1M (compute via formula) |
| Tier / rating / faction | **Advance** · TechRating **F** · LEGION |

**Special mechanics:**
- **Inherent AP (long-barrel only):** every hit rolls a **through-armor critical** (reuse the `OSGAAMHandler` /
  `ACAPHandler` pattern). AP is velocity-driven, so it is **LOST in barrel-shed mode** (see below).
- **Barrel wear (the erosion identity):** the barrel fires **stably for the first 9–12 shots per battle** (≈ 3–4
  tons of ammo at 3/ton). **Past that threshold**, the weapon takes a flat **+2 to-hit penalty (does NOT stack)** and
  each further shot **jams on a natural-2 attack roll**. **Every jam then adds a cumulative +1 penalty; when that jam
  stack reaches +5 the weapon is *scrapped* (报废) — permanently inoperable for the rest of the battle.** Reliable in
  a burst; degrades and can self-destruct under sustained spam.
- **Barrel-shed mode (player escape hatch — ONE-WAY):** at any point the player may **jettison the rail barrel**.
  Irreversible for the battle: range collapses to **min 0 / S 4 / M 6 / L 9 / E 12** and damage drops to **25**, in
  exchange for a **fully stable weapon — no barrel-wear, no +2, no jam, no degradation stack**. Turns the long-range
  apex into a reliable short-range 25-dmg brawler — the way to keep fighting once the barrel is spent, or to pre-empt
  the wear spiral. **Inherent AP is LOST** (velocity-driven — the coil-only shot no longer reaches the AP threshold;
  it deals ordinary 25 damage). The weapon can still crit-explode.
- **Flat damage / no falloff:** full damage at every bracket in both configs (30 long-barrel / 25 shed).
- **Single munition:** only the AP kinetic slug.

**Open (minor, before coding):** exact stable threshold within **9–12**; whether the flat +2 counts toward the +5
scrap total or is separate (**default: separate — +5 is the jam stack alone**); **jam-trigger math** — a natural-2 is
only ~2.78%/shot, so reaching +5 jams is a long-tail event; if scrapping should be a real risk, widen the trigger
(e.g. natural 2–3, or a wear-scaling jam chance). Barrel-shed ranges (4/6/9 base) still tunable; BV formula; ammo-enum name.

### Related decisions this session (their own write-ups still pending)
- **HVAC repurpose (§2 redesign) — ✅ DONE 2026-07-31.** Now a long-barrel precision anti-armor AC (see §2 for
  the full write-up): calibers 10/12/14/16, dedicated `HVAC_OS` ammo, and a range-scaling to-hit bonus
  (short 0 / med −1 / long −1 / extreme −2 — tuned down from the med −2 / long −3 first draft), priced into a
  high BV (165/195/225/255).
- **Heavy LRM/SRM → Ultra-missile — ✅ DONE 2026-07-31.** Heavy LRM (10/20/30) and Heavy SRM (4/6/8/12) gained
  **Single / Ultra** fire modes: Ultra fires 2 volleys (each its own cluster roll), consumes 2 ammo, doubles heat
  (via a new `Mounted.getNumShots` clause gated on LRM/SRM ammo + Ultra mode), and **jams on a natural-2 attack
  roll**; Single is a plain launcher. Weapon `heat` re-based to the single-volley value; BV re-tiered to ≈1.6×
  single (the Ultra-AC convention). The 4-volley escalation remains deferred pending playtest.
- **Railgun / Railcannon:** a *more violent* future direction (real-rail Lorentz accelerator, not a coilgun).
  Because its defining flaw is **self-erosion of the rails** — the antithesis of OS's maintainability creed —
  it is **Experimental**, or a deliberate rupture of the OS identity. **OS's preferred answer is the
  Coil Augmented Railgun hybrid (see §8 successor note), which engineers the erosion away at Advance tier**; the
  raw Railgun/Railcannon may end up narrative-only. Under analysis; not yet specced.

---

## 9. OS Modular Electronics — Battle Computer System (BCS) & Combat Computer System (CCS) (added 2026-07-15, fully redesigned 2026-07-18)

**Status: IMPLEMENTED — core equipment + most mechanics (as of 2026-07-19; ~17 commits on `au-0.50.12`, unpushed,
not yet playtested).** Supersedes the original single-"backbone" sketch (channel-arbitration model dropped); the
electronics counterpart to the §8 weapon apex.

**Implementation log (2026-07-19):**
- **All §9 equipment defined, registered, buildable, compiling** (equipment-init tests pass) — CCS: C-2500 core, CC
  Ballistic/Energy/Missile modules, Composite TC; BCS: B-2500 core, OS Guardian / Improve-Guardian / Improve-Angle
  ECM, C3 Node + Improve-C3-Node (weapons), C3 Point (misc), Advance cores C-X280 Crow Nest / Raven CEWS / G-X100
  Ghost Core, Demon Hacking System (weapon).
- **Mechanics wired:** CCS weapon-type −1 to-hit (needs C-2500 + matching module / Composite); C-2500 aimed-shot
  (grants no TC −1); B-2500 / Crow-Nest +1 initiative (ECM-suppressible); B-2500 per-turn 2d6 coordination roll →
  network −1 direct-fire on 10+ (**UNTESTED**); OS ECM jams; OS C3 networks (Boosted).
- **Construction legality:** CC modules / Composite require the C-2500 core; Composite ⊥ specialized; one BCS core per mek.
- **Final stats:** both cores **2 t / 2 crit**. CC modules scale by weapon family — **max(1, ⌈family tonnage ÷ ratio⌉)**
  (base floor lowered from 2 → 1 t/crit, 2026-08-10; scaling ratios unchanged, core stays 2 t/2 crit),
  ratios ballistic **÷6**, missile **÷7**, energy **÷8**; Composite = total weapon tonnage **÷6**. Record-sheet short
  names "C-2500 … FCM".
- **Also landed this session (missile FCS):** re-dated the OS missile FCS to their tiers (Artemis IV → Standard
  2805/2820/2840; Diana III → Standard E/2805; Orion V → Advance 3060/3070/3080); added **OS Artemis-capable missile
  ammo** for all Artemis-compatible OS families (LRM 5–30, SRM 2–6, MML 3–14 LRM+SRM) via an OS-tech Artemis mutator.

**Bugfix — CC modules duplicated on MTF load (2026-07-19):** the CC Ballistic/Energy/Missile + Composite modules
are *loadout-derived variable-crit* equipment, but the MTF loader was allocating all their slots up front from a
not-yet-fully-parsed weapon list. The allocated slot count didn't match the slot lines written in the file, so the
"slot already full → skip" dedup missed and the loader spawned duplicate CC Energy/Ballistic mounts (worse after any
change to the tonnage/crit formula, since old saves then carried a stale slot count). Fix: route these modules
through the same slot-by-slot path the Targeting Computer uses — new predicate `MiscType.isOSCombatComputerModule()`,
and `MtfFile` now builds one shared mount without pre-allocating slots (`addTargCompWithoutSlots`) and adds a
`CriticalSlot` per file line. `:megamek:compileJava`, `MtfFileTest`, and `BulkRoundTripTest` all pass. **Known gap
(separate):** MML in-editor weapon edits still don't auto-resize these modules (no `updateTC`-equivalent hook) — any
loadout-derived variable-crit OS component added in future must be registered in `isOSCombatComputerModule()` and
given a MML resize hook.

**Verified — C3 Node = canon C3MM company hub (2026-07-19):** confirmed (design intent) that the C3 Node's `F_C3MBS`
mapping gives the canon C3 hierarchy: **one** node = a C3 lance master (shows `(3S free)`), **two** nodes on one mech
= a **company commander (C3MM)** that anchors a company-scale 12-unit network (2 master-to-master links + a 3-slave
lance). New regression test `OSC3NodeCompanyCommandTest` (mirrors `C3MasterBVTest`, using `OSC3Node`/`OSC3Point`)
asserts `hasC3MM()`, `calculateFreeC3MNodes()==2`, `calculateFreeC3Nodes()==3`, and that a full 12-unit company all
reports `onSameC3NetworkAs` the commander — all pass. NOTE: the `(3S free)` a player sees on an *un-networked* two-node
mech is just the lobby's unlinked-master rendering (`LobbyMekCellFormatter` `getC3Master()==null` branch never checks
`hasC3MM()`); the `(2M, 3S free)` company-commander line appears once the unit is set as its own master in a C3 network.
No code change needed — this is inherited canon behavior and matches the design.

**Implemented — B-2500 Tactical Coordination: report line + 12→initiative+2 (2026-07-23):** the per-round 2d6
coordination roll (`Entity.newRound` → `getBcsCoordinationRoll`) is now surfaced and its +2 branch wired.
- **Report (before Movement):** `TWGameManager.writeInitiativeReport()` emits one line per active B-2500 / Crow Nest
  core in the INITIATIVE_REPORT phase (which renders before the Movement phase, per the requested timing). Shows the
  2d6 roll + effect (≥12 → network −1 vs direct-fire **and** force initiative +2; 10–11 → network −1; <10 → no effect),
  all "negated by hostile ECM". **Double-blind aware:** `Report.PUBLIC` in normal games, owner/subject-visible under
  `doBlind()` (no shared header when blind). Report templates 1268/1269 (OS 1260s block).
- **12 → initiative +2:** new `bcs` component on `InitiativeBonusBreakdown` (positive, non-stacking per Xotl) fed by
  `Player.getBcsCoordinationInitBonus()` (returns 2 when an active, on-board, non-ECM-jammed BCS core rolled 12).
  Threaded through `Team` (team init) **and** `TurnOrdered` (individual init) **and** `SerializationHelper` (save
  compat, old saves default 0). Displays as "+2 B-2500 Coordination" in the init breakdown. Added
  `Entity.setBcsCoordinationRoll` (test hook).
- **Bug caught during test:** `Report.addDesc()` emits **two** `<data>` tokens (unit + owner), so template 1269 needed
  the canon `<data> (<data>) …` prefix; the first draft dropped the effect text (only the roll showed). Fixed + guarded
  by a `Report.text()` rendering assertion.
- **Tests:** new `OSBattleComputerInitiativeTest` (6) — no bonus <12, +2 on 12, no core / inactive → none, breakdown
  stacking, and report rendering; updated the existing `InitiativeBonusBreakdownTest` (19) for the new field. All pass.
- **Still open (pre-existing):** the B-2500's *constant* +1 initiative only applies via the TCP-implant path
  (`getTCPInitBonus` is gated on `MD_TRIPLE_CORE_PROCESSOR` + VDNI/BVDNI), so a normal-pilot B-2500 gives +0 on non-12
  turns and only the new +2 on a 12. Making the constant +1 grant standalone is a separate follow-up.

**Added — Network Target Designators (Kestrel / Shrike / Lodestar) — DESIGN + stubs (2026-07-31):** a new
BCS-adjacent C3-network designator sub-family (full design in §9.6). **Kestrel NTD** (Improve) and **Shrike
Combat Designator** (Enhanced) are defined as TAG-subclass stubs, flagged (`F_OS_KESTREL_DESIGNATOR` /
`F_OS_SHRIKE_DESIGNATOR`), and registered — compile-clean, same pattern as Demon. **Lodestar Guidance Beacon**
(a Narc-beacon munition on the OS Narc / Munin launcher) is designed but not yet coded. **All mechanics TODO** (§9.5).

### 9.0 Architecture & philosophy
Two systems, each needing its **own core**; a mech may mount both, but two cores is a heavy tonnage/crit tax —
that tax (NOT a per-attack arbitration rule) is the balancer.
- **BCS — Battle Computer System** (*lateral*: battlefield info / command / coordination / EW). Lineage: the SLDF
  Cyclops **Tacticon B-2000 Battle Computer**, which OS democratizes into a serviceable modular family.
- **CCS — Combat Computer System** (*vertical*: one mech putting rounds precisely on target). Lineage: **TC + AES**.
- BCS/CCS resolve the canon incompatibilities (AES⊥TC, AES⊥MASC, standalone C3/TAG) not by picking one, but by
  making them a modular ecosystem on shared cores. Modular tracks = §0.1 serviceability ideal; the integrated
  Advance cores = §0.2 "abandon modularity for integrated performance."

Common fields: TechBase **OUTER_SPHERE**, Faction **LEGION**. BV follows the TC pattern (**bv=0 on the item,
modifies served weapons' BV**). Tier dating per §0.3: Standard `2805/2820/2840`, Improve `2900/2930/2960`, Advance
`3060/3070/3080`.

### 9.1 BCS — two tracks

**Track 1 — Modular: B-2500 core + plug-in modules.**

**Tacticon B-2500 Battle Computer Core — 2 t / 2 crit — Standard tier — prerequisite for all BCS modules**
(designation *B-3000* is reserved for a future evolved core). Native "Tactical
Coordination" (**ECM-suppressible, NOT immune** — if the B-2500 mech sits under hostile ECM the whole effect is
jammed, preserving Guardian/Angle's value):
- Constant: **+1 initiative** to the force.
- Each turn roll **2d6**: on **10+ (16.7%)** all networked units get **−1 to-hit vs DIRECT-FIRE weapons** that turn.
- On **12 (2.8%)**: initiative bumps to **+2** that turn.
- Anti-stack: this network −1 does **not** stack with the Improve C3 Point focus-fire −1 (BCS network-coordination
  cap = −1 total).

Modules (weights shared-chassis-discounted — the core owns the backbone; "**Boosted for free**" = every OS C3 link
is ECM-resistant, a signature priced into BV; ⏳ Improve-line weights are draft):

| Module | Tier | t / crit | Effect | Maps to |
|---|---|---|---|---|
| C3 Node | Standard | 2 / 2 | Boosted C3-Master equiv; links 3 Nodes/Points | F_C3M / F_C3SBS |
| C3 Point | Standard | 1 / 1 | Boosted C3-Slave equiv | F_C3S / F_C3SBS |
| Guardian ECM | Standard | 1 / 1 | ECM bubble | F_ECM |
| Improve C3 Node | Improve | 2 / 2 | links 3 Nodes + **6 Points** | F_C3M + code |
| Improve C3 Point | Improve | 1.5 / 1 | built-in TAG + **focus-fire**: network units attacking a target this network TAG'd get **−1** | F_C3S + F_TAG + new |
| Improve Guardian ECM | Improve | 0.5 / 1 | lighter ECM | F_ECM |
| Improve Angle ECM | Improve | 1 / 1 | lighter Angel-class ECM (display name "Angle" per design) | F_ANGEL_ECM |
| **Demon Aggressive Hacking System** | **Advance** | 1.5 / 1 | offensive EW — see below | new (crit-capable TAG) |

**Demon Aggressive Hacking System (Advance):** a TAG-like designator that rolls to-hit **and can score a critical
hit** (the only TAG-type system that can). Against the hacked target this turn, when it shoots at your units: hit →
**+1** to-hit penalty; crit → **+2**; and if the target is also inside a same-network Guardian/Angle ECM bubble the
penalty **doubles → max +4** (crit+ECM). +4 kept as the Advance signature (needs the full hit-crit-in-your-ECM combo).

**Track 2 — Specialized Advance cores** (self-contained cores developed *from* BCS tech; **mutually exclusive with
the B-2500 and with each other** — one core per mech; do NOT host modules, no shared-chassis discount):

| Core | Effect |
|---|---|
| **C-X280 Crow Nest EW Core** | integrates a battle-computer + C3-Node; network **locked pre-battle to EITHER the C3 net OR the Raven net** (no mid-battle switch). Command: **+2 initiative + the B-2500 coordination roll** (ECM-suppressible). |
| **Raven CEWS** | Watchdog-class combined EW + a C3i-style **6-unit egalitarian "Raven net"** + built-in Light TAG + Improve Guardian ECM. **No** initiative bonus. |
| **G-X100 Ghost Core** | derived from Raven CEWS; Nova-CEWS-style stealth compatibility (coexists with Null-Sig + Chameleon LPS; since NSS⊥Stealth-Armor you effectively pick one). Drops TAG, keeps Guardian ECM. **No** initiative bonus. |

**Network size cap:** normal OS C3 reaches **company scale (~26 units)**; battalion scale reserved for future
superheavy units. ⏳ code: canon assumes a 12-unit cap.

### 9.2 CCS — core + modules

**C-2500 Combat Computer Core — 2 t / 2 crit — prerequisite for all CC modules. Baseline effect = Aimed Shot**
(the "aiming brain" lives on the core; modules only supply the −1, so aimed-shot is not bound to any one weapon-type
module).

| Component | Tier | t / crit | Effect |
|---|---|---|---|
| CC Ballistic Module | Standard | max(2, ⌈ballistic wpn t ÷6⌉) | **−1 to-hit for ballistic** direct-fire weapons |
| CC Energy Module | Standard | max(2, ⌈energy wpn t ÷8⌉) | **−1 to-hit for energy** weapons |
| CC Missile Module | Standard | max(2, ⌈missile wpn t ÷7⌉) | **−1 to-hit for missile** weapons (canon TC can't); no aimed-shot; no cluster bonus (leave to Artemis) |
| Composite Targeting Computer | Standard | total weapon tonnage **÷6** | **−1 to ALL** weapon types; **requires the core; mutually exclusive with the specialized modules** |

- Specialized module weight/crit = **max(2, ⌈that weapon family's tonnage ÷ ratio⌉)** — ratios ballistic **÷6**
  (heaviest; its −1 is the most valuable since ballistics have the fewest native accuracy options), missile
  **÷7**, energy **÷8** (lightest). The 2 t/2c floor is the per-module overhead that preserves "one specialized ▸
  Composite, several specialized ◂ Composite" (holds for realistic mixed loadouts up to ~30 t total; Composite ÷6
  widens that a little). **BV also scales with served weapons** (prices the premium).
- Module names keep "**& Recoil-Compensation / & Tracking**" as engineering *flavor only* — no extra mechanics (BT
  does not model mech-scale recoil; a forced movement-penalty proxy was dropped as counter-intuitive).
- **Efficiency relationship:** one specialized module (focused loadout) beats the Composite; several specialized
  modules (mixed loadout) lose to the Composite. Holds for realistic loadouts (focused >15 t → specialized; 2-type
  <30 t / 3-type <45 t → Composite).
- **Enhanced Combat Computer** — SHELVED for now (was to be the Advance do-everything apex; the name also collided
  with the §0.2 "Enhanced" tier).
- **Mountable on all unit types (decided 2026-07-31):** the whole CCS — C-2500 core, all three CC modules, and the
  Composite TC — carries the same entity flags as the canon Targeting Computer (`F_MEK_EQUIPMENT + F_TANK_EQUIPMENT +
  F_SUPPORT_TANK_EQUIPMENT + F_FIGHTER_EQUIPMENT`), so it is buildable on Meks, combat & support vehicles, and
  aerospace fighters. OS rejects Mek-exclusive systems; the "*one mech*" framing in §9.1 is thematic, not a
  construction restriction. `F_HEAVY_EQUIPMENT` (canon TC's support-vehicle weight-class marker) is the only TC flag
  not copied — add it if full parity is wanted. ⏳ playtest: the module/Composite −1 to-hit
  (`ComputeAttackerToHitMods`) and the variable tonnage/crit on non-Mek chassis are UNTESTED on vehicles/fighters.

### 9.3 Cross-system rules & tiers
- **Direct-fire stacking:** a direct-fire weapon may take **CCS module −1 + BCS network −1 = −2** total (allowed).
  The BCS-internal network-coordination cap (−1) still holds; the −2 is the BCS×CCS cross-system sum, reachable only
  on a B-2500 10+ turn with both cores mounted.
- **Tiers:** **Standard** = B-2500 Core, C-2500 Core, C3 Node, C3 Point, Guardian ECM, all three CC Modules,
  Composite Targeting Computer. **Improve** = the four "Improve X" modules. **Advance** = C-X280 Crow Nest, Raven
  CEWS, G-X100 Ghost Core, Demon. *(Cores/CC-modules at Standard extends the "C3 Node = Standard" ruling; ⏳ adjust
  if the cores should sit at Improve.)*

### 9.4 Implementation hooks
- **Reuse:** C3 (F_C3S/M/SBS/I @ MiscType 4589–4767), ECM (F_ECM/F_ANGEL_ECM @ 5992/6106), TAG (F_TAG), combined-EW
  pattern (createWatchdogECM/createNovaCEWS @ 6229/6271), TC accuracy (ComputeAttackerToHitMods:259) + Aimed-Shot
  mode, initiative/command (Player.getCommandConsoleBonus:740 / hasTCPCommandEquipment:915 / isEntityECMAffected:939),
  stealth-exemption precedent (TestMek:1381 Nova-CEWS null-sig exemption).
- **New wiring:** B-2500 per-turn coordination roll + ECM-suppression gate; Improve C3 Point focus-fire −1; Demon
  offensive to-hit debuff (crit-capable TAG); C-2500/module "requires core" gate; Composite⊥specialized rule;
  network cap raise (12→26); C-X280 pre-battle network lock.

### 9.5 Open (⏳)
Mechanics-remaining (best implemented test-driven). **2026-08-20 batch — 5.5 of these landed with unit tests
(compile + JUnit green); still NOT in-game playtested.** The enabling infra for the OS-gated changes: dedicated OS
markers `MiscTypeFlag.F_OS_BCS_MODULE` / `F_OS_C3_FOCUS_FIRE` and `WeaponTypeFlag.F_OS_BCS_MODULE` /
`F_OS_IMPROVE_C3_NODE` (the BCS modules otherwise reuse canon C3/ECM flags), so every change below is gated to OS gear
and leaves canon C3/ECM untouched.
- ~~B-2500 coordination roll — the **+2-initiative-on-12** branch~~ ✅ DONE 2026-07-23 (network −1 was already wired; +2 now wired + reported).
- ~~**Demon** per-turn to-hit debuff (+1/+2, doubled to +4 under friendly ECM, escalated on a Demon crit)~~ ✅ DONE
  2026-08-20. `Entity.demonHackedBy`/crit state (reset in `newRound`, mirrors Shrike) + `OSDemonHackingHandler`
  (records the hack + natural-9+ crit on the target) + `OSNetworkDesignators.demonHackPenalty` (+1/+2, ×2 capped at
  +4 when the hacked unit sits in a hostile Guardian/Angel ECM bubble) + a `ComputeToHit` hook. Test:
  `OSDemonHackingTest`.
- ~~**Improve C3 Point** focus-fire −1~~ ✅ DONE 2026-08-20 (**approach C — network-TAG-driven**). New MiscType
  `OSImproveC3Point` (boosted C3 slave `F_C3SBS` + `F_OS_C3_FOCUS_FIRE`); `OSNetworkDesignators.improveC3PointFocusFire`
  grants −1 to network units firing at a target the network has TAG'd, joined into the non-stacking cap. **NOTE:** the
  literal *built-in TAG* is deferred — modeled as network-TAG-driven (the OS C3 Node is itself a TAG source); upgrading
  to a single TAG-capable slave item needs the weapon-side boosted-C3-slave approach (would require `hasC3S()` to scan
  weapons). Test: `OSImproveC3PointFocusFireTest`.
- ~~**Network cap → 26** (company scale) + Improve C3 Node's 6-Point topology~~ ✅ DONE 2026-08-20. `WeaponTypeFlag.
  F_OS_IMPROVE_C3_NODE` distinguishes the Improve node; `calculateFreeC3Nodes` returns 6 slaves (vs 3) and
  `calculateFreeC3MNodes` 3 master links (vs 2) for it; `Entity.getC3NetworkNodeCap()` = `MAX_OS_C3_NODES` (26) for any
  OS Boosted-C3 master, wired into the `C3Util.connect` + `EquipChoicePanel` cap checks. Canon C3 keeps 12. **Interp:
  the Improve node = larger slots** (single Improve C3MM ≈28→cap 26). Test: `OSImproveC3NodeTopologyTest`.
- **Advance-core behaviors:** ~~Crow Nest **full +2 command**~~ ✅ DONE 2026-08-20 (`getBcsCoordinationInitBonus`,
  test `OSBattleComputerInitiativeTest#testCrowNestFullPlus2Command`); ~~Ghost **stealth-system coexistence**~~ ✅
  satisfied by construction 2026-08-20 (Ghost carries only ECM — no C3/C3i/probe — so it trips none of the
  null-sig/Chameleon-LPS exclusions). **Remaining (see §9.5 follow-up):** Crow Nest pre-battle C3/Raven network lock +
  its integrated C3-Node; Raven C3i-style 6-unit egalitarian net + built-in Light TAG.
- ~~**BCS module → B-2500 core prerequisite**~~ ✅ DONE 2026-08-20. OS BCS modules (C3 Node/Point, OS ECM suites,
  Demon) carry `F_OS_BCS_MODULE`; `TestMek` flags a module without an `F_OS_BATTLE_COMPUTER` core as illegal (the
  Advance cores do not host modules). Canon C3/ECM is unmarked → never gated. Test: `OSBattleComputerModuleLegalityTest`.
- Exact per-module BV factors; Enhanced Combat Computer revival + rename. ~~optional Round-Report line for the
  coordination roll~~ ✅ DONE 2026-07-23 (initiative-report line, double-blind aware).
- ~~**B-2500 constant +1 initiative** currently only applies through the TCP-implant path — make it grant standalone~~
  ✅ DONE 2026-08-20 (`getBcsCoordinationInitBonus` now returns the constant +1 for any active, non-ECM-jammed B-2500,
  bumped to +2 on a coordination roll of 12; Crow Nest gives +2). Test: `OSBattleComputerInitiativeTest`.
- ~~**Network Target Designators (§9.6):** Kestrel −1, Shrike −1/−3 crit, Lodestar beacon pod, Lodestar LRM
  indirect-fire enable, and the non-stacking network-coordination cap (Kestrel/Shrike/B-2500)~~ ✅ DONE 2026-08-01
  (see §9.6). Improve C3 Point focus-fire −1 now routes through `OSNetworkDesignators.networkCoordinationToHit` and
  joins the cap (2026-08-20). All §9.6 mechanics remain UNTESTED in-game.

### 9.6 OS Network Target Designators — Kestrel / Shrike / Lodestar (added 2026-07-31)

A BCS-adjacent sub-family of C3-network target designators. Each is **dead weight unless the mounting / firing
unit is in an active OS C3/BCS network** — their entire value is network-shared targeting data. Two are
TAG-derived designator devices carried on a unit; the third is a Narc-beacon munition.

**Status (2026-08-01): MECHANICS IMPLEMENTED — UNTESTED in-game.** Kestrel −1 direct-fire and Shrike −1/−3 are
wired in `ComputeToHit` (via `weapons/c3/OSNetworkDesignators`); Shrike records its designation + natural-9+ crit
on the target through a custom `ShrikeTAGHandler`; Lodestar is coded as an OS **Munin (iNarc) beacon munition**
(`M_LODESTAR` → `INarcPod.LODESTAR`) whose beacon-in-range path feeds the Kestrel −1. The Lodestar **LRM
indirect-fire enable** and the non-stacking **network-coordination cap** (Kestrel/Shrike/B-2500 share one −1)
are also wired (2026-08-01). All mechanics landed; **UNTESTED in-game.**

| Item | Tier | t / crit | BV | Cost | Role |
|---|---|---|---|---|---|
| Kestrel Network Target Designator | Improve | 4 / 3 | 130 | 200,000 | network −1 direct-fire vs a designated target + Lodestar-enabled LRM indirect fire |
| Shrike Combat Designator | Enhanced | 3 / 2 | 110 | 320,000 | crit-capable TAG: network −1 (−3 on crit) vs a designated target |
| Lodestar Guidance Beacon | Improve | Munin (iNarc) pod, 4 shots | — | 12,000 | `M_LODESTAR` beacon that plants the remote lock a networked Kestrel reads |

**Kestrel Network Target Designator (Improve).** A TAG-mode designator. While its unit is in an active C3/BCS
network **and** either (a) it holds LOS to the designated target, or (b) a **Lodestar beacon** is attached to the
target and the target is within the Kestrel's own range, the **whole network gains −1 to-hit against that target
with all direct-fire weapons**. The Lodestar path additionally grants the network **LRM indirect-fire
capability** against the beaconed target (the beacon is the remote lock; no spotter LOS needed). Kestrel carries
no self to-hit modifier — the value is purely the shared network reading.
> *Design note:* this **supersedes** the earlier "network reads the target's range brackets at close range"
> sketch. Finalized 2026-07-31 as a flat **−1 direct-fire + Lodestar LRM-indirect enable** (the OSKestrelDesignator
> Javadoc has been updated to match).

**Shrike Combat Designator (Enhanced).** A crit-capable TAG. On a successful designation, every same-C3-network
unit attacking that target **this turn** gets **−1 to-hit**, deepened to **−3** when the designation roll is a
critical (natural 9+). Independent of Kestrel/Lodestar (no beacon needed). Dead weight outside a network.

**Lodestar Guidance Beacon (Narc munition).** A **special beacon pod fired from the OS Narc / Munin launcher**
— it reuses the existing OS beacon-ammo family (see `AmmoType.makeOSBeaconAmmo`, the `OSNarcPods` / `OSMunin*`
line, `AmmoType.java`). On a hit it attaches to the target like any Narc pod. It does nothing on its own; it is
the **remote lock a networked Kestrel consumes**: units in a C3 network **containing a Kestrel NTD** gain LRM
indirect fire against the beaconed target, and while the beacon is within that Kestrel's range the network gets
the −1 direct-fire reading even without Kestrel LOS. **Resolved params (2026-08-01):** a new `Munitions.M_LODESTAR`
fired from the OS **Munin** (iNarc) launcher; on hit it attaches an `INarcPod.LODESTAR` (team-owned, persists until
removed, like any Narc pod); 4 shots / 12,000 C-bills. The Kestrel beacon-in-range −1 reads it via
`OSNetworkDesignators.hasNetworkKestrelPaint`. **Still TODO:** the LRM indirect-fire enable (see §9.5).

**Relationships & anti-stack.**
- Kestrel + Lodestar = the *information / indirect* combo (reach + −1 direct-fire without LOS). Shrike = the
  *burst direct-fire* combo (−1/−3 this turn, driven by the Shrike unit's own designation). Separate paths; a
  network could field both.
- ⏳ **Stacking rule to confirm:** the Kestrel/Lodestar network −1 and the Shrike network −1 are both "network
  to-hit vs a designated target." Proposed: both fall under the §9.1 **BCS network-coordination −1 cap** (do not
  stack with each other, nor with the B-2500 coordination −1 / Improve C3 Point focus-fire −1). A direct-fire
  weapon may still add a CCS module −1 on top (§9.3 cross-system −2 ceiling).
- **ECM:** as network-coordination effects, all of these are **ECM-suppressible** like the rest of the BCS
  (§9.1), pending the mechanics pass.

**Implementation (landed 2026-08-01 — compiles + AmmoType/EquipmentType tests pass; UNTESTED in-game).**
- **Kestrel −1 direct-fire ✅:** passive — `ComputeToHit` calls `OSNetworkDesignators.hasNetworkKestrelPaint`
  (some unit on the attacker's active C3 net, incl. the attacker, mounts an operational Kestrel that is in range
  of the target and either has LOS or reads a friendly Lodestar beacon). Gated off indirect + artillery.
- **Shrike −1/−3 ✅:** `ShrikeTAGHandler` (a `TAGHandler` subclass) records the designation + `roll ≥ 9` crit on
  the target (`Entity.shrikeDesignatedBy` / `shrikeDesignationCrit`, reset in `newRound`); `ComputeToHit` reads it
  via `OSNetworkDesignators.shrikeToHitBonus` (−1, or −3 on crit) for same-network attackers.
- **Lodestar pod ✅:** `Munitions.M_LODESTAR` (appended to keep ordinals stable) → `INarcPod.LODESTAR`, attached
  by `NarcHandler`; ammo `createOSLodestarAmmo` (OS Munin/iNarc, 4 shots, 12,000). Detected by the Kestrel
  beacon-in-range path.
- **Kestrel/Lodestar LRM indirect enable ✅ (2026-08-01):** in the `ComputeToHit` indirect spotter block, an LRM /
  LRM-IMP / MML / NLRM attack whose target carries a friendly Lodestar beacon (with a Kestrel on the attacker's
  network in range) **self-spots** — `spotter = te; narcSpotter = true` (mirrors the Narc self-spot fallback), so
  indirect fire is legal without a normal spotter. ECM-suppressible (skipped when the target is ECM-affected).
- **Anti-stack network-coordination cap ✅ (2026-08-01):** the Kestrel −1, Shrike −1/−3 and B-2500 coordination −1
  are now a single non-stacking bonus — `OSNetworkDesignators.networkCoordinationToHit` returns only the **deepest**
  of them (applied once in `ComputeToHit`). The B-2500 −1 was moved out of `ComputeAttackerToHitMods` into this
  consolidated computation. A CCS module −1 (fire control) still stacks on top (§9.3: direct-fire may reach −2).
  *(Improve C3 Point focus-fire −1 has no class yet, so it is not part of the cap until it is built; when added it
  should route through `networkCoordinationToHit`.)*

## 10. OS design saves — cross-device import (added 2026-07-19)

My custom OS unit designs are version-controlled in **`development/os-designs/`** (27 `.mtf` files as of
2026-07-19). MegaMek/MegaMekLab actually *read* them from **`megamek/userdata/data/mekfiles/`**, which is
git-ignored (`.gitignore` → `megamek/userdata/**`), so the tracked copy under `development/` is the source of truth
that travels with this repo. Import = copy them from `development/os-designs/` into the userdata mekfiles folder.

**Import on another device (Windows / PowerShell), run from the megamek repo root:**

```powershell
# 1. Get the latest branch + design files
git checkout au-0.50.12
git pull origin au-0.50.12

# 2. Copy the tracked designs into the (git-ignored) userdata folder MML/MM loads from
New-Item -ItemType Directory -Force "megamek\userdata\data\mekfiles" | Out-Null
Copy-Item "development\os-designs\*.mtf" "megamek\userdata\data\mekfiles\" -Force

# 3. Rebuild + launch MegaMekLab so it picks up this fork's equipment, then open the designs
cd ..\megameklab
.\gradlew.bat clean run
```

macOS/Linux equivalent for step 2: `mkdir -p megamek/userdata/data/mekfiles && cp development/os-designs/*.mtf
megamek/userdata/data/mekfiles/`.

**Sync new/edited designs back:** copy them the other direction and commit —
`Copy-Item "megamek\userdata\data\mekfiles\*.mtf" "development\os-designs\" -Force`, then
`git add development/os-designs && git commit`. (The tracked `development/os-designs/` copy is what's shared; the
`userdata/` copy stays local and git-ignored.)

## 11. OS Actuator & Motive Systems — AES-I & AMS-I (design 2026-08-06; IMPLEMENTED 2026-08-09 — compiles + equipment tests pass, NOT playtested; see dev log)

OS Improve-tier takes on two canon "system enhancement" devices. Both are **Improve tier**: `TechBase.OUTER_SPHERE`,
rating **E**, `ISAdvancement 2900/2930/2960`, static **STANDARD**, `omniFixedOnly`. Neither is a plain stat-reskin —
the AES is **reconceived as a mobility/handling system** (see below). **Design only; no code yet.**

### 11.1 Improved Armored Motive System (AMS-I) — combat/support VEHICLE, defensive

> ⚠️ This is the **Armored Motive System** (anti-motive-crit), NOT the Anti-Missile System.

| Field | Value | vs canon |
|---|---|---|
| Internal name | `OSImprovedArmoredMotiveSystem` (+ alias `Legion Improved Armored Motive System`) | — |
| Flags | `F_ARMORED_MOTIVE_SYSTEM` + `F_TANK_EQUIPMENT` + `F_SUPPORT_TANK_EQUIPMENT` | same (not Mek-ised, per OS-not-Mek-exclusive) |
| Weight | vehicle tonnage × **0.10** | canon IS 0.15 / Clan 0.10 → Improve −weight (matches Clan) |
| Crit / tank slots | **0** (chassis mod) | same |
| Effect | **−2 to the motive-system damage roll** (`TWGameManager` `hasWorkingMisc(F_ARMORED_MOTIVE_SYSTEM)`) | same (Improve keeps performance) |
| Cost / BV | AMS-tonnage × **120,000** C-bill / BV **0** | canon ×100k (slight OS premium) |
| Tech | OUTER_SPHERE / E / 2900·2930·2960 / STANDARD / avail F·E·D·D | canon E / ADVANCED / 3071 |

### 11.2 Improved Actuator Enhancement System (AES-I) — MEK ONLY, mobility/handling

**Reconception:** canon AES gives a static per-limb −1 to weapon + physical attacks. The OS AES-I is instead a
**whole-Mek actuator/handling system** — it steadies gunnery at speed and muscles through the movement penalties of
heavy gear. **Mek only** (no vehicles/aero — decision 1).

| Field | Value | Note |
|---|---|---|
| Internal name | `OSImprovedAES` (+ alias `Legion Improved Actuator Enhancement System`), short **AES-I** | — |
| Flag | **NEW `F_OS_AES`** + `F_MEK_EQUIPMENT` | distinct from canon `F_ACTUATOR_ENHANCEMENT_SYSTEM` so it triggers NONE of the canon per-limb/physical logic, the AES⊥TC/⊥MASC validator, or `hasFunctionalArmAES` |
| **Install model** | **ONE chassis-wide install per Mek**, no arm/leg requirement | ⚠️ CHANGED from canon per-limb — a consequence of the whole-unit effect |
| Weight | mek tonnage × **0.05** (round half-ton); 50t → 2.5t | proposal |
| Crit | weight-class total: Light 1 / Med 2 / Heavy 3 / Assault 4, placed freely | much cheaper than canon (canon was per-limb) |
| Cost / BV | mek tonnage × **4,000** C-bill / BV **TBD** (modest) | tunable |
| Tech | OUTER_SPHERE / E / 2900·2930·2960 / STANDARD / avail F·E·D·D | Improve tier |

**Effects:**
- **(A) To-hit:** **−1 to the attacker's movement-based to-hit modifier when the Mek RAN or JUMPED** (offsets the
  high-speed firing penalty; deliberately small). Walking unaffected. Hook: `ComputeAttackerToHitMods` (add near the
  canon-AES block), gated on `F_OS_AES` + movement type RUN/JUMP.
- **(B) MP offset:** **negates the MP penalty from bulky armour/equipment** — **Hardened Armor** (−1 walk/run) and
  **Modular Armor** (−1 jump). Hooks: suppress `Mek.hardenedArmorMPReduction()` and the modular-armor jump penalty
  when `F_OS_AES` is present. *(Optional future extension: Medium Shield −1 jump — NOT committed.)*
- **Rationale:** enhanced actuators = "a heavy/fast Mek still runs and shoots well." Only offsets **physical-load**
  penalties from equipment — deliberately NOT heat, combat damage (leg crits), or environmental penalties.

**Exclusions: NONE** — compatible with Targeting Computer, BCS (B-series), CCS (C-series), MASC, TSM. Rationale: as a
mobility/handling system (not fire control), the canon "AES⊥TC / AES⊥MASC" aiming-conflict rationale no longer
applies; decision 3 also requires no BCS/CCS conflict. *(MASC compatibility = confirm.)*

**Balance note:** AES-I −1 (run/jump) + a Targeting Computer −1 (always) = −2 to-hit when running — conditional, accepted.

**Coding TODO (when we build it):** new `F_OS_AES` flag in `MiscTypeFlag`; `createOSImprovedAES()` in `MiscType`;
`EquipmentTypeLookup.OS_IMPROVED_AES`; to-hit hook in `ComputeAttackerToHitMods`; MP-offset hooks in the Mek MP path;
`createOSImprovedArmoredMotiveSystem()` for AMS-I (pure stat item, reuses the existing `F_ARMORED_MOTIVE_SYSTEM`
mechanic — no engine work).

---

## 12. 集束激光系 + 高能激光系 modular architecture (added 2026-11-08, design only, no code)

**Supersedes** the 2026-11-07 HPER Laser + PLM/ACJ/HSM proposal. The new architecture splits what was a single
"异种集束激光系" (Binary/Trinary/Hyper family) into **two independent technology lines**, with modular components.

Reference doc: `OS_WEAPONS_VALUES_AND_MECHANICS.md` → "📐 2026-11-08 架构重构决议".

### 12.1 Scope summary

- **集束激光系** (modular Advance tier medium-range platform):
  - Base weapons (Resonance stripped): Binary Laser System, Trinary Laser System
  - 3 optional modules (all 2t/2c, Advance, TR F, 3060/3070/3080):
    - **Resonance Module (RM)**: ×1.30/1.50 vs standard armor, +2/+4 extra heat on trigger
    - **Laser Energy Modulator (LEM)**: REL-effect — bypasses special-armor damage reductions
    - **Laser Energy Capacitor (LEC)**: charge-then-fire for +5 dmg / +5 heat, explosive
  - Compatibility: RM ⊥ LEM (both modify optics); LEC compatible with either
- **高能激光系** (Experimental tier, 3 variants — 2026-11-13 refinement):
  - **Large HPER Laser (base)** — `OSLargeHPERLaser` (existing, base variant): 28 dmg / 32 heat / 12/24/36/50
  - **Large HPER Laser Extended** — `OSLargeHPERLaserExtended` (new): 24 dmg / 28 heat / **14/28/42/60** (延伸射程 + 降功率)
  - **Large HPER Laser Close** — `OSLargeHPERLaserClose` (new, 10t/7c): 36 dmg / 32 heat / **8/16/24/32** (近距 punch,更强发射源)
  - **Mandatory** components for all 3 variants: HSM (Hyper Stabilization Module, 2t/2c) + C-2500 Combat Computer Core (1t/2c)
  - **Optional** component: CCS Energy FCM Module (additional −1 to-hit, uses §9.2 infrastructure)
  - **NEW signature (replaces range-based inherent precision)**: **BCS network-activated precision** —
    - **ER**: −1 to-hit **at all brackets** when host is on active BCS network
    - **EXR**: Long −1 / Extreme −2 when networked
    - **Heavy**: Short −2 / Medium −1 when networked
    - **Not networked** = **no precision bonus** (standard BT range penalties apply)
- **Deletions**: `OSERBinaryLaserSystem`, `OSERTrinaryLaserSystem` (long-range niche absorbed by HPER Laser)
- **Deferred**: `OSHyperPPC` repositioning (future → Heavy PPC's super-heavy mech evolution, parallel to Improve
  Heavy Gauss Rifle — not an Experimental-tier Hyper-laser peer)
- **Superseded**: 2026-11-07 PLM and ACJ designs (PLM replaced by LEC; ACJ replaced by LEM)

### 12.2 Lore/narrative justification

Two canon lineages, cleanly separated:
- **集束激光** = multi-barrel coherent resonance, indigenous RoOS tech, Advance tier, OS "modular + serviceable"
  design philosophy fully realized through 3-module system
- **高能激光** (2026-11-13 refinement): no longer "naval laser micro-ization". **New lineage**:
  HPER Laser is developed from **OSR's Binary multi-barrel coherent laser system + Heavy laser craftsmanship** as the
  **最新锐反 Ascended 能量武器** (latest anti-Ascended energy weapon). Its combat purpose is to **leverage OSR's
  advanced C3 system and BCS (Battle Computer System) coordination to maximize long-range firepower**, suppressing
  **The Ascended's mass-deployed drone mechs and vehicles** (drone swarm doctrine).
  - This narrative pivot replaces the earlier "naval → mech miniaturization" angle. The weapon is now an **indigenous
    OSR synthesis** of two already-indigenous OSR laser lines (Binary + Heavy).
  - The **precision bonus is NO LONGER inherent** to the weapon — it is an **OSR network coordination product**.
    HPER Laser is a **network amplifier, not an independent sniper rifle**, by design.
  - Canon asymmetry note (still relevant for Hyper PPC positioning): sub-capital lasers exist in canon BT (SCL/1-3,
    Word of Blake 3073), but **sub-capital PPCs do NOT exist in canon** — PPC miniaturization was historically
    harder than laser miniaturization. This supports **Hyper PPC taking a different path** (= Heavy PPC super-heavy
    mech evolution, parallel to Improve Heavy Gauss Rifle) rather than being an Experimental Hyper-laser peer.

### 12.3 Compatibility matrix (summary)

| Build | vs Standard armor | vs Special (HHFL ×0.4) armor | Role |
|---|---|---|---|
| Binary base | 16 | 6.4 | Neutral platform |
| Binary + RM | **21** (×1.30) | 6.4 (削减照常) | Anti-standard specialist |
| Binary + LEM | 16 | **16** (bypass) | Anti-elite specialist |
| Binary + LEC (burst) | 21 (16 + 5) | 11.4 (6.4 + 5) | Tempo burst |
| Binary + RM + LEC | **26** burst | 11.4 burst | Anti-std burst |
| Binary + LEM + LEC | 21 burst | **21** burst | Anti-elite burst |
| Binary + RM + LEM | **INVALID** (optics mutex) | — | — |

Trinary scales similarly at 24 dmg base.

### 12.4 HPER Laser 3-variant system cost (2026-11-13 refinement)

Per-variant breakdown (武器 + mandatory HSM 2t/2c + C-2500 1t/2c = **+3t/+4c** 必需堆):

| Variant | 武器 t/c | 武器 BV | 系统总 t/c | 系统 WSC_t | 系统 BV (必需堆) | BCS 精度 |
|---|---|---|---|---|---|---|
| **ER** | 8/6 | 900 | **11/10** | 27 | ~1000 | −1 全距离 (入网) |
| **EXR** | 8/6 | 780 | **11/10** | 25 | ~880 | Long −1 / Ext −2 (入网) |
| **Heavy** | 10/7 | 1050 | **13/11** | 29 | ~1150 | Short −2 / Med −1 (入网) |

Optional Energy FCM: +~1t / 1c / ~80 BV → **full system 12-14t / 11-12c / ~960-1230 BV**

Natural chassis lockout:
- **ER / EXR**: 80t+ assault/superheavy mechs (11t base + DHS)
- **Heavy**: **90t+ super-heavy assault only** (13t base + DHS + BV premium)

WSC analysis summary (期望伤 adjusted for BCS activation +~20%):

| Variant | No-net t/dmg | **BCS activated t/dmg** | BV/WSC_t | 对标 |
|---|---|---|---|---|
| ER | 0.96 | **0.80** | 33.3 | ≈ Enhanced ER PPC (ENH, 0.75) |
| EXR | 1.04 | **0.87** | 31.2 | ≈ Enhanced Gauss Rifle (ENH, 0.83) |
| Heavy | 0.81 | **0.67** | 36.2 | **全文档最吨效**(受 32 hex max range + BCS 必需 双约束) |

### 12.5 Implementation route (coding phases)

| Phase | Scope | Est. complexity |
|---|---|---|
| **P0** (prerequisite) | **MML Validation UI Phase A** — invalid Critical Slots highlighted red + tooltip explains error (see §13). Without this UX, every linking-dependent OS component below (RM/LEM/LEC/HSM/C-2500) will produce silent "unit invalid" errors that are impossible to diagnose. Doubles as vanilla QoL (unlinked Artemis, missing C3, ammo-without-launcher all become visible) | Low-Medium |
| **P1** | New 3 MiscType modules + flags (`F_OS_LASER_RESONANCE` / `F_OS_LASER_EM_MODULATOR` / `F_OS_LASER_ENERGY_CAPACITOR`); mount constraints | Medium |
| **P2** | Binary/Trinary handler: strip Resonance from base, add mount-based trigger (fires ×1.30/1.50 only if host weapon has RM mounted) | Medium |
| **P3** | LEM handler (bypasses `TWDamageManager` reduction map for RM-flagged attacks); LEC handler (charge state, extends PPCCapacitorHandler pattern) | Medium-high |
| **P4** | HPER Laser 3-variant system: see breakdown below | Medium-high |
| **P4a** | New weapon classes: `OSLargeHPERLaserExtended` (24/28, 14/28/42/60 range) + `OSLargeHPERLaserClose` (36/32 @ 10t/7c, 8/16/24/32 range); reuse `OSLargeHPERLaser` base class's instability/HSM/C-2500 machinery | Low |
| **P4b** | Remove `−1` inner precision from existing HPER Laser; add **BCS network condition check + per-variant precision block** to `ComputeToHit` (ER: −1 all brackets / EXR: Long −1 Ext −2 / Heavy: Short −2 Med −1). Reuse §9.1 BCS network detection + §9.6 `OSNetworkDesignators.networkCoordinationToHit` pattern | Medium |
| **P4c** | Mandatory-component gate in `TestMek`: if no HSM AND no C-2500 core → **HPER Laser (any variant) illegal construction** (not firing-time soft lockout, per §12.6 decision) | Medium |
| **P4d** | HSM compatibility extension: current HSM spec lists only `OSLargeHPERLaser` + `OSHyperPPC` as compatible; add EXR and Heavy variants to compat list | Low |
| **P4e** | `equipmentmessages.properties` info updates: new "Binary + Heavy hybrid anti-Ascended" narrative text for all 3 HPER Laser variants + HSM | Low |
| **P5** | Delete `OSERBinaryLaserSystem` / `OSERTrinaryLaserSystem`; register `addLookupName` for save-compat; compile + MML lint + playtest | Low |

### 12.6 Resolved implementation decisions (2026-11-17)

Four previously-open questions resolved in a joint design session; all align with existing Artemis / PPC
Capacitor precedent, so no new mechanics are invented.

- **Q1 ✅ Mandatory component gate → construction-time** (`TestMek.correctCriticals`), mirroring Artemis's
  one-to-one linking enforcement pattern (`TestEntity.java:1985-2006`). If a design can't fire the weapon, it
  shouldn't be able to field it. **Coupled decision**: pair this gate with **MML Validation UI Phase A**
  (new §13) so illegal components are *visibly flagged* in the Critical Slots view, not just reported as a
  single "invalid" label at the status bar. §13 Phase A is a prerequisite for §12 playtesting.
- **Q2 ✅ LEC charge state → reuse PPC Capacitor model**. `Mounted.chargeState` (`ChargeLevel` three-state) +
  new `MODE_LEC_CHARGED` mode string + `newRound` tick, all mirroring `PPCCapacitorHandler` / Bombast Laser
  precedent in `Mounted.java:121 / :447-450 / :2365-2377`. LEC handler extends `PPCCapacitorHandler` pattern.
- **Q3 ✅ RM trigger detection → `weapon.getLinkedBy()` one-to-one linking (Artemis pattern)**. Investigation
  complete; 7 implementation touchpoints identified, all with Artemis precedent (see §12.8). **Sub-decision**:
  tag Binary/Trinary with a new weapon flag `F_OS_LASER_RESONANCE_COMPATIBLE` rather than hard-coding the two
  classes in RM's linkable predicate — future-proof for additional 集束激光系 weapons.
- **Q4 ✅ Modular BV bookkeeping** (details in `OS_WEAPONS_VALUES_AND_MECHANICS.md` §2.1-§2.3):
  - **RM**: flat **+80 BV** on the system (uniform-distribution bonus — only ~60% of targets have standard
    armor, so lump-sum pricing reflects conditional expectation; `BVCalculator.java:863-878` has the Artemis
    flat-branch precedent)
  - **LEM**: weapon BV **×1.15** multiplier + flat **+30 BV** module cost (rare-but-decisive bonus against
    special armor; multiplier captures the "wins engagement vs elite target" asymmetry, analogous to Artemis's
    ×1.20 multiplier but scaled down because LEM only triggers against ~30% of targets)
  - **LEC**: flat **+60 BV** (periodic bonus, expected ~5 charged shots over a 10-turn fight → ~+25 cumulative
    damage, worth ~+15% of base weapon BV; explosion risk not deducted, consistent with canon Gauss / ammo BV
    treatment)

### 12.7 Implementation touchpoint checklist (RM/LEM/LEC; 7 layers, all Artemis precedent)

Per Q3 investigation, every linking layer needed by RM/LEM/LEC already has an Artemis equivalent to mirror.
Listed in dependency order (don't code touchpoint N before N-1 is in place):

| # | Layer | File:line (Artemis precedent) | RM/LEM/LEC-specific work |
|---|---|---|---|
| 1 | **Definition** | `MiscType.java` (`createArtemis` family) | New `F_OS_LASER_RESONANCE` / `F_OS_LASER_EM_MODULATOR` / `F_OS_LASER_ENERGY_CAPACITOR` flags + `createOSResonanceModule/EMModulator/EnergyCapacitor` constructors. Also: new weapon flag `F_OS_LASER_RESONANCE_COMPATIBLE` on Binary/Trinary |
| 2 | **MTF load** | `MekFileParser.java:372-531` (7 linkable-flag branches) | Add 1-3 branches: scan unlinked 集束 lasers (`F_OS_LASER_RESONANCE_COMPATIBLE`) + linkable RM/LEM/LEC MiscTypes, call `mWeapon.setLinked(mount)` |
| 3 | **BLK save/load** | `BLKFile.java:418, :1043, :1102` | Generic to all linking — **no change needed** |
| 4 | **BV calculation** | `BVCalculator.java:863-878` (Artemis flag branches) | Add 3 branches: RM → flat +80; LEM → weapon ×1.15 + flat +30; LEC → flat +60 |
| 5 | **Firing handler** | `PPCHandler.java` + new `OSBinaryLaserHandler` / `OSTrinaryLaserHandler` | Query `weapon.getLinkedBy()` for RM/LEM flags; apply Resonance ×1.30/×1.50 vs standard armor only (RM); bypass special-armor reduction map (LEM); +5 damage if `ChargeLevel.CHARGED` (LEC) |
| 6 | **Construction validation** | `TestEntity.java:1985-2006` (Artemis pairing) | New checks: RM/LEM/LEC must be same location as linked weapon; RM ⊥ LEM (one weapon's linkedBy chain can't contain both flags); HPER Laser variant without HSM + C-2500 → illegal |
| 7 | **MML UI** | `CritCellUtil.java:105-126` (type-based coloring) | Covered by §13 Phase A — invalid cells highlighted red + tooltip explains error |

### 12.8 Relationship to other OS systems

- **CCS (§9.2)**: HPER Laser's mandatory C-2500 core + optional Energy FCM module exercises the existing CCS
  infrastructure. No new CCS work needed; just adds HPER Laser to the list of weapons that can host an
  Energy FCM linking.
- **HSM (2026-11-07 design, retained)**: already specced at 2t/2c, Advance TR F SL ADVANCED, intro 3045/3050/3055.
  Flag `F_OS_HSM` can stay in the current spec; semantic change is "optional → mandatory" for HPER Laser
  (enforced at `TestMek` construction).
- **PLM / ACJ**: **DELETED from plan**. Any historical references in this plan doc or in `OS_WEAPONS_VALUES_AND_MECHANICS.md`
  should treat them as superseded (not implemented in code).

---

## 13. MML Validation UI enhancement (Phase A+B implementation: 2026-12-23)

**Status**: Phase A+B source implemented together per user confirmation. Independent JDK 21 compilation
and 10 focused JUnit tests pass. The missing mm-data junction was restored later on 2026-12-23; formal Gradle compilation/classes
and startup data staging now pass for MM/MML/MHQ. In-app acceptance is still pending; see the
2026-12-23 continuation in the development log. The latest palette revision passes all 11 MML UI tests
through Gradle, excluding checkstyleMain due to existing ForbiddenWords violations in two unchanged files.
Not yet a playtest sign-off for §12.

### 13.1 Shared equipment styling (Phase B, expanded scope)

Equipment database, mounted/unallocated lists and critical slots use the same flag/type-based category:

| 类别 | 配色 | 色值 |
|---|---|---|
| 能量武器、独立 TAG 及能量增强组件（PPC 电容器、Laser Insulator、RISC Pulse Module） | 稍深蓝色 | `#398BC4` |
| AMS、Laser AMS 及 AMS 弹药 | 深红色 | `#A32D3D` |
| 弹道武器 | 紫色 | `#9B6DCC` |
| 导弹武器及火控（Artemis、Apollo、Diana、Orion） | 绿色 | `#70B85B` |
| 炮击武器（含 Arrow IV、炮击炮） | 橙色 | `#E89B3F` |
| 近战武器 | 黄色 | `#E4C84F` |
| 感官增强电子设备（探针、传感器、成像仪、雷达） | 亮蓝色 | `#75CFFF` |
| 特殊组件（DDS／EARS 等）及其他电子设备 | 紫色 | `#9B6DCC` |
| Targeting Computer、C3、OS B-2500／C-2500 全系列 | 橙红色 | `#E86B4A` |
| ECM（不含 B-2500／C3 套件） | 橙色 | `#E89B3F` |
| Engine 系统槽位 | 黄色 | `#E4C84F` |
| Sensors 系统槽位 | 黄红色 | `#ECA052` |
| Life Support 系统槽位 | 淡灰色 | `#C5CBD3` |
| Cockpit 系统槽位 | 亮黄色 | `#F4E45C` |
| 散热器／冷却组件 | 灰色 | `#929AA6` |
| 机动增强、Gyro、手臂／手部／髋部／腿部／脚部执行器、非内置 CASE | 偏绿青蓝 | `#43B8AD` |
| Jump Jet | 深绿色 | `#287D46` |
| 模块装甲 | 亮紫色 | `#D17AFF` |
| 装甲 floating critical | 红色 | `#D65252` |
| 内构 floating critical | 紫深蓝色 | `#6257B8` |
| 弹药 | 随对应武器类别 | 复用能量／弹道／导弹／炮击色 |
| 无法归入武器类别的其他弹药 | 沙色 | `#C2AD77` |
| 其他装备 | 灰色 | `#929AA6` |

Final palette revised 2026-12-23 per user feedback; artillery orange supersedes the initial yellow request.
Structure criticals now use deep violet-blue (#6257B8) to distinguish them from ballistic weapons (#9B6DCC).
Mek system slots use system IDs rather than EquipmentType; unspecified systems retain their existing colors.
Integral Clan/OS CASE remains neutral. Ammunition follows its registered weapon family (including cruise missile
artillery and energy-weapon ammunition), with declared ammo categories as fallback for ambiguous/unmatched families.
Coolant pods use cooling gray. Targeting computers, C3 and the entire B-2500/C-2500 families take precedence
over weapon-specific enhancement and ECM colors (including B-2500 ECM modules and Nova CEWS).
Other ECM suites take precedence over their probe functions. System Sensors use amber, while additional
probes/improved sensors retain light blue. Weapon enhancements reuse their compatible weapon category even
in the equipment database or while unallocated; no valid attachment is required for their category color.

Use a category stripe and subtle theme-relative background tint, not colored text. Preserve selection
foreground/background. Category accents and invalid outline are configurable in Settings → Colors.

Record sheets now reuse this palette for standard inventory rows and Mek critical slots, using white-relative
tints, narrow stripes and the existing black text. The existing print color option controls the feature:
All enables category bands; Logo Only and B&W omit them. Armor/structure diagrams retain their existing styling.
MML and Mek record-sheet engine slots share display-only names: type + Fusion + technology base,
e.g. Standard Fusion (IS), XL Fusion (Clan), Improve XL Fusion (OS). Non-fusion power plants retain their actual
type rather than being labeled Fusion. Technology follows the engine, not the chassis; raw system identifiers
and unit-file engine names are unchanged. Standalone TAG uses energy blue; C3/BCS with built-in TAG retains
the targeting/network category. AMS (including laser AMS) and its ammunition use a separate deep-red category.
Full-sheet color/B&W, engine-name and existing hit-pip tests pass (19 focused tests including the UI suite).

### 13.2 Equipment findings and invalid outline (Phase A)

- `TestEntity.correctEntityDetailed(StringBuffer, List<ValidationFinding>)` runs the existing validator
  and adds `ValidationFinding(Mounted<?> target, String message)` at known equipment checks. No text/name
  matching. Existing verdicts and report text remain unchanged, including canon legality exemptions.
- MML caches findings by weak mount identity, refreshes them with StatusBar, and repaints the editor.
- Invalid mounts retain their category colors, receive a separate `#E53935` outline and escaped error
  tooltip alongside existing equipment information. Sorting/reordered table columns use model indices.
- Current coverage: Mek allocation/slot count, location restrictions, tech level/intro year, per-misc
  checks, Artemis/Apollo, PPC capacitors, laser insulators/RISC pulse modules, OS CCS/BCS prerequisites
  and selected cross-component conflicts. Whole-unit and unattributed aggregate errors stay in the status
  report. This is an extensible per-equipment API, not complete attribution of every construction rule.
- Future §12 construction gates must call `reportEquipmentError` with the affected mount(s).

### 13.3 Phase C — Right-click repair suggestions (deferred)

Still deferred until A+B are validated in the running application. No automatic repair behavior added.

### 13.4 Remaining acceptance

mm-data and normal composite compilation/data staging are restored. MML UI tests now pass through Gradle
with checkstyleMain excluded; existing ForbiddenWords violations remain in BMStructureTab and UnitUtil.
MM verifier tests have only been run through the standalone JUnit path. Verify drag/drop, removing/replacing equipment,
multiple editors, light/dark themes, selected rows, scaled fonts and error-clearing behavior in-app.

---

## 14. Laser Family Rework (added 2026-11-17, design only, no code)

**Scope**: 6-block overhaul of the OS laser lineup. Full design draft + rationale in
`OS_LASER_REWORK_DRAFT.md`; this section is a scope index + implementation phasing only. Target state
numbers for all affected weapons: see `OS_WEAPONS_POST_REWORK_SNAPSHOT.md`.

### 14.1 Scope index

| Block | Summary |
|---|---|
| **A** Heavy / Heavy Pulse 分化 | Heavy Laser 保持 canon dmg-for-range/precision/heat 曲线;Heavy Pulse 新加 **UAC-style 双发机制** (single-roll double-tap, nat 2 jam, mode switch); 命名改为 "Large Heavy Pulse Laser" (Large 做形容词) |
| **B** ER Pulse / EXR Pulse 对标氏族 | OS ER Pulse 射程=Clan Pulse (6/14/20 L);OS EXR Pulse 射程=Clan ER Pulse (7/15/23 L) |
| **C** EXR 家族 (Enhanced ER rebrand + 定位重设, 2026-11-17 修订) | **原 Enhanced ER Laser 系列 rename 为 EXR 系列** (命名风格: `EXR + size + Laser`); 定位重设为 **高伤 + 高射 + 低热 + 大吨位大 crit 代价**; 去掉原 Enhanced ER 的 -1 命中加成; **加 F_EXPLOSIVE 殉爆机制** (Large 10 dmg internal / Medium 5 dmg / Small 无); EXR Pulse 系仅 rename (Enhanced ER Pulse → EXR Pulse Laser), 数值 pending |
| **D** VSP Laser (新加 Enhanced tier) | 基础 VSP 走 canon fixed range curve (S-3/M-2/L-1 toHit, range-based damage);叙事换为"OS 液态激光介质 + 战术计算机辅助频率调制",独立于 WoB 技术线。新模组 **VSPFMC** (CCS 子生态): 解锁 4 Fire Mode + 挂 BCS+CCS Energy FCM 时额外 -1 命中 |
| **E** Scattered Laser 弃置 | 跟 BT 激光物理学不兼容,概念转入 `OS_SHELVED_IDEAS.md` 作为未来 OS Plasma 批次的预研素材 |
| **F** BV 乘数 | Heavy Pulse Double-Tap **×1.30** (对齐 UAC); VSPFMC 挂装 VSP 武器 **×1.15** + 模组 flat +60 |

### 14.2 Implementation route

Independent of §12 / §13 / §15. No blocking dependencies with §12 (which handles Binary/Trinary + Hyper
Laser); §14 touches Heavy Pulse + ER Pulse + EXR + VSP, a different weapon subset.

| Phase | Scope | Est. complexity |
|---|---|---|
| **P1** | Heavy Pulse 双发机制: `OSLargeHeavyPulseLaser` + `OSMediumHeavyPulseLaser` + `OSSmallHeavyPulseLaser` + `OSHeavyPulseLaserHandler extends PulseLaserWeaponHandler` + `setModes({MODE_LASER_SINGLE, MODE_LASER_DOUBLE_TAP})` + jam + heat 2× + BV ×1.30 | Medium |
| **P2** | ER Pulse 射程数据重调 (`OSERPulseLaser*` 三件改 S/M/L range 对标 Clan Pulse); EXR Pulse 新建 (`OSEXRPulseLaser*` 三件,对标 Clan ER Pulse) | Low-Medium |
| **P3** | **Enhanced ER Laser 系列重命名为 EXR + 定位重设 (2026-11-17 修订)**: `OSEnhancedERLaserLarge/Medium/Small` 全线 rename 为 `OSEXRLargeLaser/EXRMediumLaser/EXRSmallLaser`; 数值更新 (Large 12/10/9-17-28 @ 8t 3c; Medium 9/5/5-11-17 @ 2t 2c; Small 6/2/3-6-10 @ 1t 2c); 去 -1 命中加成; 加 `F_EXPLOSIVE` 殉爆机制 (Large 10/Medium 5/Small 无); Enhanced ER Pulse → EXR Pulse Laser 仅 rename, 数值 pending | Medium |
| **P4** | VSP Laser 基础 (3 size): `OSVSPLaser*` extends `VariableSpeedPulseLaserWeapon` + range-based damage (canon pattern); 叙事换为 OS lineage | Low-Medium |
| **P5** | VSPFMC 模组: 新 MiscType `F_OS_CCS_VSP_CONTROLLER`; handler 内 BCS+CCS Energy FCM gating 检查; `setModes` 4 模式;cross-weapon -1 coordination bonus. 跟 §12 Q3 的 `weapon.getLinkedBy()` Artemis precedent 一致 | Medium |
| **P6** | MML lint + unit test + playtest | Low |

### 14.3 Cross-reference

- §12 集束/高能激光系: 独立 weapon subset,无冲突。可与 §14 任何 phase 并行
- §13 MML Validation UI: Heavy Pulse 双发 mode / VSPFMC linking 都是 linking-dependent,**同样受益于 §13 Phase A**。但 §14 本身不强依赖 §13 (没有 construction-time gate,只是 optional modules)
- §15 Intro Obsolete: 独立批次,无冲突

---

## 15. Introductory 武器 Obsolete 批次 (added 2026-11-17, design only, no code)

**Scope**: 内战前量产的 IS 武器全部归 SL=INTRO + extinct=2885 + reintro=DATE_NONE,共 **22 件**。完整草案见
`OS_LASER_REWORK_DRAFT.md`。

### 15.1 22 件 Intro 清单

| # | 武器 | 现状 | 动作 |
|---|---|---|---|
| **现有 9 件 (加 extinct 2885)** | | | |
| 1-3 | OSLaser S / M / L | ✓ | 加 extinct 2885 |
| 4 | OSPPC | ✓ | 加 extinct 2885 |
| 5 | OSMachineGun | ✓ | 加 extinct 2885 |
| 6-9 | OSAC 2 / 5 / 10 / 20 | ✓ | 加 extinct 2885 |
| **移出 Intro 1 件** | | | |
| — | OSPlasmaCannon | SL=INTRO | **升 Improve** (SL=ADVANCED, 2900/2930/2960) |
| **新建 13 件 Intro 级** | | | |
| 10 | OSFlamer | — | 新建 (canon IS Flamer 数据照抄) |
| 11-13 | OSSmallPulseLaser / OSMediumPulseLaser / OSLargePulseLaser | — | 新建 (canon IS SPL/MPL/LPL 数据照抄) |
| 14-17 | OSLRM 5 / 10 / 15 / 20 | — | 新建 (canon IS LRM 数据照抄) |
| 18-20 | OSSRM 2 / 4 / 6 | — | 新建 (canon IS SRM 数据照抄) |
| 21 | OSNarcIntro | — | 新建 (canon Narc 数据照抄) |
| 22 | OSArtemisIVIntro | — | 新建 (canon Artemis IV FCS 数据照抄) |

### 15.2 时间线语义

- **extinct = 2885** (2880-2890 中点)
- **reintro = DATE_NONE** (永不复用; Intro 已被 Improve 系列覆盖)
- **Intro → Improve 15 年 gap (2885 绝迹 → 2900 Improve 普及)**: 保留作**叙事性紧张期** ("OS 军队渡过技术断层焦虑期"),为 Improve 系列的技术突破铺叙事意义

### 15.3 Implementation route

| Phase | Scope | Est. complexity |
|---|---|---|
| **P1** | 现有 9 件加 extinct 2885 (`setISAdvancement(..., 2885, DATE_NONE)` 批量改) | Low |
| **P2** | OSPlasmaCannon tier 调整: INTRO → ADVANCED, 日期 2900/2930/2960 | Low |
| **P3** | 新建 13 件 Intro 武器 (Flamer / Pulse 3 / LRM 4 / SRM 3 / Narc / Artemis IV),全部走 canon IS 数据 + OS 包装 (TechBase.OUTER_SPHERE, Faction.LEGION) | Medium |
| **P4** | MekFileParser lookup 名对齐,存档兼容 `addLookupName` | Low |
| **P5** | MML / MekHQ 过滤器显示 "Obsolete" 标签 (如果 UI 支持 extinct 状态显示) | Low (可能已自动工作) |

---

## 16. OS Heat Management & Modular Subsystem 设计原则 (added 2026-11-17 四续,lore-only 归档,no code)

**定位**: 建立 OS fork 的**散热体系 + modular 件生态 + 跟 Clan 的 technology ceiling 关系** 三大长期设计原则,作为未来所有 heat / modular / tier 相关装备决策的参考基线。

**本章无代码落地动作**,纯 lore + 设计原则归档。后续 session 做具体装备设计时**必须回看本章**做一致性校验。

### 16.1 Modular Ecosystem Design Principles

**核心原则**: **OS 的 modular 件必须服务 DHS 不替代的功能**。

#### 推导: Micro-DHS 工程学分析 (§Q1 讨论 2026-11-17 四续)

假设有人提议设计 "ER Large 激光专用散热模组"(减 2 heat, 1.5t / 2c / 武器槽绑定)。做 NPV 对比:

| 维度 | 假设 ER Large 散热模组 | 1 件 standard IS DHS | DHS 优势 |
|---|---|---|---|
| **吨位** | 1.5t | 1t | -0.5t |
| **crit** | 2c (武器槽绑定) | 3c (全机任意) | +1c 但位置灵活 |
| **功能** | 只减 ER Large 2 heat | **全机 +2 heat capacity** | **功能 >> 20 倍** (全机通用) |
| **BV** | ~40 (单武器绑定) | ~25 (分摊所有武器) | -15 BV |
| **可扩展性** | 只能跟 ER Large 搭 | **任何武器都可以吸这 2 heat** | ∞ |
| **装 N 件** | N × (1.5t + 2c) 吃 N × 3.5 效率 | N × (1t + 3c) + 规模经济(中枢共享 pump) | 边际成本递减 |

**结论**: 任何 "武器专用散热模组" 都是 micro-DHS, **被 standard DHS strictly dominate** (吨位 +50%, 功能 subset, 位置受限)。Canon 没做这种件**不是工程文化偏见**, 是**系统工程学 NPV 为负**的必然结论。

#### "heat 12 物理边界" 的 reinterpretation

Clan 用 290 年把 SLDF ER Large (8/12) 推到 Clan ER Large (10/12), **heat 一点没降**。这**不是 Clan 做不到**, 是**系统工程优化点不在武器层**:

- 投 R&D 在 **Clan DHS 系统** (1t/2c vs IS 1t/3c)**服务所有武器**
- 投 R&D 在 **武器层散热** **只服务单件**
- 后者在**边际 ROI** 层面永远输给前者

**→ heat 12 不是 "laser medium 物理极限", 是 "降 heat 的工程最优解不在武器层"的共识**。

#### OS Modular 件的准入原则

一个 OS modular 件要立得住, 必须满足**至少一条**:

1. **服务 DHS 不管的功能**:
   - **打击增强** (RM / LEM): 改变伤害分配 (resonance / 装甲绕过), DHS 不管
   - **感知协调** (BCS / CCS / VSPFMC): 改变命中/射程/网络协同, DHS 不管
   - **容量保持** (LEC): 充能释放机制, DHS 不管
2. **是 DHS 路线的 OS 变体**:
   - **Improve SHS 0.75t / Compact DHS 等**: DHS 家族的延伸 (OS-flavored), 不是 micro-DHS

**不满足以上原则的 modular 件不该做**:
- ❌ "武器专用散热模组" (任何形式, 被 DHS strictly dominate)
- ❌ "特定武器伤害加成的通用增强件" (canon 已有 Artemis / PPC Capacitor 占这个 niche, 不留 OS 空间)

#### 现有 OS modular 件的 lore validity 校验

| 件 | 类型 | 符合原则? | 原则条目 |
|---|---|---|---|
| RM (Laser Resonance Module) | 打击增强 | ✅ | 1a |
| LEM (Laser EM Modulator) | 打击增强 (装甲绕过) | ✅ | 1a |
| LEC (Laser Energy Capacitor) | 容量保持 | ✅ | 1c |
| BCS (Battle Computer System) | 感知协调 | ✅ | 1b |
| CCS (Combat Computer System) | 感知协调 | ✅ | 1b |
| VSPFMC (`OSCCSVSPController`) | 感知协调 + 模式切换 | ✅ | 1b |
| Improve SHS 0.75t/1c | DHS 路线 OS 变体 | ✅ | 2 |
| THS / QHS | DHS 路线 OS 变体 (高密度) | ✅ | 2 |

**全数通过**。OS 现有 modular 件生态的 lore 自洽。

### 16.2 THS / QHS 定位 + OS Chassis Universal Coolant Adapter

**决议 (2026-11-17 四续)**: THS / QHS 保持**可外挂 + engine integrated 双重身份**,engine tier gating (当前 MM 代码 `Engine.prohibitsOSTripleHeatSinks` / `prohibitsOSQuadHeatSinks` 逻辑) 继续生效作为"engine 工艺门槛"。

#### Canon "单一 HS 类型" convention 的突破

Canon 的 heatsink 规则要求一个 Mek 所有 heatsink 类型一致(coolant loop uniformity 工程约束)。**OS fork 选择突破这条 convention**, 允许一个 OS Mek 同时装 **不同类型** 的 heatsink。

#### Lore justification — OS Chassis Universal Coolant Adapter

> **OS Mek 的 chassis 从一开始设计为 `universal coolant adapter` ——不是独立模块件,而是 chassis 本身的工程属性**。OS Improve tier (2900+) 的 chassis 工厂把 "standardized coolant interface" 作为生产默认,让 SHS / DHS / Improved DHS / THS / QHS / Compact DHS 等所有 heatsink 类型使用**共通 coolant 接口**(类比 USB 物理电接口 ——工作电压/流体不同,但接口标准化)。
>
> Clan 不这么做是因为 **clean-sheet ethos** ——Clan 宁愿设计新 heatsink (Clan DHS 极致化) 也不做 chassis 层 interface standardization。IS 大 house 不做是因为 **Succession Wars 工业带断链** ——复原 SL 遗产都忙不过来,没有 bandwidth 做 chassis 层级 standardization。
>
> OS 作为外环 patchwork 工程社区,**从未经历工业断链**,技术路线从一开始就把 chassis-level modularity 作为核心设计,是**跟 Clan "clean-sheet" / IS "incremental" 都不同的第三条路径**。

#### MM 代码 compatibility 验证 (2026-11-17 四续)

**MM 代码当前不强制 "单一 HS 类型"**:
- `Mek.getHeatCapacity()` (line 2466+): 独立遍历每个 HS 的 flag 求和, 不检查类型一致
- `Mek.getHeatSinkTypeName()` (line 2433+): 只返回**第一个找到**的 HS 类型 (仅影响 TRO display label, 不 enforce)
- `TestMek.correctHeatSinks()` (line 488+): 只检查总数 vs engine integral 容量, 不检查类型一致

**→ OS Universal Coolant Adapter 决议可纯 lore 归档, 零代码改动**。

**TODO (non-blocking)**: 未来给 MML/TRO 加 "Mixed Heat Sinks" label 支持 (混装时 display 更精确), 独立 UI nuance, 不阻塞当前归档。

#### Engine tier gating 继续生效

虽然 OS Chassis Universal Coolant Adapter 允许**跨 HS 类型混装**, 但 THS / QHS 的 **engine 内装配** 仍受 `Engine.prohibits*HeatSinks` 逻辑约束:
- Standard-tier OS engines (Light/XL/Compact/XXL): 禁 THS/QHS
- Improve-tier OS engines (Fusion/Light/XL/Compact/XXL/ICE/Hybrid): 禁 QHS
- Enhanced-tier + Superheavy variants: 全开

**Lore justification**: Engine tier gating 反映**engine 本体冷却回路的工艺精度**, 不是 chassis-level adapter 能解决的。chassis adapter 解决**流体接口** 兼容, engine 的**高压 reactor coolant** 兼容是独立问题。

### 16.3 OS vs Clan Technology Ceiling 关系

**核心原则**: **分 tier 突破**。

| Tier | 关系 | 原则 |
|---|---|---|
| **Standard** (2805 base) | 守 Clan ceiling | 不越 Clan canon 同级件 |
| **Improve** (2900+) | **守 Clan ceiling** | 不越 Clan canon 同级件 |
| **Enhanced** (3000+) | **可 selective 突破** | 走 canon Experimental tier + lore gate 的 pattern |
| **Experimental** (3045+) | **可明显超 Clan** | 带 Experimental tier lore caveat (不稳定/罕见/工程边界件) |

#### 现有 OS 件的 tier positioning 校验

| 件 | Tier | 跟 Clan 关系 | 是否符合原则? |
|---|---|---|---|
| OS STD ER Large | Standard | 9/11 vs Clan 10/12 (-1 dmg -1 heat) | ✅ 守 ceiling (dmg -1 付代价) |
| Improve ER Large (四续修订后) | Improve | **9/12** vs Clan 10/12 (-1 dmg) | ✅ **守 ceiling** |
| EXR Large Laser | Enhanced | 12/10 vs Clan 10/12 (**+2 dmg -2 heat**) | ✅ Enhanced 可 selective 突破, 加殉爆 lore gate |
| HPER Laser (ER base) | Experimental | 28/32 远超 Clan ER Large | ✅ Experimental 可明显超, 必需 HSM + C-2500 lore gate |
| THS / QHS | Advanced / Experimental | 3-4 heat/t 超 Clan DHS 2 heat/t | ✅ Advanced+/Exp 可突破, 加 engine tier gating + Universal Coolant Adapter lore |

**全数通过**。

#### "Clan 平行 + Clan 补位" 的 narrative 定位

**OS 不是"全面超 Clan 阵营"**, 而是:
- 在 **Clan 忽略的方向** 做突破(modular + 跨 asset + 外环后勤友好)
- 在 **Clan 已经做到的维度** (dmg, range, heat) 跟 Clan **对标或低一级**
- **不破坏 BT narrative tension** (Clan 仍是"最先进"旗舰阵营, OS 是"独特路径"阵营)

**→ 你要在 OS 设计里加新件时, 问自己: "这件在 canon lore 里 Clan 没做, 是因为 (a) Clan 做不到, 还是 (b) Clan 没动机做? 如果是 (a), OS 做它可能越 Clan ceiling; 如果是 (b), OS 做它是 "补 Clan 没覆盖的 niche", 合理。"**

### 16.4 开发工作流原则 — Rule-first vs Lore-first 分件处理

**观察**: Canon BT 的 publishing timeline 里 rule-first 和 lore-first 两种 pattern 都有。FASA 时代 (Clan Invasion) 是 lore-first, CGL 早期 (PPC Capacitor) 是 rule-first + lore patch。

**OS fork 的应用**: 不同件按它的 **canon positioning** 选对应 pattern。

| 件类型 | 推荐 workflow | 原因 |
|---|---|---|
| **主流兼容件** (跟 canon 件直接 PK) | **Lore-first** 深度 reasoning | lore 一致性影响 fork 可信度 |
| **OS 独家 niche 件** (canon 无对标) | **Rule-first** + lore patch 可接受 | 无直接对标, lore 兜住即可 |
| **Experimental tier 件** | Rule-first + "unstable/罕见" lore caveat | 跟 canon Experimental TRO 做法一致 |

#### 具体例子

| 件 | 类型 | 应用的 workflow |
|---|---|---|
| Improve ER Large | 主流兼容件 (跟 Clan ER Large 对标) | ✅ Lore-first — 本次 11-17 讨论做了 §Q 报告 + 中间档决议 |
| THS / QHS | 主流兼容 (跟 Clan DHS / Compact DHS 生态竞争) | ✅ Lore-first — 本次 11-17 四续讨论用 Universal Coolant Adapter 兜住 |
| HPER Laser 3 变体 | Experimental | ✅ Rule-first + "必需 HSM + C-2500" lore caveat |
| VSPFMC | OS 独家 niche | ✅ Rule-first + BCS/CCS gating lore patch |
| Improve SHS 0.75t | OS 独家 (canon 跨 asset gap 补位) | ✅ 可 Rule-first (已在 memory 讨论过 lore) |

### 16.5 搁置项记录

**本章归档时明确搁置的设计议题**(未来 session 复开):

| 议题 | 搁置理由 | 复开触发 |
|---|---|---|
| **Dual Coolant Bus** (chassis-level modular 件允许跨类型 HS 混装) | OS Chassis Universal Coolant Adapter 的 lore 叙事已经兜住跨类型混装, 不需要再加独立 modular 件 (避免 modular 件膨胀) | 发现 Universal Coolant Adapter 的 lore 兜不住特定场景 |
| **ER 家族 modular 组件深入讨论** (如 ER 散热模组等) | §16.1 原则已经判定 micro-DHS (ER 散热模组) 被 standard DHS strictly dominate, 不该做 | 如果找到不被 DHS dominate 的 ER 相关 modular niche |
| **Improve ER Small / Medium heat 校订** (当前 heat 1 / heat 4 跟 Clan ER Small/Medium 的 heat 2 / heat 5 比有 -1 heat 优势, 跟 §16.3 "Improve tier 守 Clan ceiling" 原则 inconsistent) | 本次四续 session 只对 Improve ER Large 做了 ceiling 校订, Small/Medium 留作独立决议 | 未来专门做 Improve ER Small/Medium 的 lore consistency pass |
| **Clan ER Small 跟 Clan ER Medium 的 heat 边界重新检查** | 需要验证 Clan ER Small (heat 2) 和 Clan ER Medium (heat 5) 是否也是 Clan 的 "物理边界" (类比 Large 的 heat 12), 或者是 "Clan 工艺偶然" | 做 Improve ER Small/Medium heat 校订时 |

---

### 16.6 2026-12-24 Improve / Improve ER 平衡决议（用户已批准，待实现）

| 武器 | 伤害 | 热量 | 近／中／远／极远射程 | 吨位 | Crit | 额外命中修正 |
|---|---:|---:|---|---:|---:|---:|
| Improve Small Laser | 4 | 1 | 1／2／3／4 | 0.5 | 1 | 0 |
| Improve Medium Laser | 6 | 3 | 3／6／9／12 | 1 | 1 | 0 |
| Improve Large Laser | 9 | 7 | 5／10／15／20 | 4 | 1 | 0 |
| Improve ER Small Laser | 5 | 2 | 2／4／6／10 | 0.5 | 1 | 0 |
| Improve ER Medium Laser | 6 | 5 | 5／11／17／23 | 1 | 1 | 0 |
| Improve ER Large Laser | 9 | 12 | 8／16／24／32 | 4 | 2 | 0 |

完整推导、当前源码差异、验证边界与后续队列见 [本轮归档](OS_ENERGY_BALANCE_REVIEW_2026-12-24.md)。
本节优先于 §16 中历史的“heat 1/4 待校订”“物理边界”措辞以及旧快照的普通 Large 5t/2c。
§16.5 的 Improve ER S/M 热量议题本轮关闭（2/5）；氏族数值是项目参照，不是物理极限证明。
目标 ER 谱系继续删除 STD S/M、保留 STD L + IMP S/M/L；本轮不改 STD L 数值。
BV/成本、派生值、代码和实测未完成。下一段进入 Pulse / ER Pulse / EXR Pulse 的阶梯与数值复核，
首先比较 Medium；助手建议保留基础 -2 并单独审议 EXR -3，尚未获批准。

### 16.7 2026-12-24 中型脉冲三档决议（用户已批准，待实现）

| 武器 | 伤害 | 热量 | 近／中／远／极远射程 | 吨位 | Crit | 命中修正 |
|---|---:|---:|---|---:|---:|---:|
| OS ER Medium Pulse | 6 | 4 | 4／8／12／16 | 1.5 | 1 | -2 |
| OS Improve ER Medium Pulse | 7 | 5 | 4／8／12／16 | 1.5 | 1 | -2 |
| OS EXR Medium Pulse | 7 | 7 | 5／10／15／21 | 2 | 1 | -1 |

OS ER 与 Clan 普通 Pulse 同级，Improve ER 在基础 OS ER 上增强，EXR 对应 Clan ER Pulse。
同级不要求逐字段一致，也不要求高档全字段上位。此表优先于 §14、§16.6 下一段描述以及所有中型旧稿。
基础 ER 少 1 伤换 0.5t；Improve ER 以多 1 热保持轻量并补伤；EXR 以热量换紧凑安装及局部射程。
本次仅批准 Medium；普通 Improve Medium Pulse 和 S/L 三档待讨论，BV/成本/日期/派生值/代码/实测未完成。
详见 [决议归档 §7 与交接 §8](OS_ENERGY_BALANCE_REVIEW_2026-12-24.md)。
