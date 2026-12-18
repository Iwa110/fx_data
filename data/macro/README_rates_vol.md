# data/macro: yields and volatility (added 2026-12)

- yields_2y10y_daily.csv   : US/JP/DE/UK/CA 2Y and 10Y, daily (optimizer/fetch_rates_vol.py)
- yields_AU10Y_monthly.csv : AU 10Y monthly (OECD via FRED) - stop-gap only
- yields_AU_2y10y_daily.csv: AU 2Y/10Y daily from RBA table F2 - created by optimizer/ingest_rba_f2.py
  (the RBA site refuses scripted downloads, so the CSV is fetched by hand; not present until that is done)
- vol_indices_daily.csv    : VIX VXN OVX GVZ VXV RVX (FRED) + MOVE VVIX (Yahoo). V2X is NOT available
  (Yahoo has no VSTOXX; STOXX data needs a login).

## Manual: RBA F2 (AU 2Y/10Y)
1. In a normal browser open https://www.rba.gov.au/statistics/tables/ and find "F2 Capital Market Yields -
   Government Bonds" (daily).
2. Download the CSV of the current-period daily file and the historical daily file (one covers 2013-2022,
   one 2023-current; both together cover 2015 onward).
3. Put the CSV files into data/macro/rba_raw/ (create the folder).
4. Run: python optimizer/ingest_rba_f2.py   -> data/macro/yields_AU_2y10y_daily.csv

## 2026-12-17 (3): Australia daily yields
- `yields_AU_2y10y_daily.csv` (date, AU2Y, AU10Y; 2015-01-02 .. 2026-12-09; 3007 rows):
  RBA statistical table F2 (`f2-data.csv`, published 11-Dec-2026), series FCMYGBAG2D and
  FCMYGBAG10D, saved from the browser; only those two columns and 2015+ were kept in
  `rba_raw/f2_2y10y_daily_2015on.csv` (made by ingest_rba_f2.py). Lags other files by ~1 week.
- V2X is still unavailable.
