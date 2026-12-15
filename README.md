# Slate

A Notion-style workspace: nested pages, a block editor, and (soon) databases and sharing.
Built with **Next.js + TypeScript + Tailwind CSS + Supabase**.

---

## What works right now

- **Register** with email + password, then **verify your email** with a link
- **Log in** with a password, OR with an **email link / one-time code**
- **Forgot password** → reset link → choose a new password
- **Settings**: change name, email and password, or delete your account
- **Sidebar** with **nested pages** (pages inside pages), expand/collapse, trash
- **Block editor**: type `/` for headings, lists, to-dos, code, images, tables, and more.
  Drag blocks by the handle on the left. **Everything saves automatically.**
- **Page icons** and titles, breadcrumbs, "Edited x minutes ago"
- **Trash**: restore pages or delete them forever
- **Database** already prepared for databases/tables and sharing (UI comes next)

---

## Setup (about 15 minutes, one time only)

### 1. Install Node.js
Download the **LTS** version from https://nodejs.org and install it.
Check it worked: open a terminal (on Windows: PowerShell) and run:
```
node --version
```
You should see something like `v22.x.x`.

### 2. Create a Supabase project
1. Go to https://supabase.com and sign up (free).
2. Click **New project**. Pick a name (`slate`), a strong database password (save it somewhere), and the region closest to you (e.g. *Central EU (Frankfurt)*).
3. Wait about a minute while it starts.

### 3. Create the database tables
1. In Supabase, open **SQL Editor** (left menu) → **New query**.
2. Open the file `supabase/schema.sql` from this project, copy **everything**, and paste it in.
3. Click **Run**. You should see "Success. No rows returned".

> Only run it once. Running it again gives "already exists" errors.

### 4. Set up the login emails
In Supabase go to **Authentication → URL Configuration**:
- **Site URL**: `http://localhost:3000`
- **Redirect URLs** → Add URL: `http://localhost:3000/**`

Then go to **Authentication → Emails → Templates** and replace the link in each template.
This makes the links work even if you open the email on your phone.

**Confirm signup**: replace the body with:
```html
<h2>Confirm your Slate account</h2>
<p><a href="{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email">Verify my email</a></p>
```

**Magic link**:
```html
<h2>Log in to Slate</h2>
<p><a href="{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email">Log in</a></p>
<p>Or type this code: <strong>{{ .Token }}</strong></p>
```

**Reset password**:
```html
<h2>Reset your Slate password</h2>
<p><a href="{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=recovery">Choose a new password</a></p>
```

**Change email address**:
```html
<h2>Confirm your new email</h2>
<p><a href="{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email_change&next=/settings">Confirm change</a></p>
```

> **About Supabase's built-in email:** it's for testing only. It sends just a few emails per hour, and may only deliver to the email addresses of your Supabase team (the address you signed up with). So **register with your own Supabase email** while testing.
> To email anyone, connect a free email service later (e.g. Resend) under **Authentication → Emails → SMTP Settings**.

### 5. Connect the app to Supabase
1. In Supabase open **Project Settings → API** (or **API Keys**).
2. In this project folder, make a copy of `env-template.txt` and rename the copy to exactly `.env.local`.
   (On Windows, turn on *View → Show → File name extensions* first, so it doesn't become `.env.local.txt`.)
3. Fill in:
   - `NEXT_PUBLIC_SUPABASE_URL` = your **Project URL**
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = the **anon public** key (or the **publishable** key)

> Never put the `service_role` / secret key in this file.

### 6. Install and run
In a terminal, inside the project folder:
```
npm install
npm run dev
```
Open http://localhost:3000 and create your account.

---

## How the project is organised

```
supabase/schema.sql          The whole database: tables + security rules
src/
  middleware.ts              Runs on every request: keeps you logged in, guards private pages
  lib/
    supabase/client.ts       Talk to Supabase from the browser
    supabase/server.ts       Talk to Supabase from the server
    supabase/middleware.ts   Session refresh + "send logged-out users to /login"
    types.ts, utils.ts       Shared types and helpers
  app/
    layout.tsx, globals.css  The outer HTML and Slate's colors
    page.tsx                 "/" → sends you to /workspace or /login
    (auth)/                  Login, register, check email, forgot + reset password
    auth/confirm/route.ts    Where every email link lands
    (app)/                   The logged-in app (sidebar layout)
      workspace/             Home screen
      p/[pageId]/            One page
      settings/              Account settings
      trash/                 Trash
    actions/                 Server code for forms and buttons
      auth.ts                Register, login, codes, password reset, logout
      account.ts             Settings: name, email, password, delete account
      pages.ts               Create, trash, restore, delete pages
  components/
    ui.tsx                   Inputs, buttons, alerts, logo
    sidebar/                 Sidebar + nested page tree
    page/                    Page view, title + icon, block editor
```

**Folder names in (brackets)** group files without changing the web address.
**Files called `page.tsx`** become a page at that address.

---

## How the database works

| Table | What it stores |
|---|---|
| `profiles` | Your name (created automatically when you register) |
| `pages` | Every page. `parent_id` points to the page it lives inside. `content` holds the editor blocks. A page with `type = 'database'` is a database, and its rows are pages inside it |
| `database_properties` | A database's columns (Status, Date, Tags…) |
| `database_views` | A database's saved views (table, board, list…) |
| `page_shares` | Who a page is shared with, as viewer or editor. Sharing a page shares everything inside it |

**Row Level Security** rules in `schema.sql` make sure every user can only read and change what they're allowed to, even if someone tampers with the app.

---

## Collaboration (sharing pages with friends)

**One-time setup:** in Supabase, open **SQL Editor → New query**, paste everything from
`supabase/collaboration.sql` and click **Run**. (New projects get it automatically from `schema.sql`.)

- Everyone has a **username** (pick it when registering, change it in Settings).
- Invite someone: the **mailbox** icon at the top of the sidebar → **Invite**, or the **Share** button on a page.
  Type their username and choose *Can edit* or *Can view*.
- They see the invitation in their mailbox (red badge) and click **Accept**. The page appears under
  **Shared with you** in their sidebar. Everything inside the page is shared too.
- Edit together: changes from others show up live, and you can see who's on the page (avatars, top right).
- **Click any block** to see who last edited it, and when.
- Invitations happen inside Slate, not by email, so this works the same on localhost and on the real site.

## Roadmap

- [x] Project setup + database
- [x] Register, email verification, login, magic link / code, password reset, settings
- [x] Sidebar + nested pages
- [x] Block editor with autosave + image uploads
- [ ] Databases / tables (table, board and list views, properties)
- [x] Sharing by username (mailbox, viewer/editor roles), live editing, per-block edit history
- [ ] Search, drag pages to reorder in the sidebar, page covers

---

## Troubleshooting

- **"Invalid API key" / nothing loads**: check `.env.local`, then stop the server (Ctrl+C) and run `npm run dev` again. Changes to `.env.local` need a restart.
- **No verification email**: check spam, and make sure you registered with the email you use for Supabase (see step 4). Supabase also limits how many emails it sends per hour.
- **"That link is invalid or has expired"**: links work once and expire. Ask for a new one.
- **"relation pages does not exist"**: step 3 (the SQL) wasn't run.
