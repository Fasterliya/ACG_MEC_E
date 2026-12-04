# SKR 帝国外交行动 · 同意倾向（ai_acceptance）补强方案

> 状态：**已拍板并落盘（2026-12-03）**，见 §11 决策与落地记录。
> 涉及：`common/new_diplomatic_actions/ACG_MEC_E_SKR_mission_diplomatic_actions.txt`、`ACG_MEC_E_SKR_clow_diplomatic_actions.txt`
> 证据基准：原版 1.37.5 `common/new_diplomatic_actions/00_diplomatic_actions.txt`

---

## 1. 需求理解（对齐用）

**现象**（截图为证）：`要求归附` 的接受面板 赞成 **0** / 反对 **-28**（态度 -18、基于总发展度 -10）。
即：没有任何任务旗标时，正面项恒为 0，玩家把好感刷到 150 以外基本无解。

**目标**：在「零旗标」的基础情况下，让正面项随三种关系变量走：

1. **正面好感度 → 分阶段加分**（不是一条直线）
2. **结盟 → 加分**
3. **信任 → 50 以上分阶段加分**（50 以下不给分，也不倒扣）

**验收标准**（游戏内可观察）：点开行动，tooltip 出现若干「因……: +N」行；同一目标国在好感 / 结盟 / 信任变化后，数字与结论跟着变。

## 2. 现状盘点

### 2.1 `acg_mec_e_SKR_demand_annex`（要求归附 → 帝国保护领）

| 现有 entry | 算法 | 截图对应 |
|---|---|---|
| `OPINION` | 好感 × 0.5 | 态度 -18（→ 好感 -36） |
| `AI_TOTAL_DEVELOPMENT` | 发展度 × -0.25 | -10（→ 40 发展度） |
| `ACG_MEC_E_SKR_ANNEX_BONUS` | 旗标 +20 | 0（旗标未拿） |

→ 正面项只有旗标那一条；**结盟、信任完全没有接入**，好感只有直线、没有阶段。

### 2.2 `acg_mec_e_clow_wang_vassalize`（王牌附庸）

| 现有 entry | 算法 | 问题 |
|---|---|---|
| `OPINION` | `export_to_variable = { variable_name = ai_value value = 50 }` | **疑似 bug**：名字叫「态度」，实际是常量 +50，根本没读好感；面板上会一直显示「态度 +50」 |
| `ACG_MEC_E_SKR_KING_BONUS` | 旗标 +20 | 正常 |

→ 这条行动连「发展度惩罚」都没有，王牌一出手就是 +70 白给。

### 2.3 `acg_mec_e_SKR_imperial_supervision`

`require_acceptance = no` → **不参与同意计算**，本方案不碰它。

## 3. 证据

| 语法 / 字段 | 证据 | 等级 |
|---|---|---|
| `add_entry = { name / limit / export_to_variable / multiply_variable }` | VANILLA4 `common/new_diplomatic_actions/00_diplomatic_actions.txt:282-360` | 原版实例 |
| `limit` 是**完整 trigger**（可用 `FROM = {...}`、`has_country_flag`、`ai_attitude`） | 同上 `:1082-1136`（`has_country_flag` / `ai_attitude` 嵌套 FROM） | 原版实例 |
| `export_to_variable = { variable_name = ai_value value = 1 }` + `multiply_variable` 造常数分 | 同上 `:1095-1118` | 原版实例 |
| 信任「50 起算」写法：export trust → `subtract 50` → `multiply 0.4` | 同上 `:1024-1055`、`:3740-3771`（`offer_protectorate` / `elevate_influenced_country_to_vassal`） | 原版实例（最贴近的蓝本） |
| `has_opinion = { who = X value = N }` | 同上 + 本工程 `missions/acg_mec_e_SKR_missions.txt:838` | 原版 + 工程双证 |
| `trust = { who = X value = N }` | VANILLA4 `events/flavorPOL.txt:2221-2224`；本工程 `missions/acg_mec_e_SKR_missions.txt:839` | 原版 + 工程双证 |
| `alliance_with = X` | VANILLA4 `common/scripted_triggers/00_scripted_triggers.txt:1334`；本工程 `missions/acg_mec_e_SKR_missions.txt:836` | 原版 + 工程双证 |
| 自定义 `name` 键靠 loc 显示 | 本工程 `decode_localisation/ACG_MEC_E_SKR_mission_tooltip_l_english.yml:100-103`（`### AI_ACCEPTANCE` 段） | 工程现状 |

**作用域**：`ai_acceptance` 内的 `limit` 以 **ROOT = 发起方** 求值；要读目标国态度一律包一层 `FROM = { ... }`。

## 4. 方案：给两个行动各加三层正面项

### 4.1 好感阶梯（互斥，只给正）

| 档 | 条件（FROM 对 ROOT 的好感） | 分值 | loc 键 |
|---|---|---:|---|
| 3 | ≥ 150 | **+15** | `ACG_MEC_E_SKR_ACC_OPINION_3` |
| 2 | ≥ 100 且 < 150 | **+10** | `ACG_MEC_E_SKR_ACC_OPINION_2` |
| 1 | ≥ 50 且 < 100 | **+6** | `ACG_MEC_E_SKR_ACC_OPINION_1` |

< 50 不出条目（＝0），负好感仍由原来的 `OPINION` 直线行走「态度」那一行，不重复计。

### 4.2 结盟

| 条件 | 分值 | loc 键 |
|---|---:|---|
| `alliance_with = FROM` | **+15** | `ACG_MEC_E_SKR_ACC_ALLIANCE` |

### 4.3 信任阶梯（50 起算，只给正）

| 档 | 条件（FROM 对 ROOT 的信任） | 分值 | loc 键 |
|---|---|---:|---|
| 3 | ≥ 90 | **+10** | `ACG_MEC_E_SKR_ACC_TRUST_3` |
| 2 | ≥ 70 且 < 90 | **+6** | `ACG_MEC_E_SKR_ACC_TRUST_2` |
| 1 | ≥ 50 且 < 70 | **+3** | `ACG_MEC_E_SKR_ACC_TRUST_1` |

< 50 不出条目（＝0，不倒扣）。

### 4.4 为什么这么设计

- **互斥阶梯**而不是「每档累加」：tooltip 只出现当前档一行，读数干净；用 `NOT = { ... }` 把高档排除即可（原版的 `attitude_*` 天然互斥，好感阶梯得自己加 NOT）。
- **阶梯做「加码」不做「主项」**：直线 `OPINION × 0.5` 保留，玩家熟悉「态度」那一行；阶梯只负责「关系深度」的额外认可。
- **阈值和 4_2 目标线对齐**：4_2 用「好感 ≥150 / 信任 ≥60 / 结盟」判定关系经营成功（`missions:836-839`）。这里把 150 放在最高档、50 放在入门档，玩家拿完任务回面板一看数字确实涨了 → 正反馈闭环。
- **全程 `limit` 门控**：保证「不给分」≠「倒扣」，与现有负项（发展度）分工明确。

## 5. 数值验算（**已按终版系数**：好感 ×0.1 / 发展度 ×-0.25 / 教廷影响力 ×0.1 / 声望 ×2）

40 发展度亲王，发展度项固定 **-10**：

| 场景 | demand_annex | clow_wang_vassalize（无发展度项） |
|---|---:|---:|
| 白板（好感 0、无盟、信任 0、教廷 0、声望 0） | 0 - 10 = **-10** 拒 | 0 → **0** 拒（原本恒 +50 必过，D1-B 后不再白给） |
| 好感 50、无盟、信任 30、教廷 0 | 5+6-10 = **+1** 险过 | 5+6 = +11 |
| 好感 50、结盟、信任 50、教廷 100 | 5+6+15+3+10-10 = **+29** 接受 | 5+6+15+3+10 = +39 |
| 好感 100、结盟、信任 70、教廷 200 | 10+10+15+6+20-10 = **+51** 接受 | 10+10+15+6+20 = +61 |
| 好感 150、结盟、信任 90、教廷 200、声望 +5 | 15+15+15+10+20+10-10 = **+75** 稳过 | 15+15+15+10+20+10 = +85 |

**结论**：白板仍拒（大门槛保住）；「结盟 + 好感 50 + 信任 50 + 教廷 100」就过线；王牌那条不再白给，靠关系与教廷存量吃饭（还有 KING_BONUS +20 旗标可叠）。

## 6. 改动文件清单

| 文件 | 动作 | 位置 | 说明 |
|---|---|---|---|
| `common/new_diplomatic_actions/ACG_MEC_E_SKR_mission_diplomatic_actions.txt` | 修改 | `acg_mec_e_SKR_demand_annex` 的 `ai_acceptance` 末尾 | 追加 7 个 `add_entry`（好感 3 / 结盟 1 / 信任 3） |
| `common/new_diplomatic_actions/ACG_MEC_E_SKR_clow_diplomatic_actions.txt` | 修改 | `acg_mec_e_clow_wang_vassalize` 的 `ai_acceptance` 末尾 | 同上 7 条 +（D1 决策）处理假 OPINION |
| `decode_localisation/ACG_MEC_E_SKR_mission_tooltip_l_english.yml` | 修改 | `### AI_ACCEPTANCE` 段（:100-103） | 追加 7 个 loc 键（若走 D1-B 再加 1 个） |

**不动**：任务树、scripted_effects、subject_types、`imperial_supervision`、`is_visible` / `is_allowed` / `on_accept`。

## 7. 实现步骤（按落盘顺序）

1. **只改 demand_annex**：加 3 条（好感 1–3 档），进游戏看 tooltip 是否出现「因……」行 —— 先证 `limit + has_opinion` 在 `ai_acceptance` 里成立。
2. 补结盟 1 条 + 信任 3 条，再进游戏看读数是否随结盟 / 信任变化。
3. `error.log` 无新增行后，把同一组 7 条复制进 `clow_wang_vassalize`。
4. 按 D1 决策处理 clow 的假 OPINION。
5. loc 7 键写进 `decode_` 明文侧，交付清单交用户编码。

## 8. 关键语法骨架（写入用）

```txt
		# ── 新增：好感阶梯 3 档（互斥，只给正）──
		add_entry = {
			name = ACG_MEC_E_SKR_ACC_OPINION_3
			limit = { FROM = { has_opinion = { who = ROOT value = 150 } } }
			export_to_variable = { variable_name = ai_value value = 1 }
			multiply_variable = { which = ai_value value = 15 }
		}
		add_entry = {
			name = ACG_MEC_E_SKR_ACC_OPINION_2
			limit = {
				FROM = { has_opinion = { who = ROOT value = 100 } }
				NOT = { FROM = { has_opinion = { who = ROOT value = 150 } } }
			}
			export_to_variable = { variable_name = ai_value value = 1 }
			multiply_variable = { which = ai_value value = 10 }
		}
		# … ACC_OPINION_1（100 与 50 阈值同理）

		# ── 新增：结盟 ──
		add_entry = {
			name = ACG_MEC_E_SKR_ACC_ALLIANCE
			limit = { alliance_with = FROM }
			export_to_variable = { variable_name = ai_value value = 1 }
			multiply_variable = { which = ai_value value = 15 }
		}

		# ── 新增：信任阶梯 3 档（50 起算，互斥）──
		add_entry = {
			name = ACG_MEC_E_SKR_ACC_TRUST_3
			limit = { FROM = { trust = { who = ROOT value = 90 } } }
			export_to_variable = { variable_name = ai_value value = 1 }
			multiply_variable = { which = ai_value value = 10 }
		}
		# … ACC_TRUST_2（70，NOT 90）、ACC_TRUST_1（50，NOT 70）
```

loc（加在 `### AI_ACCEPTANCE` 段，风格对齐现有「因……」，不带染色）：

```yml
 ACG_MEC_E_SKR_ACC_OPINION_3: "因两国亲如一体"
 ACG_MEC_E_SKR_ACC_OPINION_2: "因两国关系亲密"
 ACG_MEC_E_SKR_ACC_OPINION_1: "因两国友好往来"
 ACG_MEC_E_SKR_ACC_ALLIANCE: "因与我国同盟"
 ACG_MEC_E_SKR_ACC_TRUST_3: "因多年生死与共"
 ACG_MEC_E_SKR_ACC_TRUST_2: "因彼此信赖"
 ACG_MEC_E_SKR_ACC_TRUST_1: "因已有默契"
```

## 9. 风险

| 风险 | 触发条件 | 缓解 |
|---|---|---|
| `trust` / `alliance_with` 写在 `add_entry.limit` 内不被认 | 首次进游戏看 tooltip 没新行 / error.log 报 unknown trigger | 先只落 3 条好感档验证机制；退路①包 `FROM = { ... }`，退路②退化回原版线性式（无 limit，但 50 以下会倒扣） |
| 数值偏松（好感 50 无盟即过） | 验算第 2 行 +21 | 把最高档降到 +10、或发展度斜率 -0.25 → -0.35（后者算改原有数值，需你点头） |
| 两个行动 7 条重复，日后改档要改两处 | 后续调平衡 | 认同写法（`add_entry` 内能不能调 scripted_effect 未知，标【待验】）；先重复，稳了再抽 |
| 王牌假 OPINION 改错方向 → 原本必过的变难 | 采纳 D1-B 时 | D1-A 保守路线：常量保留、只改显示名 |
| loc 只写了 `decode_` 侧，游戏显示原始 key | 用户未编码就进游戏 | 交付时给完整 key 清单 + 提醒编码 |
| 中文注释文件被整文件重写 | 用 UTF-8 覆盖写 | 只用定点 `edit`，不整写；改完 `-Mode enc` 复查 |

## 10. 验收 / 回滚 / 假设 / 待拍板

**静态**：括号配平；`-Mode dup` 无重复键；每个 `add_entry.name` 都有对应 loc 键；`-Mode find` 确认 7 个 loc 键只被这两个行动引用。

**游戏内**：外交面板 → 选一个高好感盟国 → hover 行动，看是否出现「因与我国同盟 / 因彼此信赖」等行且数字正确；再拿一个低好感无盟国对比（赞成仍为 0）。

**回滚**：`git checkout -- <三个文件>`；或只删新增块（每块首尾已用注释标好）。

**假设**：
1. 「两个新行动」= `demand_annex` + `clow_wang_vassalize`（`imperial_supervision` 无需同意，不参与）。
2. 截图里 态度 -18 = 好感 -36 × 0.5，说明现版本 0.5 系数生效；截图文本是旧版（「归属要求」vs 现「归附要求」），不影响结论。
3. 信任上限按 100 计，所以最高档取 90（留一档余量）。

**已定（2026-12-03）**：
- **D1 = B**：王牌那条假 OPINION 改成真实 `opinion` 导出 ×0.1（与要求归附统一），不再有恒定 +50。
- **D2 = 档位表不动**（好感 +15/+10/+6、结盟 +15、信任 +10/+6/+3），平衡靠「好感 0.5 → 0.1」收紧。
- **D3 = 加**：原版式外交声望项 `trigger_value:diplomatic_reputation` × 2（原版 `sell_indulgence` 系数）。
- **追加第 4 层**：教廷影响力（我方存量 0-200）× 0.1 → 0 ~ +20。

---

## 11. 落地记录（2026-12-03 施工完成）

两个行动各新增 9 条、改 1 条：

| name | 条件 | 分值 |
|---|---|---:|
| `OPINION`（改） | 好感（FROM 对 ROOT） | **×0.1**（原 ×0.5；clow 原为常量 50） |
| `ACC_OPINION_3` | 好感 ≥150 | +15 |
| `ACC_OPINION_2` | 好感 ≥100 且 <150 | +10 |
| `ACC_OPINION_1` | 好感 ≥50 且 <100 | +6 |
| `ACC_ALLIANCE` | `alliance_with = FROM` | +15 |
| `ACC_TRUST_3` | 信任 ≥90 | +10 |
| `ACC_TRUST_2` | 信任 ≥70 且 <90 | +6 |
| `ACC_TRUST_1` | 信任 ≥50 且 <70 | +3 |
| `ACC_PAPAL` | `papal_influence = 1` 时导出存量 | ×0.1 → 0~+20 |
| `ACC_REPUTATION` | 无门槛 | ×2 |

未动：`AI_TOTAL_DEVELOPMENT`(-0.25)、`ANNEX_BONUS`(+20)、`KING_BONUS`(+20)、`is_visible`/`is_allowed`/`on_accept`/`on_decline`/`ai_will_do`。

**papal 证据**：`papal_influence = N` 是 trigger —— VANILLA4 `missions/EMP_Bavarian_Missions.txt:683`、本工程 `ACG_MEC_E_SKR_mission_effects.txt:61`【已验】；`trigger_value:<trigger>` 导出框架 —— WIKI`变量`页 + VANILLA4 `00_diplomatic_actions.txt:1056-1061`【已验】；**`trigger_value:papal_influence` 这一具体键无原版实例【待验】**。若游戏内该行恒为 +0，改成 `value = papal_influence`（wiki 里 `value=<string>` 走 `stability` 那一类）。

**静态验证**：两文件括号 94/94、100/100 配平；中文注释读回正常；`-Mode find ACC_PAPAL` 引用 2 处无重复；loc 9 键写在 `### AI_ACCEPTANCE` 段（:103-111）。

**待游戏内**（`common/` 只在启动时读取，须重启 EU4）：hover 行动看是否出「因与我国同盟 +15」「因我国在教廷的影响力 +N」；对照本国教廷影响力面板验 ×0.1；`error.log` 无新增 unknown trigger。

---

## 12. 第二轮补充（2026-12-03 晚）

### 12.1 基础拒绝 -20

- 两个**需要同意判定**的行动（`demand_annex`、`clow_wang_vassalize`）各在 `ai_acceptance` 最前面加一条 `ACG_MEC_E_SKR_ACC_BASE`：`limit = { always = yes }` + `export_to_variable value = 1` + `multiply_variable = -20`。
- 写法照抄 VANILLA4 `common/new_diplomatic_actions/00_diplomatic_actions.txt:2239-2254` 的 `BASE_REJECTION`（原版那条是 -50）；同文件 `:2590-2602` 还有一条反向的「Base +25」。
- 没用原版 `BASE_REJECTION` 键：原版只有英文文本（`Base Rejection`），本工程用自带中文键 `ACG_MEC_E_SKR_ACC_BASE`「因对方的天然戒心」。
- `imperial_supervision` 是 `require_acceptance = no`，没有同意面板，**未加**（加了也是死代码）。
- 加了 -20 后的样例：好感 100 / 结盟 / 信任 70 / 教廷 200 / 发展度 40 → 10+15+6+20-20-10 = **+21**，仍可过但需要经营。

### 12.2 帝国保护领不占外交关系

- `acg_mec_e_SKR_imperial_protectorate` 的 `takes_diplo_slot`：`yes` → **`no`**（`common/subject_types/ACG_MEC_E_SKR_mission_subject_types.txt:43`）。
- 依据：原版同字段写法 `daimyo_vassal`(:362) / `tributary_state`(:848) / `eyalet`(:968) / `trade_protectorate`(:1226) 均为 `no`。
- `acg_mec_e_SKR_imperial_subject`（帝国臣属）保持 `yes`——用户只要求保护领不占槽。

### 12.3 用户自行改动（未触碰）

- `demand_annex` 的好感三档被整段注释停用（`ACG_MEC_E_SKR_ACC_OPINION_1/2/3`），`clow_wang_vassalize` 那份仍是启用状态 → 两条行动在「好感阶梯」上暂时不对称，若这是临时的，记得回头统一。
- loc 侧 `TRUST_1/2/3` 全改成「因信任度」、`REPUTATION` 改成「因我国的外交声誉」，档位与系数未动。
