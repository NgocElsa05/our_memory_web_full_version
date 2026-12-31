# Our Memory: Private Web App for Couples

> A private, mobile first web app where two people keep their shared memories: photos, love letters, music and small discoveries about each other.

**Language note:** the interface is intentionally in Vietnamese for its users. This README is in English.

## Role & What I Built

**Solo project: product design, UX/UI and AI assisted development.** I designed and built the app from the first sign up screen to the home screen widgets, using AI pair programming with Cursor.

* Designed the **onboarding flow**: create an account, open a space, set your dates, pick a theme and invite your partner with a code
* Built **private spaces for two people**, with access rules enforced in the database
* Created a **theme system** with 10 colour palettes that restyles the whole app, down to the envelopes in the mailbox
* Took the app beyond the browser with **PWA install, push notifications and home screen widgets**

## Key Features

* **Home**: a count of days together, both avatars, the song now playing and the latest photo
* **Gallery**: shared photos in grid, calendar and album views
* **Mailbox**: love letters shown as envelopes that open when read, with an unread badge
* **Discovery**: a profile and moodboard for each person, plus notes about each other with replies
* **Shared music**: a YouTube playlist that keeps playing across pages
* **Milestones**: in app celebrations and daily push reminders for anniversaries and birthdays
* **Widgets**: a days together widget for iPhone (Scriptable) and Android (web widget), plus a native iOS widget scaffold
* **Accounts**: email or Google sign in, invite codes, and options to leave or delete a space

## Tech Stack & Skills

**Tech:** `React 19` `Vite 8` `React Router 7` `Tailwind CSS 3` `TanStack Query` `Supabase` `Cloudinary` `Web Push` `PWA` `Capacitor 8` `Vercel Functions` `Vercel Cron`

**Skills:** `Emotional Design` `Mobile First UX` `Onboarding Design` `UI Theming` `UX/UI Design` `AI Assisted Development`

## Live Demo

[https://our--memory.vercel.app](https://our--memory.vercel.app)

The welcome and sign up pages are public. Everything else is private to each couple and needs an account.

## Screenshots

The signed in screens use a demo space.

### Welcome

| Desktop | Mobile |
| --- | --- |
| <img src="docs/screenshots/welcome-desktop.png" width="640" alt="Welcome page, desktop view"> | <img src="docs/screenshots/welcome-mobile.png" width="200" alt="Welcome page, mobile view"> |

### Sign up

| Desktop | Mobile |
| --- | --- |
| <img src="docs/screenshots/signup-desktop.png" width="640" alt="Sign up page, desktop view"> | <img src="docs/screenshots/signup-mobile.png" width="200" alt="Sign up page, mobile view"> |

### Home

<img src="docs/screenshots/home-desktop.png" width="640" alt="Home, desktop view">

### Memories calendar

<img src="docs/screenshots/memories-calendar-desktop.png" width="640" alt="Memories calendar, desktop view">

### Love letters

<img src="docs/screenshots/love-letters-desktop.png" width="640" alt="Love letters, desktop view">

### Discovery moodboard

<img src="docs/screenshots/discovery-moodboard-desktop.png" width="640" alt="Discovery moodboard, desktop view">

### Theme picker

<img src="docs/screenshots/theme-picker-desktop.png" width="640" alt="Theme picker, desktop view">

### Special dates (onboarding)

<img src="docs/screenshots/special-dates-desktop.png" width="640" alt="Special dates (onboarding), desktop view">

## How to Run

You need Node.js 20.19 or newer, a [Supabase](https://supabase.com) project and a [Cloudinary](https://cloudinary.com) account.

```bash
npm install
cp .env.example .env.local    # then fill in the values below
npm run dev
```

| Variable | Purpose |
| --- | --- |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Supabase project URL and public key |
| `VITE_CLOUDINARY_CLOUD_NAME`, `VITE_CLOUDINARY_UPLOAD_PRESET` | Cloudinary image uploads |
| `VITE_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Web Push notifications |
| `SUPABASE_SERVICE_ROLE_KEY` | Server only; used by the functions in `api/` |
| `CRON_SECRET` | Server only; used by the daily milestone reminder |

The SQL files in `scripts/` cover push subscriptions, invites, widgets and leaving a space. The base table schema is not included in this repository.

| Command | What it does |
| --- | --- |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run cap:ios` | Build and sync the iOS app |

## Project Structure

```text
api/              # Vercel functions: push, daily reminders, widgets
native/           # iOS widget source (Swift)
public/           # PWA manifest, service worker and icons
scriptable/       # iPhone widget script
scripts/          # SQL files and maintenance scripts
src/
  components/     # Music player, celebrations, notifications, loaders
  context/        # Auth, space and session state
  hooks/          # Data hooks
  lib/            # Themes, milestones, push, invites and uploads
  pages/          # Home, gallery, mailbox, discovery, settings, auth, onboarding
```

## App Routes

The main pages, available after sign in:

<!-- README_SYNC:ROUTES_START -->

| Path | Component | File |
| --- | --- | --- |
| `/` | Home | `src/pages/Home.jsx` |
| `/gallery` | Gallery | `src/pages/Gallery.jsx` |
| `/mailbox` | Mailbox | `src/pages/Mailbox.jsx` |
| `/discovery` | Discovery | `src/pages/Discovery.jsx` |
| `/settings` | Settings | `src/pages/Settings.jsx` |

<!-- README_SYNC:ROUTES_END -->

## Data Model

<!-- README_SYNC:SUPABASE_START -->

| Supabase table | What it stores |
| --- | --- |
| `spaces` | Each couple's private space, dates and theme |
| `members` | Who belongs to a space |
| `profiles` | Nicknames, avatars and moodboards |
| `media_gallery` | Photos, captions and albums |
| `love_letters` | Letters and read state |
| `partner_discoveries`, `discovery_comments` | Notes about each other and replies |
| `shared_playlist` | YouTube songs |
| `push_subscriptions` | Devices that receive notifications |

<!-- README_SYNC:SUPABASE_END -->

## Author

**Elsa Ngoc Dang** · [LinkedIn](https://linkedin.com/in/ha-bao-ngoc-dang) · [GitHub](https://github.com/ElsaNgoc)
