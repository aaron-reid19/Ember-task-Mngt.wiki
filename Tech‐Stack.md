# Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Native + Expo (managed workflow) |
| Language | TypeScript |
| Navigation | Expo Router (file-based) |
| Animations | Reanimated |
| Local Storage | AsyncStorage — current HP + visual state only |
| Cloud Storage | Firebase Firestore — all structured data |
| Notifications | expo-notifications |

---

## Storage Strategy

AsyncStorage and Firestore are **not redundant** — they store different things:

- **AsyncStorage** holds the current live HP value for zero-latency reads on app open
- **Firestore** holds historical snapshots, tasks, quests, streaks, and evolution state for persistence across reinstalls

**Sync contract:** AsyncStorage is written first on every HP change. Firestore receives the same update asynchronously. On app open, AsyncStorage renders immediately while Firestore hydrates the background data.

---

## File Structure

```
app/
  (tabs)/
    index.tsx         → Home / Ember dashboard
    quests.tsx        → Quest Board
    tasks/
      index.tsx       → Task list
      [id].tsx        → Edit task (nested stack)
    profile.tsx       → Profile, history & settings
```
