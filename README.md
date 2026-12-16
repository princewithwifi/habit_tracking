# Habit Tracker

## In Simple Terms
- **What it is for:** Building daily consistency by tracking habits, streaks, and monthly goals in a clean visual grid.
- **What it does:** Lets you manage habits, log daily check-ins, inspect completion grids, set goals, and view progress charts over time.
- **How it works:** A React + Vite single-page app (`src/components/`) that renders interactive tracker grids and Recharts graphs, backed by Supabase (`src/lib/supabase.js`, `src/lib/schema.js`) for data persistence.

---

## Full Technical Details

### Architecture (`src/`)
- `components/` — `DailyCheckin.jsx`, `TrackerGrid.jsx`, `HabitManager.jsx`, `HabitMaster.jsx`, `Goals.jsx`, `Progress.jsx`
- `lib/` — `supabase.js` (client setup) & `schema.js`
- `docs/` — Schema & feature documentation

### Tech Stack & Commands
React 19, Vite, `@supabase/supabase-js`, `recharts`, `date-fns`, `lucide-react`:
```bash
npm install
# Add Supabase credentials to .env
npm run dev
npm run build
```

Repository: `https://github.com/princewithwifi/habit_tracking`
