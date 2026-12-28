# QuestLog RPG ⚔️

A local-first, single-file Progressive Web App (PWA) that turns daily fitness, mobility, and lifestyle habits into an RPG quest log. All data is stored locally in your browser via `localStorage` with optional JSON backup/restore and PIN lock protection.

---

## 🎮 Core Game Loop

1. **Midnight Reset (`00:00` local time):** Every day starts with fresh **Daily Core Quests** (4 movement slots), **Side Quests** (3 lifestyle/mastery slots), restored **Stamina**, and a **Morning Mood Check-In** that sets your starting **HP (Health / Vitality)**.
2. **Complete Quests:** Work through Core Quests (reps, distance, or timed holds with the built-in countdown timer) and Side Quests to earn **Total XP**, **Skill XP**, and **Hobby Gold**.
3. **Refill & Push Further:** Completing all 4 Core Quests awards **Stamina** and **Health Potions** and advances your **Weekly Loot Box** streak. Drinking a Stamina Potion unlocks an **Overtime Mastery Challenge** (`1.5× XP`) drawn from your active **Personal Goals & Phases**.
4. **Recover & Repeat:** Muscles worked at `Fatigue ≥ 2` rest for 24 hours so tomorrow's quests automatically rotate to fresh movement groups.

---

## 🧭 Required Inputs & Onboarding Calibration

On first launch (and anytime via **Settings → Profile & Calibration → Edit & Retake**), the app collects:

| Input | Purpose |
| :--- | :--- |
| **Hero / Display Name** | Shown on the top HUD and profile summary. |
| **Wake-Up Time & Bedtime** | Controls the passive **HP (Health)** decay window across waking hours. |
| **Daily Walk/Run Cap (km)** | Upper limit for Running/Walking distance scaling up to Lv. 100. |
| **Gender & Age** | Optional context (unlocks the optional **Period Debuff** for `female` profiles). |
| **Training Focus** | Multi-select (`Mobility & Longevity`, `Calisthenics`, `Strength & Hypertrophy`). Mix any combination (e.g., *Calisthenics + Strength* for weighted calisthenics). |
| **Home Equipment & Gym Days** | Filters quests to owned gear (`Pull-Up Bar`, `Rings`, `Parallettes`, `Jump Rope`, `Kettlebell / DB`). Configured **Gym Days** unlock full-equipment exercises. |
| **Hobbies** | Personalizes daily **Side Quests** (`Reading`, `Cooking`, `Fermentation`, `Crafts`, `Strategy`, `Art`, `Music`, `Outdoors`, `Recovery`, `Workday`). |
| **Quick Fitness Assessment** | Push-up variant/reps, pull-up ability, max squats, plank hold, single-leg balance, agility feel, and Intelligence focus/rhythm. Sets starting levels (`1–100`), movement tiers (`Tier 0–3`), and dynamic starting goals. |

---

## 📈 Progression & Scaling Rules

### Character & Skill Levels (`1–100`)
* **XP Split:** Every completed Core Quest splits its XP across 3 linked attributes: **60% Primary / 25% Secondary / 15% Tertiary**.
* **Character Level-Up Requirement:**
  $$\text{Required XP} = \text{round}\!\left(200 + 25 \times \text{Level}^{1.45}\right)$$
* **Skill Level-Up Requirement:** `Skill Level × 250 XP`.
* **Bonus Sets:** At `Lv. 30+`, Core Quests unlock a **2nd set (`1.5× XP`)**; at `Lv. 60+`, a **3rd set (`2× XP`)**.
* **Level-Up Rewards:** Every character level-up awards **3 reward coupons** (1 Common, 1 Rare, 1 Epic).

### Exercise Volume & Tier Progression
* **Tiers (`Tier 0 → Tier 3`):** Each exercise has 4 difficulty progressions. Use **⬇** and **⬆** on any quest card to adjust the active tier anytime.
* **Rep / Time Scaling:** Uses a diminishing-returns curve so targets stay sustainable up to `Lv. 100`:
  $$\text{Target} = \text{round}\!\left(\text{baseUnit} \times \left(1 + \sqrt{\text{lv} - 1} \times 0.45\right)\right)$$
  * *Caps:* Reps cap at `4 × baseUnit`, holds at `180 sec`, timed flows at `15 min`.
* **Running / Walking:** Scales gently from `0.8 km` (`Lv. 1`) up to your configured **Daily Distance Cap**.

### Personal Goals & Overtime Mastery Scaling
* Configured in **Stats → Personal Goals & Phases** (can be toggled off anytime).
* Each of the 6 skills supports built-in **4-phase goal templates**, a **Custom 4-Phase Goal builder**, or **None**.
* **Overtime Mastery Timer Scaling:** Starts slow in early levels and caps cleanly at 35 minutes:
  $$\text{Minutes} = \min\!\left(35,\; \text{round}\!\left(5 + 30 \times \left(\frac{\text{lv} - 1}{99}\right)^{1.27}\right)\right)$$
  * `Lv. 1` → `5 mins` • `Lv. 25` → `10 mins` • `Lv. 50` → `17 mins` • `Lv. 100` → `35 mins`.

---

## ⏱ Built-In Exercise Timer Rules

* **5-Second Prep Countdown:** Triggers on both **Start** and **Resume** after a pause.
* **Countdown Display:** Counts *down* from the remaining target time.
* **Persistent Split Sessions:** Elapsed time is saved to `localStorage` every second, so you can pause and finish later in the day.
* **Per-Side Support (`perSide: true`):** Unilateral holds track **Side 1 (Left)** and **Side 2 (Right)** separately, with a **`Side 1 Done`** button on the quest card.
* **Sound & Intervals:** Optional built-in **Web Audio chime** (`🔊 Sound Chime`) and optional **1m / 2m interval alerts** for exercises lasting **3+ minutes**.

---

## ⚡ Survival Bars & Reward Economy

All modules can be toggled independently in **Settings → Modular Game Features**:

* **Stamina (`STM`):** Scales `+5` per Character Level (max `250`). Spent on Core Quests; restored by **Stamina Potions** (`+50 STM`), which also unlock an **Overtime Mastery Challenge**.
* **Health / Vitality (`HP`):** Scales `+5` per Vitality Level (max `250`). Anchored by your **Morning Mood Check-In** and decays gradually toward `25%` at bedtime. Restored by **Health Potions** (`+30 HP` full / `+15 HP` half), a daily **Power Nap** (`+25 HP`), or redeeming treat/outing coupons.
* **Status Debuffs:** **Sick (`2 days`)** or **Period (`4 days`)** ease all daily targets to `60%` and temporarily step exercise tiers down by `1`.
* **Gold Wallet:** Real-world 1:1 hobby budget tracking with a configurable monthly earn cap (rollover balance preserved).
* **Weekly Loot Box:** Complete all 4 Core Quests on **5 days** to unlock a guaranteed **Epic** reward coupon.

---

## 📥 Custom Exercises CSV Format

Import custom exercises via **Settings → Custom Exercises (CSV) → Import CSV**. See `questlog_exercises_master.csv` for the full 21-exercise reference sheet.

**Columns (16 required):**
```text
id,name,family,muscle,fatigue,primarySkill,secondarySkill,tertiarySkill,baseUnit,unitLabel,staminaCost,equipmentReq,tier0,tier1,tier2,tier3
```
* Separate multiple `equipmentReq` values with `;` (e.g., `rings;parallettes`).
* `unitLabel` supports `reps`, `sec`, `min`, or `km`.