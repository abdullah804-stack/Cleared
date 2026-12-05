<div align="center">

<img src="assets/images/icon.png" alt="Cleared" width="76" />

# Cleared

**Track. Understand. Care.**

An AI dental companion. Describe what's wrong, approve the plan, and never miss the visit.

[![Platform](https://img.shields.io/badge/platform-Android%20%C2%B7%20iOS-0AD1C8?style=for-the-badge&labelColor=0A0F14)](https://github.com/abdullah804-stack/Cleared)
[![Expo](https://img.shields.io/badge/Expo-SDK%2058%20%2B%20Router-0AD1C8?style=for-the-badge&labelColor=0A0F14)](#stack)
[![Backend](https://img.shields.io/badge/backend-Supabase%20Edge-0AD1C8?style=for-the-badge&labelColor=0A0F14)](#stack)
[![LLM](https://img.shields.io/badge/LLM-OpenRouter-0AD1C8?style=for-the-badge&labelColor=0A0F14)](#stack)
[![Tests](https://img.shields.io/badge/tests-Jest-0AD1C8?style=for-the-badge&labelColor=0A0F14)](#commands)

</div>

<img src="docs/screenshots/hero.webp" alt="Cleared — Track. Understand. Care." width="100%" />

Most people put off the dentist until the pain is unbearable. Finding a clinic, guessing the cost and
remembering aftercare is a hassle — so Cleared turns one sentence into a plan you can actually follow.

> _"My tooth hurts — find a dentist open Saturday, within my budget."_

Ask that in English or Urdu and Cleared asks a few triage questions (pain level, how long, swelling,
fever), then builds a step-by-step plan: **find nearby dentists → check slots → book → prepare a
checklist → schedule reminders**. You see the whole plan before anything runs. Edit it, delete steps,
approve it, or execute one step at a time.

## See it

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/plan.webp" alt="Triage questions and the plan review screen" /></td>
    <td width="50%"><img src="docs/screenshots/answers.webp" alt="Ask Cleared chat and the Get help screen" /></td>
  </tr>
  <tr>
    <td align="center"><b>Describe it. Get a plan.</b><br/>20 seconds of triage, an estimated cost, and a plan you approve before it runs.</td>
    <td align="center"><b>Dental answers. Anytime.</b><br/>A chat that says it is an AI, plus first-aid steps that work offline.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/care.webp" alt="Track and learn, and Your care" /></td>
    <td width="50%"><img src="docs/screenshots/family.webp" alt="Family profiles and the More screen" /></td>
  </tr>
  <tr>
    <td align="center"><b>Your care. Tracked.</b><br/>Pain journal, photo timeline, cost estimator, community prices, recovery and visit notes.</td>
    <td align="center"><b>Care for the whole family.</b><br/>Profiles for the people you look after, kids' brushing timer, Ramadan mode.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/appointment.webp" alt="Appointment confirmation card" /></td>
    <td width="50%"><img src="docs/screenshots/visits.webp" alt="My Visits list with past appointments" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>Book it. Never miss it.</b><br/>A confirmed appointment with a countdown and a reminder, and every past visit with notes and book-again.</td>
  </tr>
</table>

> These are design screenshots of the screens, not captures of a running build.

## The agent runs as a state machine

The AI proposes; you approve; the agent executes. Every state is explicit, and a failed step can be
retried or skipped instead of losing the whole plan.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> PLANNING: you describe a symptom
    PLANNING --> AWAITING_APPROVAL: plan validates
    PLANNING --> FAILED_PLANNING: bad or empty plan
    AWAITING_APPROVAL --> EXECUTING: approve
    AWAITING_APPROVAL --> IDLE: cancel
    EXECUTING --> STEP_FAILED: a tool fails
    STEP_FAILED --> EXECUTING: retry
    STEP_FAILED --> EXECUTING: skip
    STEP_FAILED --> PAUSED
    PAUSED --> EXECUTING: resume
    EXECUTING --> COMPLETED
    COMPLETED --> IDLE
    EXECUTING --> ABORTED: stop
    ABORTED --> IDLE
```

Two decisions make this safe to ship:

- **LLM output is untrusted.** The reply is validated against a Zod schema
  (`shared/schema.ts`) and the step's `tool` must be one of seven known tools, with at most
  10 steps. Anything else is rejected, not executed.
- **The plan is the UI.** `app/plan.tsx` renders steps as pending / running / done / failed / skipped,
  shows the failure reason, and lets you change the budget or ask for a different priority
  (cheapest, fastest, closest) before approving.

| Tool                     | What it does                                                 |
| ------------------------ | ------------------------------------------------------------ |
| `analyze_symptoms`       | Reads the described symptom and returns a plain-language read |
| `search_dentists`        | Finds matching clinics, with price and distance              |
| `check_availability`     | Looks up open slots for a clinic                              |
| `book_appointment`       | Books the chosen slot and returns a reference                 |
| `generate_care_plan`     | Turns the triage answers into a care plan                     |
| `prepare_visit_checklist`| Builds what to bring and what to ask                          |
| `schedule_reminder`      | Schedules the local notification                              |

## Safety first

- **Emergency words bypass the AI entirely.** Swelling, fever, trouble breathing or swallowing, heavy
  bleeding, trauma, a knocked-out tooth — detected in English and Urdu — replace the plan with urgent
  guidance and a same-day warning. The list lives in `constants/emergency.ts`, one source for both the
  planner and the chat.
- **Only what you typed is scanned.** Triage answers like "Swelling: No" are not fed to the keyword
  check, so a normal request is never flagged as an emergency.
- **The app says what it is.** The chat opens by stating it is an AI, not a dentist, and the emergency
  screen works offline.
- **No invented data.** When no real price exists the app shows "unknown" rather than a made-up number,
  and prices are labelled typical, not a quote.

## Privacy by design

- A **consent gate** before anything is used, with a plain-language explanation of what leaves the phone.
- **Biometric lock** (`expo-local-authentication`) to reopen the app.
- An **on-device audit log** of every action the agent takes, readable in `app/audit.tsx`.
- **One-tap "Delete My Data"** that wipes the local database and the cloud rows (`utils/wipe.ts`).
- Receipts and photos stay on the phone; only what a plan needs is sent.

## Built for local life

- **Bilingual** English and Urdu, switched at runtime.
- **Currency from your region**, not a hardcoded dollar sign.
- **Community-reported prices** next to the estimator, clearly separated from typical prices.
- **Ramadan mode** with suhoor and iftar reminders and fasting-friendly dental tips.

## Everything in the app

| Area          | Screens                                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------------------------- |
| Home          | Greeting, brushing streak, visit banner, symptom box, quick tiles, advice marquee                                     |
| Care          | Daily routine, my visits, recovery plan, visit notes, family profiles, kids' brushing timer                           |
| Track         | Pain journal (7-day view), private photo timeline, cost estimator, community prices                                   |
| Help          | Emergency first aid, Ask Cleared chat, case card to share with a clinic, dental profile, find a dentist               |
| More          | Profile, language, settings, consent, audit log, export a PDF visit summary, delete my data                           |
| Appointments  | Demo booking card with countdown, upcoming and past visits, notes and book-again                                       |

## Stack

| Layer      | Choice                                                                                   |
| ---------- | ---------------------------------------------------------------------------------------- |
| App        | React Native 0.88, React 19.3, Expo SDK 58, Expo Router (typed routes), TypeScript 6       |
| State      | `useReducer` state machine in `hooks/useAgent.ts`                                         |
| Backend    | Supabase: auth, Postgres, three Edge Functions (`plan`, `chat`, `send-reminder`)            |
| LLM        | OpenRouter with a fallback list of free models, so one busy model does not break the flow   |
| Local      | SQLite (`expo-sqlite`), SecureStore, AsyncStorage                                         |
| Native     | Notifications, calendar, camera, location, biometrics, speech recognition, print, sharing   |
| Validation | Zod schemas for plans and tool arguments                                                  |
| Tests      | Jest (`jest-expo`)                                                                        |
| CI         | GitHub Actions: APK build on every push to `main`, plus a dev-client build                  |

## Getting started

```bash
git clone https://github.com/abdullah804-stack/Cleared.git
cd Cleared
npm install
npx expo start          # then press a / i / w
```

`constants/config.ts` ships with a working Supabase URL and publishable anon key, so the app runs
without any setup. To point it at your own project, create a `.env`:

```bash
EXPO_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=<anon key>
```

The Edge Functions need server-side secrets, set in the Supabase dashboard, never in the repo:
`OPENROUTER_API_KEY` (and optionally `OPENROUTER_MODEL` / `OPENROUTER_MODELS`), plus
`RESEND_API_KEY` and `RESEND_FROM` for reminder mail. `SUPABASE_URL`, `SUPABASE_ANON_KEY` and
`SUPABASE_SERVICE_ROLE_KEY` are provided by the platform.

```bash
npx tsc --noEmit        # typecheck
npx expo lint           # lint
npm test                # Jest
npx expo-doctor         # dependency and config check
```

## Build an APK

Push to `main` and GitHub Actions builds it for you:

```bash
git push origin main
```

Then download `app-release` from the run's **Artifacts** (`.github/workflows/build.yml`: Node 20,
Java 17, `expo prebuild`, `gradlew assembleRelease`). You can also trigger it by hand from the Actions
tab. For an installable internal build through EAS:

```bash
npx eas-cli build --platform android --profile preview
```

| Profile       | What you get                                  |
| ------------- | --------------------------------------------- |
| `development` | Dev client for native modules                 |
| `preview`     | Internal distribution, Android APK            |
| `production`  | Store build                                   |

## Project layout

```
app/                 Expo Router screens (index, care, track, help, more, plan, triage, chat, …)
  (auth)/login.tsx   Sign-in
  (tabs)/            The five tabs
components/          Buttons, cards, tab bar, biometric gate, carousels, splash
contexts/            Auth, consent and language providers
hooks/               useAgent (the state machine), useIdentity
shared/              Zod schema, tool implementations, types, audit, journal, recovery, routine
constants/           Emergency keywords, theme and config
utils/               PDF export, notifications, wipe, haptics
supabase/functions/  plan · chat · send-reminder (Deno Edge Functions)
supabase/*.sql       Schema for appointments
__tests__/           Jest tests for tool execution
docs/screenshots/    The images in this README
```

## How the backend stays safe

- Every Edge Function requires a signed-in user and derives the user from the JWT — the client never
  says who it is.
- Input is length-capped (`plan`) and chat usage is metered per user per day through a Postgres
  function (`consume_chat_quota`, limit 40).
- The model is asked for JSON, retried on an empty reply, and its output still goes through Zod before
  it becomes a plan.
- The anon key in `constants/config.ts` and `eas.json` is the publishable Supabase key, safe in a
  client build; the service-role key only ever lives in the Edge Function environment.

## Notes and limits

- **Demo mode.** Clinic search and booking run against simulated clinics, and the appointment screen
  says so in an amber banner. No real clinic is contacted and nothing is charged.
- **Not medical advice.** Cleared helps you plan and remember; a dentist diagnoses and treats.
- **The streak uses local dates.** It was breaking at 5 AM when it compared UTC days; the routine now
  buckets by the phone's local date.
- Home, Care and Track read from the on-device database, so the journal and streak work without a
  connection.

## Feedback

This is a build-in-public project, and feedback from developers, dentists and anyone building AI
agents for healthcare is genuinely useful — open an issue or a discussion.

Built by [@abdullah804-stack](https://github.com/abdullah804-stack). MIT licensed, see
[LICENSE](LICENSE).
