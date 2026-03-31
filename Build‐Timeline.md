# Ember — Revised Build Timeline

**Due:** April 15 · **Buffer:** April 14 · **Starting from:** March 30 · **4 waves**

> Starting fresh today. Everything has been re-sequenced. Each wave unblocks the next — tasks marked `needs:` cannot start until those dependencies are done.

---

## Wave 1 — Foundation · Mar 30–Apr 1

> Shared contracts only. Nothing else can start until these exist.

**Aaron**
- [ ] `D1` Init Expo project, install all dependencies (Reanimated, expo-notifications, AsyncStorage, Firebase), verify Android build runs
- [ ] `D2` Scaffold Expo Router folder structure — create all screen files as empty stubs (`app/(tabs)/`)
- [ ] `D4` Firebase init: Firestore config, environment variables, security rules
- [ ] `D5` Firestore schema: tasks, quests, HP history, streaks, evolution state

**Josh**
- [ ] Write stub versions of all hooks returning hardcoded data so Kaley can build screens without waiting for live data
  - Stubs needed: `useEmber()`, `useTasks()`, `useQuests()`, `useStreak()`, `useDailySpark()`

**Kaley**
- [ ] Write `types/ember.ts`, `types/task.ts`, `types/quest.ts`, `types/index.ts`
- [ ] Write `constants/Colors.ts`, `constants/Typography.ts`, `constants/Spacing.ts`, `constants/EmberStates.ts`

> ✅ **Wave 1 exit criteria:** Android build runs, folder structure exists, types + constants written, stubs returning hardcoded data.

---

## Wave 2 — Core Data + Independent UI · Apr 2–6

> Aaron builds storage. Josh builds logic. Kaley builds all screens that don't need live data yet.

**Aaron**
- [ ] `D3` AsyncStorage module: read/write HP and visual state · `needs: D1`
- [ ] `D6` HP sync contract: AsyncStorage first, Firestore async · `needs: D3, D4`
- [ ] `D7` Task CRUD in Firestore · `needs: D4, D5`
- [ ] `D8` Quest CRUD in Firestore · `needs: D4, D5`
- [ ] `D11` Android notification channels (Morning, Spark, Reckoning) · `needs: D1`
- [ ] `D12` Notification permission request + denial fallback · `needs: D11`

**Josh**
- [ ] `L1` HP ratio engine: `(completed / goal) × 100` · `needs: types/ember.ts`
- [ ] `L2` HP state classifier: maps HP % → Thriving / Steady / Strained / Flickering · `needs: L1, EmberStates.ts`
- [ ] `L3` Task cost logic: adding a task subtracts HP, completing restores it · `needs: L1`
- [ ] `L7` Quest recurrence logic: all cadence types (Daily / Weekly / Biweekly / Monthly / Custom) · `needs: types/quest.ts`

**Kaley**
- [ ] `U9` Onboarding screen · `needs: D2, types, constants`
- [ ] `U6` Task list screen · `needs: D2, stub hooks`
- [ ] `U4` Quest Board screen · `needs: D2, stub hooks`
- [ ] `U5` Quest detail screen · `needs: D2`
- [ ] `U10` In-app notification banner fallback · `needs: D2, D12`
- [ ] Build `components/ui/` primitives: `Card`, `Button`, `Badge`, `HPBar`, `NotificationBanner`

> ✅ **Wave 2 exit criteria:** All screens render with stub data, HP logic computable, Firestore CRUD working, notifications permissioned.

---

## Wave 3 — Integration · Apr 7–10

> Real hooks replace stubs. Screens wire to live data. Creature comes together.

**Aaron**
- [ ] `D9` Daily HP snapshot writes to Firestore · `needs: D6, D7`
- [ ] `D10` Offline degradation: AsyncStorage-only fallback when Firestore unreachable · `needs: D3, D6`

**Josh**
- [ ] `L4` Daily Spark selection algorithm · `needs: L1, D7`
- [ ] `L5` Bonfire Mode trigger: detect full HP on Spark completion · `needs: L1, L4`
- [ ] `L6` Streak calculation from daily HP snapshots · `needs: D9`
- [ ] `L8` Notification scheduling (morning, randomized midday, midnight) · `needs: D11, D12`
- [ ] `L9` Deep link routing: notification tap opens correct screen · `needs: L8, D2`
- [ ] Replace all stub hooks with real implementations · `needs: L1–L7, D3, D6`

**Kaley**
- [ ] `U3` Creature state animations with Reanimated · `needs: types/ember.ts, EmberStates.ts`
- [ ] `U1` Home screen wired to `useEmber()` · `needs: U3, L2 stub or real`
- [ ] `U2` Daily Spark card + Bonfire indicator · `needs: U1, L4 stub or real`
- [ ] `U7` Task edit screen + HP cost calculator · `needs: D2, D7`
- [ ] Build remaining feature components: `EmberCreature`, `DailySparkCard`, `BonfireIndicator`, `TaskListItem`, `HPCostCalculator`, `QuestCard`, `QuestFilterTabs`

> ✅ **Wave 3 exit criteria:** All screens running on live data, animations working, notifications firing, deep links routing correctly.

---

## Wave 4 — Completion + Polish · Apr 11–13

> Profile screen, final wiring, consistency pass.

**Aaron**
- [ ] End-to-end test: offline mode, HP sync, Firestore reads on fresh install
- [ ] Fix any data/sync bugs surfaced by integration testing

**Josh**
- [ ] End-to-end test: HP formula edge cases, state transitions, Bonfire trigger, notification timing
- [ ] Fix any logic bugs surfaced by integration testing

**Kaley**
- [ ] `U8` Profile screen · `needs: D9, L6`
- [ ] Build profile components: `HPTrendChart`, `StreakDisplay`, `EvolutionLog`
- [ ] Swap all remaining stub hooks for real implementations · `needs: Wave 3 complete`
- [ ] Navigation polish: tab persistence, back button behaviour, deep links
- [ ] Visual consistency pass across all screens

> ✅ **Wave 4 exit criteria:** All screens complete, no crashes on main flows, profile data accurate.

---

## Apr 14 — Buffer Day 🛟

> Flex day. Use it only if needed.

- [ ] Final Android build verified on emulator
- [ ] All screens reachable, no crashes on main flows
- [ ] README updated
- [ ] Last fixes before submission

---

## Apr 15 — Submission Day 🎯