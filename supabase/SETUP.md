# Kitchen display — Supabase setup

The TV page (`web/display.html`) gets the schedule from a small Supabase
Edge Function, because Food Corridor's schedule can't be read directly
from a browser on another site. This lives in the **same Supabase project
as afw-tools cloud save** and doesn't touch member data.

## One-time setup (about 10 minutes)

1. **Create the cache table.**
   Supabase Dashboard → SQL Editor → New query → paste
   `supabase/kitchen-schedule.sql` → Run.

2. **Create the function.**
   Dashboard → Edge Functions → *Deploy a new function* → *Via Editor*.
   - Name it exactly `kitchen-schedule`.
   - Replace the sample code with `supabase/functions/kitchen-schedule/index.ts`.
   - Deploy.

   (Or, with the Supabase CLI:
   `supabase functions deploy kitchen-schedule --no-verify-jwt`.)

3. **Turn off JWT verification for this function.**
   Edge Functions → kitchen-schedule → Details (or Settings) →
   *Enforce JWT verification* → **off** → Save.
   The TV calls the function without signing in. The function can only
   return the kitchen schedule.

4. **Check it.** Open this in a browser:
   `https://pyavgjemukfiiruawdgg.supabase.co/functions/v1/kitchen-schedule`
   You should see JSON starting with `{"fetched_at":"…","stale":false,"bookings":[…`.
   In Table Editor, `kitchen_schedule_cache` should now have one row.

## How it behaves

- The TV asks for new data every 3 minutes. The function contacts Food
  Corridor at most once a minute, however many TVs are on.
- Every refresh writes to the database, which keeps the free Supabase
  project from pausing for inactivity. That benefits afw-tools too.
- If Food Corridor is down, the function returns the last saved copy.
  After 15 minutes without fresh data, the TV header changes to
  "Last update 3:42 PM · reconnecting" in amber.
- If the TV reboots, it shows its own last saved copy straight away while
  it reconnects.
- If the TV has no schedule to show (first start, or the server can't be
  reached), it shows an "86'd" order ticket saying what went wrong, since
  when, and "Let AFW staff know if you're seeing this." It retries after
  30s, 1m, 2m… and reloads the page after 30 minutes with nothing to show.
- If an older schedule is on screen but hasn't updated for 15 minutes, an
  amber "This board's gone cold" strip appears under it with the reason.
- If the page script never starts at all, a plain notice appears after
  20 seconds and the page reloads every 5 minutes.

## Display URL options

| Add to the URL | Effect |
| --- | --- |
| *(nothing)* | Layout follows the screen's shape. The timeline always shows the last 2 hours and the next 10. Light theme 6am–10pm, dark theme 10pm–6am |
| `?layout=portrait` or `?layout=landscape` | Force a layout |
| `?view=day` or `?view=overnight` | Force the light or dark theme |
| `?demo` | Sample bookings, for previewing the design |
| `?now=2026-11-18T21:15` | Pretend it's that time in Akron (for previews) |
| `?fail` | Pretend the server can't be reached (preview the error ticket); `?demo&fail` previews the "gone cold" strip |
| `?debug` | Show the resolution the player actually renders at (bottom of the screen) |

Combine options with `&`, e.g. `?demo&layout=portrait&now=2026-11-18T14:20`.
