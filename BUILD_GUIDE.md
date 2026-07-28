# 🪨 OnePercent Build Guide (Caveman Edition)

Me build app. App track goals. Camera prove goal done. Robot brain (Gemini) check proof. Fire streak grow. 🔥

Each stage small. Do stage. See app work. Grunt happy. Do next stage.

> Big-brain details live in [PLAN.md](PLAN.md). This file = what to type + why, in small words.

---

## Stage 0 — Make Fire (Initialization)

**Caveman say:** Before hunt, need spear. Spear = Node + Expo. Expo make phone app without pain.

**Check you have Node (need version 18 or bigger):**

```bash
node --version
```

No Node? Get from https://nodejs.org (LTS one). Then come back.

**Make the app skeleton (run INSIDE this folder):**

```bash
npx create-expo-app@latest .
```

This drop many files in folder. It include **Expo Router** already (Router = how you walk between screens, like paths between caves).

**Wake the app:**

```bash
npx expo start
```

- Phone: install **Expo Go** app from app store, scan the QR code in terminal.
- Or press `i` for iPhone simulator / `a` for Android emulator (if installed).

**Clean the example junk:**

```bash
npm run reset-project
```

This move demo screens away, give you empty `app/` folder to build in.

✅ **Stage done when:** you see app on phone say hello-ish things. Me see app. Me happy.

---

## Stage 1 — Make Cave Storage (Database)

**Caveman say:** Goals must survive when app die. Carve into stone. Stone = SQLite on phone.

**Install stone tablet:**

```bash
npx expo install expo-sqlite
```

**What to build (small files, one job each):**

- `db/schema.ts` — make tables: `goals`, `check_ins`, `recall_sessions` (columns in PLAN.md)
- `db/goalsRepo.ts` — add goal, list goals, archive goal
- `db/checkInsRepo.ts` — add check-in, list check-ins for goal
- `lib/streak.ts` — count fire: how many days in a row have aligned check-in. **No store streak number. Always count from stone.** Number that stored can lie. Counting never lie.

✅ **Stage done when:** you add fake goal in code, kill app, open app, goal still there. Stone remember.

---

## Stage 2 — Make Goal Screens (The + Button)

**Caveman say:** Now make things eyes can touch.

No new install. Just build screens in `app/` folder:

- `app/index.tsx` — **Home**: list of goal cards (name, 🔥 streak). Big **+** button floating in corner.
- `app/goal/new.tsx` — **New Goal**: type name, type "what counts as proof" (VERY IMPORTANT — robot brain read this later to judge you), pick daily or weekly.
- `app/goal/[id].tsx` — **Goal Detail**: streak on top, list of check-ins under, big **Check In** button.

For now, Check In button just save a text note straight to stone. No robot yet. Robot come Stage 3.

**Run app while building (leave running, it reload when you save file):**

```bash
npx expo start
```

✅ **Stage done when:** tap + → make goal → see goal on home → tap goal → fake check-in → streak show 1. Loop complete. Grunt loud.

---

## Stage 3 — Wake Robot Brain (Gemini, Text First)

**Caveman say:** Now robot judge if you really did thing. Start with words. Video later — words easier to learn on.

**Get free robot key:** go to https://aistudio.google.com → "Get API key" → copy it. Free. No money rock needed.

**Install robot talker + secret pocket:**

```bash
npm install @google/genai
npx expo install expo-secure-store
```

**What to build:**

- `app/settings.tsx` — screen where you paste robot key one time. Key go in secret pocket (`expo-secure-store`), not in code. **NEVER carve key into code file. Code file go to git. Whole tribe see key. Bad.**
- `ai/verifier.ts` — the interface (shape of what robot must answer): `{ summary, aligned, confidence, reasoning }`
- `ai/geminiVerifier.ts` — send goal name + proof-description + your text to Gemini, demand JSON answer back
- `app/goal/[id]/check-in.tsx` — real check-in screen: write what you did → spinner → robot verdict
- `app/goal/[id]/result.tsx` — show robot summary + ✅ aligned or ❌ not aligned. If robot wrong, "Me DID do thing!" override button with note.

**If robot fail (no internet, quota gone):** check-in stay `pending` in stone with retry button. Proof never lost. Proof sacred.

✅ **Stage done when:** goal = "run every day", you type "I ran 5km in park" → robot say ✅. You type "I ate cake on couch" → robot say ❌. Robot judge good.

---

## Stage 4 — Robot Watch Video 🎥

**Caveman say:** Words can lie. Video hard to lie. Point camera at self doing thing.

**Install eye tools:**

```bash
npx expo install expo-camera expo-image-picker expo-file-system
```

**What to build:**

- Add to check-in screen: **Record Video** (expo-camera) or **Pick Video** (expo-image-picker). Cap ~60 seconds — free robot tier not want feature-length film.
- Save video into app folder (expo-file-system) → save path in stone.
- In `ai/geminiVerifier.ts`: upload video with Gemini **Files API**, wait for it to say ready, then ask same JSON question — "this video match goal?"

**Important grunt:** camera not work in simulator. Use REAL phone with Expo Go for this stage. Simulator only good for pick-video path.

✅ **Stage done when:** record video of doing thing → robot describe what it saw → verdict correct → streak grow. Magic. But not magic. Robot.

---

## Stage 5 — Memory Test (Active Recall) 🧠

**Caveman say:** Doing thing good. REMEMBERING thing better. After 3 fire days in a row, or when week end, robot ask you questions about what you did. Brain get strong like legs.

No new install. Build:

- `lib/recallDue.ts` — the "is quiz ready?" check. Ready when: **3 days in row aligned** since last quiz, OR **week over** and no weekly quiz done. Run check when app open.
- Banner on goal card/detail: "🧠 Recall quiz ready!"
- `ai/geminiVerifier.ts` add: `generateRecallQuestions()` — send stored check-in **summaries** (not videos again — summaries already in stone, cheap) → get 3–5 questions back
- `app/goal/[id]/recall.tsx` — one question at a time, you type answer
- Send answers back to robot → robot grade each (got it / half got it / missed) + kind words + score → save session in `recall_sessions` → show in timeline

**Sacred rule:** bad quiz score NEVER break streak. Quiz = friend, not club.

✅ **Stage done when:** fake 3 days of check-ins in stone → banner appear → take quiz → get graded → session in timeline.

---

## Stage 6 — Polish Rock Until Shiny ✨

**Caveman say:** App work. Now make app nice.

**Install test spear:**

```bash
npx expo install jest-expo jest --dev
npm test
```

**Do:**

- Write tests for `lib/streak.ts` and `lib/recallDue.ts` (date math = where bugs hide, like snakes)
- Write test for JSON parsing of robot answers (robot sometimes answer weird — parse must not die)
- Calendar view of check-ins on goal detail
- Empty states ("No goals yet. Tap + to start.")
- Loading spinners everywhere robot thinks
- Pending/retry flow polish

✅ **Stage done when:** `npm test` all green, app feel good in hand, you show friend and friend grunt approval.

---

## The Whole Hunt, One Picture

| Stage | You get | New commands |
|---|---|---|
| 0 | App skeleton runs on phone | `npx create-expo-app@latest .` |
| 1 | Data survives app death | `npx expo install expo-sqlite` |
| 2 | + button, goals, streaks | — |
| 3 | Robot judges text check-ins | `npm install @google/genai`, `npx expo install expo-secure-store` |
| 4 | Robot judges VIDEO | `npx expo install expo-camera expo-image-picker expo-file-system` |
| 5 | Recall quizzes | — |
| 6 | Tests + polish | `npx expo install jest-expo jest --dev` |

Me done talking. You go build. 🪨🔥
kffk 