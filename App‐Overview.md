# App Overview

## Core Mechanic

The user defines a **daily task goal** during onboarding (e.g. 5 tasks/day). That goal becomes the denominator in the HP ratio:

```
HP = (Completed Tasks ÷ Daily Goal) × 100
```

- **Adding** a task costs HP
- **Completing** a task restores HP
- The **Daily Spark** — one randomly selected task — grants bonus HP on completion
- If Ember is at full HP when the Daily Spark is completed → **Bonfire Mode** triggers

> **No death mechanic.** Ember never dies — it reflects honestly, never punishes permanently.

---

## Creature States

| State | HP Range | Description |
|---|---|---|
| Thriving | 80–100% | Bright, animated, fully glowing |
| Steady | 50–79% | Calm and present |
| Strained | 20–49% | Dimmer, slower movement |
| Flickering | 0–19% | Barely lit — honest reflection |

---

## Notifications

| Name | Timing | Purpose |
|---|---|---|
| Morning Daily Briefing | Morning | HP summary + carry-over tasks |
| Daily Spark | Midday (randomized) | One task surfaced for bonus HP |
| Midnight Reckoning | Midnight | Reminder of incomplete tasks |

If notification permission is denied, an in-app banner fallback handles surfacing these prompts.

---

## Screens

| Tab | Content |
|---|---|
| Home (Ember) | Creature display, HP bar, Daily Spark prompt, Bonfire indicator |
| Quests | Today + recurring quests (Daily / Weekly / Biweekly / Monthly / Custom) |
| Tasks | Task list with HP cost preview, add task flow |
| Profile | HP trend chart, streak data, evolution log, goal config |
