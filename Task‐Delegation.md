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
