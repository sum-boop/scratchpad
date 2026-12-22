# Cloud Scratchpad (Option B: GitHub → Scratchpad → Apps Script)

Zero copy-paste on your phone and zero installs on an admin-restricted PC.

- **`index_1.html`** — Upgraded Cloud Scratchpad using your existing Supabase `scratchpad` table (`slot_name`, `content` — no SQL changes needed):
  - **`GitHub` tab:** Automatically shows files pushed from your GitHub repos, repo switcher (up to 5 recent repos), changed-file highlight dot, commit message, and timestamp.
  - **`Script`, `Formula`, `Email`, `Notes` tabs:** Live-synced scratchpads for mobile ↔ PC text and email drafts.
  - **Auto-sync:** Uses Supabase Realtime (`Live` green dot) with an automatic 10-second polling fallback (`Poll` yellow dot) if Realtime isn't enabled or WebSockets are blocked.
  - **Clipboard buttons:** Big **Copy All** button with fallback (`execCommand`) for restricted browsers, plus **Paste** for manual tabs.
  - **Green dot on inactive tabs:** Alerts you when a new GitHub push or remote edit arrives.
- **`templates/sync-to-scratchpad.yml`** — Drop-in GitHub Action for any of your Apps Script code repos.

---

## One-Time Setup (Per Apps Script Repo)

1. Open your **Apps Script code repo** on GitHub (not this `scratchpad` repo).
2. Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `SUPABASE_URL` → your `https://xxxx.supabase.co` URL
   - `SUPABASE_KEY` → your Supabase publishable/anon key (same one in `index_1.html`), or `service_role` key if you later tighten RLS
3. Create `.github/workflows/sync-to-scratchpad.yml` in that repo and paste the contents of [`templates/sync-to-scratchpad.yml`](templates/sync-to-scratchpad.yml).
   - *(Optional)* Set `SYNC_TO_SCRIPT_SLOT: "true"` if a repo only has 1 file and you also want it mirrored straight into the `Script` tab.

---

## Optional: Instant Live Push (<1 Second)

`index_1.html` already auto-refreshes every 10 seconds even without Realtime. To make updates instant:

1. Open **Supabase Dashboard → Database → Publications** (or **Table Editor → `scratchpad` → Enable Realtime**).
2. Enable Realtime for the `scratchpad` table.
3. Reload `index_1.html` — the status dot turns green (`Live`).

---

## Daily Workflow

### Code (GitHub → Apps Script)
1. Write code on your phone with AI → push to GitHub. *(No copying on phone!)*
2. GitHub Actions automatically uploads the changed files to the **`GitHub`** tab in ~15 seconds.
3. On your PC, click the changed file chip → **Copy All** → `Ctrl+A`, `Ctrl+V`, `Ctrl+S` in Apps Script.

### Emails & Notes (Phone ↔ PC)
1. Paste into the **`Email`** or **`Notes`** tab on your phone (auto-saves after 0.8s).
2. It appears on your PC automatically — click **Copy All**.

> **Privacy note:** `index_1.html` uses a public Supabase anon/publishable key without login. Do not paste passwords, tokens, or confidential emails unless you enable authentication/RLS in Supabase.
