# Task Delegation

Tasks are split across three layers. Each person owns one layer end-to-end.

---

## UI Layer — Kaley Wood

| ID | Task | ADR |
|---|---|---|
| U1 | Home screen: Ember creature display with HP bar and state indicator | ADR-002 |
| U2 | Home screen: Daily Spark prompt card and Bonfire mode visual indicator | ADR-002, ADR-003 |
| U3 | Creature state animations (Thriving / Steady / Strained / Flickering) using Reanimated | ADR-001, ADR-002 |
| U4 | Quest Board screen: Today + recurring quest list with category tabs | ADR-002 |
| U5 | Quest detail screen (nested stack within Quests tab) | ADR-002 |
| U6 | Tasks screen: task list with priority/tag display and HP cost preview | ADR-002 |
| U7 | Task edit screen [id].tsx nested stack with HP cost calculator | ADR-002 |
| U8 | Profile screen: HP trend chart (weekly/monthly), streak data, evolution log | ADR-002, ADR-004 |
| U9 | Onboarding: daily task goal setup screen | ADR-004 |
| U10 | In-app notification banner fallback UI (when permission denied) | ADR-003 |

---

## Logic Layer — Joshua Couto

| ID | Task | ADR |
|---|---|---|
| L1 | HP ratio engine: (completed tasks / daily goal) × 100 | ADR-004 |
| L2 | HP state classifier: map HP % to Thriving / Steady / Strained / Flickering | ADR-004 |
| L3 | Task cost logic: adding task subtracts HP, completing restores it | ADR-004 |
| L4 | Daily Spark selection algorithm: randomize one task for bonus HP | ADR-003, ADR-004 |
| L5 | Bonfire Mode trigger: detect full HP on Daily Spark completion | ADR-003, ADR-004 |
| L6 | Streak calculation logic from daily HP history snapshots | ADR-004 |
| L7 | Quest recurrence logic: Daily / Weekly / Biweekly / Monthly / Custom cadences | ADR-004 |
| L8 | Notification scheduling logic: morning, midday (randomized), midnight triggers | ADR-003 |
| L9 | Deep link routing logic: notification tap navigates to correct tab/screen | ADR-002, ADR-003 |

---

## Data Layer — Aaron Reid

| ID | Task | ADR |
|---|---|---|
| D1 | Expo + TypeScript project init, dependency installs, build verification | ADR-001 |
| D2 | Expo Router folder scaffold: app/(tabs)/ with all screen files | ADR-002 |
| D3 | AsyncStorage module: read/write HP value and Ember visual state on app open | ADR-004 |
| D4 | Firebase init: Firestore config, environment variables, security rules | ADR-004 |
| D5 | Firestore schema design: tasks, quests, HP history, streaks, evolution state | ADR-004 |
| D6 | HP sync contract: AsyncStorage first-write then async Firestore update | ADR-004 |
| D7 | Task CRUD: Firestore create, read, update, delete for task records | ADR-004 |
| D8 | Quest CRUD: Firestore operations with recurring tag support | ADR-004 |
| D9 | Daily HP snapshot writes to Firestore for history and streak tracking | ADR-004 |
| D10 | Offline degradation: AsyncStorage-only mode when Firestore unreachable | ADR-004 |
| D11 | Android notification channel config (Morning, Spark, Reckoning channels) | ADR-003 |
| D12 | Notification permission request and denial graceful fallback | ADR-003 |

---

## Who Owns What

Two kinds of logic. They don't overlap.

**Business logic (Josh)** — app rules that exist whether or not there's a UI. The HP formula. Which state Ember is in. Whether Bonfire triggers.

**Interaction logic (Kaley)** — behaviour that only exists because there's a UI. What Thriving looks like. How the HP bar animates. Which tab is selected.

> Josh answers: *"Is Ember Thriving right now?"*
> Kaley answers: *"What does Thriving look and feel like?"*

The only connection between the two is a prop. The screen calls Josh's hook, gets a value back, and passes it down to the component as a prop. That's the entire handoff.

| Work | File | Who |
|---|---|---|
| Read HP from AsyncStorage | `services/AsyncStorageService.ts` | Aaron |
| Calculate HP ratio | `hooks/useEmber.ts` | Josh |
| Classify HP into a creature state | `hooks/useEmber.ts` | Josh |
| Determine if Bonfire should trigger | `hooks/useEmber.ts` | Josh |
| Write a completed task to Firestore | `services/FirestoreService.ts` | Aaron |
| Animate the HP bar when the value changes | `components/ui/HPBar.tsx` | Kaley |
| Decide what Thriving looks and feels like | `components/ember/EmberCreature.tsx` | Kaley |
| Track which filter tab is active | `components/quests/QuestFilterTabs.tsx` | Kaley |
| Handle the + / − on the HP cost stepper | `components/tasks/HPCostCalculator.tsx` | Kaley |

**Stays inside components:**
- Reanimated animations triggered by a prop change
- `useState` for local interaction: selected tab, stepper value, open/closed toggles
- `onPress` handlers that fire a callback prop up to the screen

**Never inside components:**
- Reading from AsyncStorage or Firestore
- Running the HP formula or classifying states
- Scheduling notifications

---

## Component Model

### `components/ui/` — the base layer

Everything else builds on top of these primitives. Screens don't render most of these directly — higher-level components use them internally.

- **`Card`** — styled container: consistent padding, background colour, border radius. Used internally by `DailySparkCard`, `QuestCard`, and `TaskListItem`. Changing `Card` changes the look of all three at once.
- **`Button`** — used by `DailySparkCard` (complete the Spark), the task edit screen (save), and onboarding (confirm goal). Accepts `label`, `onPress`, and optional `variant`.
- **`Badge`** — used inside `TaskListItem` for priority and tag labels, and in the task edit screen for the priority selector. Takes `label` and `color` from `constants/Colors.ts`.
- **`HPBar`** — rendered directly by the Home screen. Gets a number, animates the bar width. Nothing wraps it.
- **`NotificationBanner`** — rendered by the root layout, not any screen. Floats above all tabs when notification permission is denied.

### `components/ember/` — how the creature works

- **`EmberCreature`** — rendered by the Home screen. Takes a `state` prop and internally calls `EmberAnimations` to drive Reanimated transitions.
- **`EmberAnimations`** — never imported by a screen. Lives inside `EmberCreature` only. Think of it as the engine, not a component you place yourself.
- **`DailySparkCard`** — uses `Card` as its outer shell and `Button` for the completion action.
- **`BonfireIndicator`** — renders only when `isBonfire` is `true`. No sub-components. Home screen renders it conditionally.

### `components/tasks/` and `components/quests/`

- **`TaskListItem`** — uses `Card` as its container and `Badge` for labels. Task list screen renders these in a `FlatList`.
- **`HPCostCalculator`** — self-contained. No sub-components. Task edit screen passes in the current value and listens to `onCostChange`.
- **`QuestCard`** — uses `Card` as its container. Fires `onPress` up to the screen, which calls `router.push`.
- **`QuestFilterTabs`** — self-contained. Fires `onSelect` up to the quests screen.

### `components/profile/`

All three get their data as props from the Profile screen. None read from Firestore directly.

- **`HPTrendChart`** — handles its own weekly/monthly toggle with internal `useState`. Screen passes the full history array.
- **`StreakDisplay`** and **`EvolutionLog`** — purely display. Receive data and render it.

---

## Data Flow — Home Screen End to End

```
Aaron                           Josh                            Kaley
──────────────────────          ──────────────────────          ──────────────────────
AsyncStorageService             useEmber()                      HomeScreen
  reads HP from device    ───►    runs HP formula (L1)    ───►    calls useEmber()
                                  classifies state (L2)           calls useDailySpark()
                                  checks Bonfire (L5)             passes values down as props
                                  returns:                              │
                                  { hp: 72,                            ├─► <EmberCreature state="Steady" />
                                    state: "Steady",                   ├─► <HPBar value={72} state="Steady" />
                                    isBonfire: false }                 ├─► <DailySparkCard task={spark} />
                                                                       └─► {isBonfire && <BonfireIndicator />}
```
