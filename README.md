# BTC Smart Money Machine V2.9 — Nearest-Zone Verdict Fix

This version keeps the V2.8 tradable-target fix and adds the same nearest-zone verdict logic used in the XAUUSD build.


## What changed from V2.8

- The **M5 trader verdict now talks about the closest important zone**, not only the ideal pullback zone.
- Bearish bias + price near demand can now show `BEARISH / DEMAND BREAK WATCH` or `SELL RETEST WATCH / DEMAND BROKEN`.
- Bullish bias + price near supply can now show `BULLISH / SUPPLY BREAK WATCH` or `BUY RETEST WATCH / SUPPLY BROKEN`.
- The dashboard now shows **Nearest zone focus** in the M5 Entry Instruction panel.
- BTC target-room, locked-zone, closed-candle, and M5 decision-price logic from V2.8 remain intact.

## What changed from V2.6

- The main trader verdict now uses the latest **closed M5 candle price** for the M5 decision.
- M1 is kept as a live/reference price only, not the main decision price.
- Smart Money Target now separates:
  - nearest liquidity/objective
  - nearest **tradable** objective with enough room
- BUY/SELL READY is no longer blocked just because a tiny micro-liquidity pool is a few dollars away when a proper tradable objective exists beyond it.
- Locked M5 trading zones are still preserved.
- Zone-break logic still uses M5 closed-candle style logic.
- Dashboard now shows:
  - M5 decision price
  - Live reference price
  - target mode, such as `tradable target` or `nearest target only / too close`
- Fixed the `$0` invalidation display issue when invalidation is missing.

## What did not change

- Bias logic is still the same.
- Locked trading zone logic is still the same idea.
- Closed-candle stability remains.
- Server-side scanning remains.
- Supabase table structure is unchanged from V2.6.

## Deploy

Netlify build settings:

Build command:
`npm run build`

Publish directory:
`.`

Functions directory:
`netlify/functions`

Environment variables needed:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `TWELVE_DATA_API_KEY`

If you already ran the V2.6 schema, no new Supabase table is required. Running `supabase/schema.sql` again is safe because it uses `if not exists` / `add column if not exists`.
