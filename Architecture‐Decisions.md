# Architecture Decisions

Four ADRs were completed during Phase 2. Each decision is documented below with rationale and rejected alternatives.

---

## ADR-001: Development Framework

**Decision:** React Native + Expo with TypeScript

**Rationale:**
- Full team familiarity from CPRG-303-C coursework
- Expo managed workflow reduces native build overhead in a 3-week sprint
- Expo Router maps cleanly to the four-screen structure
- Reanimated supports creature state animations

**Rejected:** Ionic, Cordova, Framework7, NativeScript

---

## ADR-002: Navigation Strategy

**Decision:** Tab navigation at top level, nested stack navigators per tab

**Four Tabs:**

| Tab | Content |
|---|---|
| Home (Ember) | Creature display, HP bar, Daily Spark prompt, Bonfire indicator |
| Quests | Today + recurring quests |
| Tasks | Task list with HP cost preview |
| Profile | HP trend chart, streak data, evolution log, goal config |

**Rejected:** Single stack (linear, incompatible with parallel features), Drawer navigation (hides nav), Bottom tabs with no nested stacks (no drill-down)

---

## ADR-003: Device Permissions & Hardware Integration

**Decision:** Push notifications only via `expo-notifications`

**Rationale:**
- Minimal permission footprint reduces install friction
- Each notification maps to Ember's three-phase daily loop
- Graceful degradation via in-app banner when permission is denied

> Note: This ADR covers software permissions, not hardware access. The "Hardware Integration" label is a course rubric requirement.

**Rejected/Deferred:** Camera, GPS, Biometric (deferred — no sensitive data at MVP), Text-to-speech

---

## ADR-004: Database & Storage Strategy

**Decision:** Hybrid — AsyncStorage + Firebase Firestore

| Layer | Technology | What it stores |
|---|---|---|
| AsyncStorage | Local only | Current HP value + visual state |
| Firestore | Cloud (Firebase) | Tasks, HP history, quests, streaks, evolution state |

**Rationale:**
- Reinstall persistence (Firestore)
- Zero-latency HP reads on app open (AsyncStorage)
- Date-filtered HP queries for history/streaks (Firestore)
- Team is concurrently learning Firebase — zero ramp-up cost

**Rejected:** Local-only (no reinstall persistence), Firestore-only (unacceptable latency on most-accessed value), AsyncStorage-only (fragile for relational data), Supabase (higher setup overhead, no team familiarity)
