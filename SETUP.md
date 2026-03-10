# NairobiRadar — Setup Guide
## 5-minute free deployment

---

## STEP 1 — Create Supabase Project (Free)

1. Go to https://supabase.com and sign up free
2. Click "New Project" → name it "nairobiradar"
3. Choose a strong database password, save it
4. Wait ~2 minutes for setup to complete

---

## STEP 2 — Create the Database Table

In your Supabase dashboard:
- Click **SQL Editor** in the left sidebar
- Paste and run this SQL:

```sql
-- Reports table
CREATE TABLE reports (
  id          UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  type        TEXT NOT NULL CHECK (type IN ('camera','trap','roadblock','accident')),
  lat         FLOAT NOT NULL,
  lng         FLOAT NOT NULL,
  location    TEXT,
  note        TEXT DEFAULT '',
  votes       INT DEFAULT 1,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  expires_at  TIMESTAMPTZ NOT NULL
);

-- Index for fast geo queries
CREATE INDEX idx_reports_expires ON reports(expires_at);
CREATE INDEX idx_reports_location ON reports USING GIST (
  ll_to_earth(lat, lng)
);

-- Enable Row Level Security (open read, open insert for your group)
ALTER TABLE reports ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can read active reports"
  ON reports FOR SELECT
  USING (expires_at > NOW());

CREATE POLICY "Anyone can insert reports"
  ON reports FOR INSERT
  WITH CHECK (true);

CREATE POLICY "Anyone can update votes"
  ON reports FOR UPDATE
  USING (true);

CREATE POLICY "Anyone can delete cleared reports"
  ON reports FOR DELETE
  USING (true);

-- Auto-delete expired reports (keeps DB clean)
-- Run this in a scheduled Supabase function or cron
-- DELETE FROM reports WHERE expires_at < NOW();
```

---

## STEP 3 — Get Your API Keys

In Supabase dashboard:
- Go to **Settings → API**
- Copy your **Project URL** (looks like: https://xxxx.supabase.co)
- Copy your **anon/public key** (long string starting with eyJ...)

---

## STEP 4 — Add Keys to the App

Open **index.html** and find these two lines near the top of the `<script>` section:

```javascript
const SUPABASE_URL = 'YOUR_SUPABASE_URL';
const SUPABASE_KEY = 'YOUR_SUPABASE_ANON_KEY';
```

Replace with your actual values:

```javascript
const SUPABASE_URL = 'https://abcdefghij.supabase.co';
const SUPABASE_KEY = 'eyJhbGciOiJIUzI1NiIsInR5c...';
```

---

## STEP 5 — Deploy Free on Netlify

1. Go to https://netlify.com and sign up free
2. Drag your entire **nairobiradar** folder onto the Netlify deploy page
3. Done! You'll get a URL like: https://nairobiradar.netlify.app

Share that URL with your friends — they can:
- Open it in Chrome/Safari on their phone
- Tap **"Add to Home Screen"** to install like a real app

---

## HOW THE APP WORKS

| Feature | How |
|---|---|
| Real map | OpenStreetMap (free, no API key) |
| GPS tracking | Browser geolocation API |
| Speed display | GPS speed from device |
| Alert trigger | Within 1.5km of a report |
| Voice alert | Browser Text-to-Speech (free) |
| Database | Supabase (free tier, 500MB) |
| Offline | Service Worker caches map tiles + last reports |
| Report expiry | Cameras: 2 hours, Confirmed (5+ votes): 4 hours |
| Sync | Polls every 30 seconds for new reports |

---

## ALERT DISTANCES (customise in index.html)

```javascript
const ALERT_RADIUS = 1500;  // metres — triggers full voice alert
const NEAR_RADIUS  = 3000;  // metres — shows yellow badge in header
```

---

## SHARING WITH YOUR GROUP

Just share the Netlify URL. Works on:
- Android (Chrome) — install as PWA from browser menu
- iPhone (Safari) — tap Share → "Add to Home Screen"
- Any laptop browser (no install needed)

No app store. No account needed for users. No cost.

---

## AUTO-CLEANUP (optional)

To auto-delete expired reports, add this as a Supabase Edge Function
or run it as a daily cron via Supabase's built-in scheduler:

```sql
DELETE FROM reports WHERE expires_at < NOW();
```

---

## FREE TIER LIMITS (Supabase)

- 500MB database — enough for millions of reports
- 50,000 API requests/month — plenty for a friend group
- No credit card required
