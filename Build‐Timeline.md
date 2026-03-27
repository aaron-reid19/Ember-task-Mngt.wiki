# Build Timeline

**Target:** April 13 · 18 days · 4 waves

Structured so each wave unblocks the next. Tasks marked with `needs:` cannot start until those dependencies exist.

---

## Wave 1 — Foundation · Mar 26–28

> The shared contracts. Everything else depends on this wave being done first.

**Aaron**
- [ ] `D1` Init Expo project, install all dependencies, verify Android build runs
- [ ] `D2` Scaffold folder structure — create all screen files as empty stubs
- [ ] `D4` Firebase init: Firestore config, environment variables, security rules
- [ ] `D5` Firestore schema: tasks, quests, HP history, streaks, evolution state

**Josh**
- [ ] Write stub versions of all hooks returning hardcoded data so Kaley can build screens without waiting for live data

**Kaley**
- [ ] Write `types/ember.ts`, `types/task.ts`, `types/quest.ts`, `types/index.ts`
- [ ] Write `constants/Colors.ts`, `constants/Typography.ts`, `constants/Spacing.ts`, `constants/EmberStates.ts`

---

## Wave 2 — Core Data + Independent UI · Mar 29–Apr 3

> Aaron builds storage. Josh builds core logic. Kaley builds all screens that don't need live data.

**Aaron**
- [ ] `D3` AsyncStorage module: read/write HP and visual state · `needs: D1`
- [ ] `D6` HP sync contract: AsyncStorage first, Firestore async · `needs: D3, D4`
- [ ] `D7` Task CRUD in Firestore · `needs: D4, D5`
- [ ] `D8` Quest CRUD in Firestore · `needs: D4, D5`
- [ ] `D11` Android notification channels · `needs: D1`
- [ ] `D12` Notification permission request + denial fallback · `needs: D11`

**Josh**
- [ ] `L1` HP ratio engine: `(completed / goal) × 100` · `needs: types/ember.ts`
- [ ] `L2` HP state classifier: maps HP % to a state label · `needs: L1, EmberStates.ts`
- [ ] `L3` Task cost logic: add subtracts HP, complete restores · `needs: L1`
- [ ] `L7` Quest recurrence logic: all cadence types · `needs: types/quest.ts`

**Kaley**
- [ ] `U9` Onboarding screen · `needs: D2, types, constants`
- [ ] `U6` Task list screen · `needs: D2, stub hooks`
- [ ] `U4` Quest Board screen · `needs: D2, stub hooks`
- [ ] `U5` Quest detail screen · `needs: D2`
- [ ] `U10` Notification banner · `needs: D2, D12`
- [ ] Build `components/ui/` primitives: `Card`, `Button`, `Badge`, `HPBar`, `NotificationBanner`

---

## Wave 3 — Integration · Apr 4–8

> Real hooks replace stubs. Screens wire to live data. Creature comes together.

**Aaron**
- [ ] `D9` Daily HP snapshot writes · `needs: D6, D7`
- [ ] `D10` Offline degradation: AsyncStorage-only fallback · `needs: D3, D6`

**Josh**
- [ ] `L4` Daily Spark selection algorithm · `needs: L1, D7`
- [ ] `L5` Bonfire Mode trigger · `needs: L1, L4`
- [ ] `L6` Streak calculation · `needs: D9`
- [ ] `L8` Notification scheduling · `needs: D11, D12`
- [ ] `L9` Deep link routing: notification tap goes to correct screen · `needs: L8, D2`
- [ ] Replace all stub hooks with real implementations · `needs: L1–L7, D3, D6`

**Kaley**
- [ ] `U3` Creature state animations with Reanimated · `needs: types/ember.ts, EmberStates.ts`
- [ ] `U1` Home screen wired to `useEmber()` · `needs: U3, L2 stub or real`
- [ ] `U2` Daily Spark card + Bonfire indicator · `needs: U1, L4 stub or real`
- [ ] `U7` Task edit screen + HP cost calculator · `needs: D2, D7`
- [ ] Build remaining feature components: `EmberCreature`, `DailySparkCard`, `BonfireIndicator`, `TaskListItem`, `HPCostCalculator`, `QuestCard`, `QuestFilterTabs`

---

## Wave 4 — Completion + Polish · Apr 9–11

> Profile screen, final wiring, consistency pass.

**Aaron**
- [ ] End-to-end test: offline mode, HP sync, Firestore reads on fresh install

**Josh**
- [ ] End-to-end test: HP formula, state transitions, Bonfire trigger, notifications

**Kaley**
- [ ] `U8` Profile screen · `needs: D9, L6`
- [ ] Build profile components: `HPTrendChart`, `StreakDisplay`, `EvolutionLog`
- [ ] Swap all stub hooks for real implementations · `needs: Wave 3 complete`
- [ ] Navigation polish: tab persistence, back button behaviour, deep links
- [ ] Visual consistency pass across all screens

---

## Apr 12 — Final Buffer Day

- [ ] Final Android build verified on emulator
- [ ] All screens reachable, no crashes on main flows
- [ ] README updated
- [ ] Any last fixes before submission

---

## Apr 13 — Submission Day 🎯