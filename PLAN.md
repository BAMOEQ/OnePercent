# OnePercent — Goal Tracker with AI Verification

## Context

Greenfield app (empty repo). The user wants a goal-oriented mobile app: tap **+** to add a goal; inside each goal is a tracker where the user submits a **video or text check-in**. AI summarizes the submission and judges whether it aligns with the goal. Aligned check-ins feed **streaks + a progress history**.

Decisions made with the user:
- **Platform:** Cross-platform mobile → **React Native + Expo (TypeScript)**
- **Data:** Local-first, no accounts — SQLite on device, clean repository layer so a backend can be added later
- **AI:** **Full video understanding via the Gemini API** (free tier, no credit card; natively accepts video). Gemini also handles text check-ins — one provider, one key. AI layer built as a swappable module.
- **Tracking:** Streaks + per-goal timeline/calendar of check-ins
- **Active recall:** After 3 consecutive days of check-ins, or at the end of each week, the app quizzes the user with AI-generated questions about their previous submissions (reinforces learning/reflection on the goal work)

## Architecture

```
Expo app (React Native + TypeScript, Expo Router)
├── UI screens (Home, New Goal, Goal Detail, Check-In, Check-In Result)
├── Data layer: expo-sqlite behind a repository interface (goals, check-ins)
├── Media: expo-camera / expo-image-picker → video saved to app documents dir
└── AI layer: aiVerifier interface
    └── GeminiVerifier (default): uploads video via Gemini Files API,
        or sends text; returns { summary, aligned, confidence, reasoning }
```

### Data model (SQLite)

- **goals**: `id, title, description (what counts as evidence), cadence ('daily'|'weekly'), createdAt, archivedAt`
- **check_ins**: `id, goalId, type ('video'|'text'), mediaUri, text, aiSummary, aligned (bool), confidence, reasoning, overridden (bool), overrideNote, createdAt`
- **recall_sessions**: `id, goalId, trigger ('3-day-streak'|'weekly'), questionsJson, answersJson, feedbackJson, score, createdAt`
- Streak is **computed** from check_ins (no stored counter to drift): consecutive days/weeks with ≥1 aligned check-in.

### AI verification flow

1. User records/picks a video (capped ~60s to stay within free-tier limits) or writes text.
2. Check-in saved locally with status `pending`.
3. `GeminiVerifier` sends: goal title + description + the video (Gemini Files API upload) or text.
4. Prompt asks Gemini to return structured JSON: `{ summary, aligned, confidence, reasoning }`.
5. Result stored on the check-in; aligned → extends streak. User can **override** a "not aligned" verdict with a note (marked as manual override, shown differently in the timeline).
6. Failures (offline, quota) leave check-in `pending` with a retry button — evidence is never lost.

### Active recall flow

1. **Trigger check** runs on app open / goal-detail view: a goal becomes "recall due" when it has (a) 3 consecutive days with an aligned check-in since the last recall session, or (b) it's the end of the week (Sunday+) with ≥1 check-in that week and no weekly recall done yet.
2. When due, the goal card / detail screen shows a **"Recall quiz ready"** banner.
3. `GeminiVerifier.generateRecallQuestions()` sends the goal + the AI summaries of the check-ins in the recall window and asks for 3–5 short questions that test the user's memory of what they actually did/learned (structured JSON).
4. User answers each question in text; answers are sent back to Gemini for **grading + feedback** (per-question correct/partial/missed + a short encouraging summary and score).
5. Session stored in `recall_sessions` and shown in the goal timeline. Recall is supplemental — skipping or scoring low never breaks a streak.

**Why summaries, not raw videos:** the check-in AI summaries are already stored locally, so quiz generation is cheap (text-only Gemini call) and works even after videos are deleted.

**API key:** stored via `expo-secure-store`; user pastes their free Google AI Studio key in a one-time settings screen. (This keeps the app free to run and avoids shipping a backend. If the app is ever distributed publicly, add a tiny proxy — noted as future work.)

## Screens

1. **Home** — list of goal cards (title, current streak 🔥, last check-in), FAB **+** button
2. **New Goal** — title, "what counts as proof" description, cadence (daily/weekly)
3. **Goal Detail** — streak header, calendar/timeline of check-ins (aligned / not / overridden / pending), **Check In** button
4. **Check In** — choose video (record or pick) or text; submit → processing spinner
5. **Result** — AI summary + verdict (aligned ✅ / not aligned ❌ + reasoning); if not aligned, "I did do it" override with note
6. **Recall Quiz** — one question at a time, text answers, then a graded results screen with per-question feedback and score; entered from the "Recall quiz ready" banner
7. **Settings** — Gemini API key entry, about

## Implementation phases

1. **Scaffold**: `create-expo-app` (TypeScript, Expo Router), SQLite setup, repository layer, seedable dev data
2. **Goals CRUD + Home/New Goal/Goal Detail screens** with computed streaks (text-only placeholder check-ins to prove the loop)
3. **Text check-ins + Gemini text verification** (verifier interface + structured JSON prompt + settings screen for the API key)
4. **Video check-ins**: camera/picker, local storage, Gemini Files API upload + video verification
5. **Active recall**: trigger logic (3 consecutive days / weekly), question generation from stored summaries, quiz screen, AI grading + feedback, sessions in timeline
6. **Polish**: override flow, pending/retry states, calendar view, empty states

## Key packages

`expo`, `expo-router`, `expo-sqlite`, `expo-camera`, `expo-image-picker`, `expo-secure-store`, `expo-file-system`, `@google/genai` (official Gemini SDK, supports Files API video upload)

## Verification

- Run with `npx expo start` on iOS/Android via Expo Go (camera requires a real device for video capture; simulator can use picker with sample video)
- Manual E2E: create goal → text check-in → verify Gemini verdict renders and streak increments → video check-in → verify upload + verdict → override flow → kill/reopen app to confirm persistence
- Unit tests (jest) for streak computation, recall-due trigger logic (3-consecutive-day and end-of-week cases), and the verifier's JSON parsing (mock Gemini responses)
- Manual recall E2E: seed 3 consecutive days of aligned check-ins → confirm quiz banner appears → take quiz → verify grading renders and session shows in timeline

## Future work (explicitly out of scope for v1)

Accounts/sync backend, push-notification reminders, social/accountability features, shipping a hosted API proxy for the Gemini key
