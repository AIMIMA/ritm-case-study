# RITM: a case study

**One app for the rhythm of a day:** tasks, projects, habits, time-blocking, budgets and notes, built mobile-first in Arabic and English.

**Status: under development.** These are real screenshots from a working prototype on my phone, with sample data. Nothing is released and there is no store listing yet; the section at the bottom lists what is still missing. The source is private; this repository documents what it is, how it is built and what is left.

---

## Screens

| | |
| --- | --- |
| ![Home: bento summary, seven-day strip, urgent tasks and habits](https://github.com/user-attachments/assets/7c4c59f8-cebc-4ac7-854b-68ab8c8b934e) | ![Capture sheet with task, habit, expense and note types](https://github.com/user-attachments/assets/22b4eccc-2104-4873-8359-f75eb0899102) |
| **Home.** Four summary cards, the seven-day strip, and the tasks that must finish today, including one shared with a partner. | **Capture.** One sheet, four types. Type or speak, the app reads the date, time, priority, project and person as you go. |
| ![Calendar and time-blocking with all-day tasks](https://github.com/user-attachments/assets/28eb52dc-7511-47d1-a767-73fedf5d0ee7) | ![Budgets, shared budgets and expenses](https://github.com/user-attachments/assets/0f00955b-8c2d-4e80-8aeb-16ed18c453f9) |
| **Calendar.** Ascending time-blocks for the day, an all-day banner, and tasks that came in from a scanned receipt. | **Money.** Personal and shared budgets with live progress, categories, and shared expenses with the partner named. |

## The problem

A day is not a list of tasks. It is tasks, habits, money and time, and most people keep them in four apps that never talk to each other. Arabic speakers get a worse deal: the popular tools are English-first, right-to-left support is an afterthought, and entering a task in Egyptian Arabic ("صرفت تلتميت جنيه النهاردة وفكرني أكلم الدكتور بكرة الصبح") is not something any of them can parse.

RITM is my attempt at one quiet place for all of it, with capture that takes one thumb and a few seconds.

## The three ideas it is built around

1. **One-thumb capture.** Everything starts from a single capture button. You type or speak in plain Egyptian Arabic and the app pulls out the date, the time, the priority, the project and the person while you type, then shows one confirmation card before saving. No forms, no field-by-field entry.
2. **Sharing at the item, not the workspace.** You do not join someone's space to split one thing with them. A single task, habit, project or budget can be shared with one person at one of four permission levels, and each partner's progress is tracked separately, so a shared task reads "you done, Ahmed still working" rather than a single ambiguous checkbox.
3. **A quiet interface.** Four lenses over the same data (list, kanban, priority matrix, tracker), a bottom dock that expands only the active tab, and a visual system built on tokens instead of ad-hoc colours. Arabic first, English at the same level, with instant direction switching.

## Screens in detail

| Screen | What it does |
| --- | --- |
| Home | Bento summary grid, a seven-day strip, a stack of urgent and overdue items, habits for the day, today's list with a four-second undo bar |
| Rhythm | Everything in one hub with four lenses: collapsible list, kanban, Eisenhower matrix, project and habit tracker |
| Calendar | Ascending 24-hour time-blocking with zoom, all-day banner, 50/50 overlap columns, plus day, week, month-pulse and schedule views |
| Money | Personal and shared budgets with live progress, category filters, expense rows, receipt scanning |
| Capture | One sheet: type or speak, live NLP chips, then a single confirmation card |
| Item details | Inline editing, subtasks, attachments, voice note, comments, per-partner status |
| Tools | Pomodoro, receipt scan, fitness log, member chat, insights, archive and trash |

## Stack

| Layer | Choice |
| --- | --- |
| App | Expo SDK 57, React Native 0.86, React 19, expo-router (file-based routing) |
| Motion and gestures | react-native-reanimated 4, react-native-gesture-handler |
| Backend | Supabase: Postgres, Auth (email and Google OAuth), row-level security; Storage and Realtime planned |
| Local state | AsyncStorage with a per-user workspace snapshot, written through a repository layer |
| Language | TypeScript, ESLint 9, domain unit tests on `node:test` |
| Design | Design tokens, three typefaces (Baloo Bhaijaan 2, Vazirmatn, Outfit), a custom line-icon set |

## Architecture

```
src/
  app/            expo-router routes: tabs (home, rhythm, calendar, money), modals
  components/     home/ · items/ · ui/        (presentation only)
  domain/         models, item operations, NLP parser, auth rules, permissions
  infra/          repositories (items, auth), AsyncStorage wrapper, Supabase config
  services/       Supabase client and sync helpers
  i18n/           ar.ts, en.ts, I18nContext (instant RTL to LTR)
  theme/          tokens, ThemeContext
supabase/
  migrations/     schema + row-level security policies
```

The rule the code follows: `domain` holds the rules and knows nothing about React or Supabase; `infra` talks to storage and the network; `components` render what the domain computed. The UI never decides what is overdue, what a shared item's state is, or how a day is laid out; it asks the domain.

## Data model

Twelve tables: `profiles`, `spaces`, `space_members`, `invites`, `member_connections`, `projects`, `budgets`, `items`, `item_shares`, `habit_logs`, `chat_messages`, `fitness_logs`.

Four types of item (`task`, `habit`, `expense`, `note`) share one table with a typed payload, so one capture sheet can create any of them and one details screen can edit any of them.

Sharing is a separate table, not a column: `item_shares` maps an item to a person and a role (`owner`, `editor`, `contributor`, `viewer`), and `SharedParticipantState` keeps each person's own completion state. That is what makes a shared task show two ticks instead of one.

Access is enforced in Postgres with row-level security rather than in the client, so a permission bug in the UI cannot leak another person's rows.

## Decisions worth explaining

**The NLP parser runs on the device, not in a model call.** "بكرة الساعة 5 العصر !عاجل ~مشروع أحمد @ahmed" has to resolve instantly while typing, so dates, times, priorities, projects and mentions are parsed by a deterministic tokenizer in `domain/items.ts`. A model is reserved for the cases a tokenizer cannot handle: free text and voice.

**Local-first, then sync.** Every write lands in the local workspace first and is then synced. The next milestone replaces the pending-count placeholder with a real operation queue (upsert item, delete item, upsert project, upsert budget, insert chat message) replayed in order when the connection returns.

**Layout is computed, not eyeballed.** The seven-day strip, the urgent stack, the ascending time-blocks with overlap columns, the kanban columns and the matrix quadrants are all pure functions in the domain with unit tests, so a layout bug is a failing test rather than a screenshot.

## What is built, and what is not

Built: onboarding, auth (local and Supabase), the four tabs and their lenses, capture with live NLP, item details with subtasks and comments, budgets and shared budgets, the tools hub, bilingual UI with instant RTL, theme tokens, the schema with RLS, and a repository layer with per-user local storage.

Not built yet, in the order I plan to do it:

1. **Live sync.** A real offline mutation queue, Supabase Realtime subscriptions on items, shares, chat and budgets, and deep links for the OAuth callback and invite links.
2. **Real AI and media.** A Supabase Edge Function that turns free text or an Egyptian-Arabic voice note into draft cards (asking one clarifying question when it is ambiguous), camera receipt scanning, real attachment upload to Storage, and audio recording.
3. **Feel and alerts.** Haptics, swipe to complete or reschedule, drag and drop between kanban columns and matrix quadrants, pinch to zoom the calendar, and local notifications for due times and habit reminders.

## What I would do differently

- **Prototype data leaked into the interface.** Early screens fell back to placeholder numbers when a list was empty, so a new account could show 8 tasks it did not have. They are being replaced with real counts; the lesson is that fallback data belongs in fixtures, never in a render path.
- **A global context held a per-second timer.** The pomodoro countdown lived in the app-shell provider, so every second re-rendered the whole tree. It belongs in its own store with only the timer subscribed.
- **The spec outgrew the build.** The product document reached six feature areas before the first release; the honest fix is a smaller first release and a written line between "prototype" and "product", which is what this page is for.

## Why the code is private

It is a product I intend to ship, not a sample. If you want to see the code, the schema, or the product document, ask and I will share it directly.
