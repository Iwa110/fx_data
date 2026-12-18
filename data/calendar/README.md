# data/calendar

- ff_calendar_utc_2007_2025-04.csv : Forex Factory dump (HF Ehsanrs2/Forex_Factory_Calendar), normalized to UTC.
  2007-01-01 .. 2025-04-07 19:00 UTC, 81,331 rows. Columns: datetime_utc,currency,impact,event,time_src,cb.
  About 35% of rows had no time in the source (time_src=imputed / imputed_sameday); 2023+ DST rows fixed (tzfix).
  Same file as optimizer/econ_calendar/ff_calendar_utc.csv on the working branches (see MISSING.md there).
- econ_calendar_gap_2025-04_onward.csv : built by optimizer/build_calendar_gap.py from official schedules.
  FOMC, BoE (2026 only), BoJ (2026 only, time imputed), SNB, US NFP and CPI release dates (ALFRED vintage dates).
  NOT covered: ECB, BoC, RBA, RBNZ decisions, BoE/BoJ 2025, and all other data releases (PMI, GDP, retail, ...).
  Fill those from MT5 (optimizer/econ_calendar/export_calendar.mq5 on the VPS).

## Update 2026-12-17
econ_calendar_gap_2025-04_onward.csv now also has ECB, BoC, BoE 2025, BoJ 2025 and US GDP / PCE / retail sales /
PPI / industrial production / housing starts / durable goods / JOLTS / jobless claims release dates.
- US rows come from ALFRED vintage dates, so a quarterly series (GDP) or one with advance+full releases
  (durable goods) lists every revision date too. Event time is the usual release time (ET), not verified per day.
- Still missing: RBA, RBNZ decisions; PMI and all non-US data (GDP, CPI, ...). These come from the MT5 calendar
  export (optimizer/econ_calendar/export_calendar.mq5 -> econ_calendar_mt5.csv), put it in this folder when done.

## 2026-12-17 (3): MT5 calendar export (MT5 terminal)
- `econ_calendar_mt5_2025-03_onward.csv`: raw output of `export_calendar.mq5`
  (cp932 -> UTF-8; event names are Japanese; 18,034 rows, 2025-03-03 .. 2026-12-28;
  all currencies incl. AUD/NZD/CAD/CHF/JPY/EUR/GBP; impact low/medium/high).
  `datetime_utc` here is the RAW value, format `YYYY.MM.DD HH:MM`, and is **1 hour early
  during the US-DST window** (the MT5 calendar time is effectively GMT+2 all year, but the
  script assumed +3 in summer). Do not use it directly.
- `econ_calendar_mt5_2025-03_onward_tzfixed.csv`: the same rows with `datetime_utc` fixed
  (ISO format; `datetime_raw` keeps the original, `dst_fixed`=1 if +1h was added);
  made by `optimizer/fix_mt5_calendar_tz.py`. Checks: NFP 12:30 UTC summer / 13:30 winter,
  FOMC statement 18:00 / 19:00, ECB decision 12:15 / 13:15 (EU/US DST gap weeks handled).
  Known leftover: the delayed NFP of 2025-11-20 is 12:30 (true 13:30).
- Overlaps the other files for 2025-03 .. 2025-04 (FF dump) and 2025-04 onward (gap file);
  prefer the tzfixed file for AUD/NZD/PMI/non-US data (RBA, RBNZ, PMI now covered).
