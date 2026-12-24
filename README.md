<img src="docs/readme/hero.png" width="100%" alt="TaskFlow: a to-do list that works offline. Shown with screens from the app.">

# TaskFlow

A to-do app that works fully offline and syncs when you sign in. It's built with Flutter, and an optional AI assistant helps you plan.

## What it does

- **Organise tasks** into projects with priorities, due dates and reminders.
- **Swipe** to act on a task, and search across everything.
- **Track progress** with streaks, an on-time rate and a weekly review.
- **Work offline.** Every change is saved on the device first.
- **Sync when you want to.** Signing in turns on cloud backup.

<p>
  <img src="docs/screens/1-home.png" width="24%" alt="Home screen with a progress bar and six tasks sorted by priority and date">
  <img src="docs/screens/2-task.png" width="24%" alt="Editing a task with project, priority and due date">
  <img src="docs/screens/3-projects.png" width="24%" alt="Four projects, each showing its number of tasks">
  <img src="docs/screens/4-stats.png" width="24%" alt="Stats with a streak, on-time rate, activity grid and tasks by priority">
</p>

### AI help

These need an account, and each has a daily limit:

- Type a sentence and get a task with its details filled in.
- Break a big task into smaller steps.
- Get suggestions for what to focus on today.
- Reschedule overdue tasks.
- Read a summary of your week.

## How it works

The app reads and writes a local database. A sync service sends changes to Supabase when there's a connection and you're signed in.

```mermaid
flowchart LR
  A[Screens] --> B[Riverpod providers]
  B --> C[(Drift / SQLite)]
  C <--> D[Sync service]
  D <--> E[(Supabase)]
  B --> F[Edge function]
  F --> G[Groq, Llama 3.3]
```

The Groq key stays on the server inside a Supabase Edge Function, so it never ships with the app.

| Part | Built with |
| :-- | :-- |
| App | Flutter, Riverpod, go_router |
| Local data | Drift (SQLite) |
| Accounts and sync | Supabase |
| AI | Supabase Edge Function, Groq |

The code is grouped by feature in `lib/features`, with shared services, theme and database code in `lib/core`.

## Run it

You need Flutter and a Supabase project. Create `env.json` in the project folder:

```json
{
  "SUPABASE_URL": "https://your-project.supabase.co",
  "SUPABASE_ANON_KEY": "your-anon-key"
}
```

Then run:

```bash
flutter pub get
flutter run --dart-define-from-file=env.json
```

To use the AI features, deploy the function with your own Groq key:

```bash
supabase secrets set GROQ_API_KEY=your-key
supabase functions deploy ai-assistants
```

Run the tests with `flutter test`.

## Known limits

- The SQL for the Supabase tables isn't in this repo yet, so sync needs tables you create yourself.
- The daily AI limits are counted in the app, not on the server.
