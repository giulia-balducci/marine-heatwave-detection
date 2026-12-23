# Marine Heatwave Detection: The Mediterranean Sea

**Status: complete for the 10-11 year baseline. Detection with the 30-year baseline done (notebooks 05 to 07).** Data acquisition, NetCDF-to-Parquet conversion, exploratory SQL analysis, marine heatwave event detection, and animated visualization all complete. 253,145 events detected across the NW Mediterranean (2016-2026) using the Hobday et al. methodology implemented from scratch in SQL, visualized with an interactive Plotly animation (10-day resolution, 2016-2026).

An extended 1996-2026 record has been downloaded and checked (`05_baseline_30y_data_check.ipynb`), converted to yearly Parquet files (`06_netcdf_to_parquet_30y.ipynb`), and the detection has been run with the 30-year baseline (`07_mhw_detection_30y_baseline.ipynb`). The 10-11 year analysis (`03_mhw_detection.ipynb` and `04_visualization.ipynb`) is kept unchanged as a separate run. The 30-year results are plotted in `08_visualization_30y.ipynb`.

## Overview

SQL/DuckDB analysis of Mediterranean sea surface temperature to detect marine heatwave events in the northwestern Mediterranean, following the percentile-threshold methodology from Hobday et al. (2016), the standard definition used across marine heatwave literature.

## Study area

Northwestern Mediterranean: Tuscan Archipelago, Ligurian Sea, and Gulf of Lion (longitude 2–14°E, latitude 40.5–44.5°N). This region is documented by the Mare Caldo monitoring project (Greenpeace and DISTAV, University of Genoa) as one of the areas with the strongest ecological impact from marine heatwaves in the Mediterranean, including recurring gorgonian mortality events. I am also a certified guide for the Tuscan Archipelago National Park, which sits at the centre of this bounding box.

## Data

Mediterranean Sea: High Resolution L4 Sea Surface Temperature Reprocessed (Copernicus Marine Service, SST_MED_SST_L4_REP_OBSERVATIONS_010_021, DOI 10.48670/moi-00173). Daily, satellite-derived, 0.05° resolution, 2016–2026.

An extended record for 01-01-1996 to 24-10-2026 (same product, same box and grid) was downloaded on 23-11-2026 to support a 30-year baseline: 410.69 MB, 11,255 daily time steps, not versioned. It lags real time by about a month, so 2026 is incomplete. Checks in `05_baseline_30y_data_check.ipynb`: one time step per calendar day, and a constant 7,184 NaN cells out of 19,120 (37.6%, land mask) on every day. The temperature range over the full record is 4.25 to 30.79 °C; the minimum falls in the northern Adriatic on 07-01-2019, at the northern edge of the bounding box.

## Methodology

Marine heatwave detection follows the Hobday et al. (2016) definition: an event is a period of at least 5 consecutive days where SST exceeds the 90th percentile threshold for that calendar day, calculated from a climatological baseline.

Note on scope: the standard definition uses a 30-year baseline. The first run of this project (notebooks 03 and 04) uses 2016–2026 (10-11 years depending on calendar day) to keep the dataset manageable for a portfolio project. A second run (notebook 07) uses a 30-year baseline (01-01-1996 to 31-12-2025) on the same observations. The 10-11 year baseline is a documented simplification, not an attempt to match published climatological studies. Beyond the baseline length, this implementation is simpler than the reference procedure of Hobday et al. (2016): the 90th percentile threshold is computed per calendar day pooling all grid cells (not per pixel), without the 11-day window and the 31-day smoothing, and events separated by short gaps are not merged. The core definition, at least 5 consecutive days above the 90th percentile, is the same.

The single threshold for the whole basin also has a geographic effect. In the 30-year run, events per sea cell decrease from 69.6 in the southernmost latitude band (40-41) to 21.1 in the 43-44 band, and mean duration from 16.1 to 11.1 days. The map in notebook 08 shows that the pattern is not only north-south: counts are highest in the south and south-east of the box and lowest in the north-western basin. Cells in the high-count areas exceed the single basin threshold more often. The 44-45 band rises again to 31.7 events per cell, which is not explained here. Event counts therefore reflect geography as well as anomalies, and should not be read as the frequency of marine heatwaves. Comparisons between the 10-11 year and the 30-year baseline remain like for like, because the method is the same.

Before re-running with a 30-year baseline, I predicted that the lower threshold would produce more events than 253,145 and a median duration above 8 days. Result: 441,423 events (253,145 with the 10-11 year baseline), median duration 9 days (8), mean 13.80 days (12.35), maximum 222 days (161). The prediction held. Events are counted per cell. The mean of the daily 90th percentile thresholds is lower with the 30-year baseline in every month, from 0.13 °C lower in December to 0.64 °C lower in July.

## Key findings

Exploratory SQL analysis (`02_eda_sql.ipynb`) shows a clear seasonal cycle, offset from the solar calendar: the coldest month is February (13.7°C average), not January, and the warmest is August (25.6°C average), not June. This lag is consistent with ocean thermal inertia: the sea keeps losing heat into February from autumn cooling, and keeps absorbing heat past the summer solstice before peaking in August.

The sharpest month-to-month jump is May to June (+4.3°C). This was predicted before running the query, based on personal scuba diving experience at Elba Island, where shallow-water dives typically require a drysuit until mid-to-late May: consistent with the same late-spring warming pattern found in the data.

Within-month temperature range (max minus min, across the full grid and time series) is widest in December (15.28°C), not June-July as predicted, though June-July came close (14.87–14.99°C). December's wider range is attributed to geographic spread within the bounding box: the Gulf of Lion, exposed to the Mistral wind, can be substantially colder than the Tyrrhenian on the same day, and cold snaps from Mistral events likely compound against still-warm Tyrrhenian waters carrying summer thermal lag.

## Marine heatwave detection results

The Hobday et al. (2016) methodology, implemented from scratch in SQL, detected **253,145 events** across the bounding box (2016-2026): consecutive runs of 5+ days above the calendar-day 90th percentile threshold, per grid cell. Median event duration is 8 days, with a long right tail (mean 12.35 days, maximum 161 days).

Marine heatwaves are not exclusively a summer phenomenon. Both investigated events occurred outside summer: the 2016 case (46 days, January-February) and the longest overall (161 days, October 2024-March 2025). Both were individually verified against raw SST data and confirmed as genuine sustained anomalies, not artifacts of the detection logic, comparable in kind to real documented events like the 2014-2016 Northeast Pacific "Blob," which also spanned multiple seasons. This pattern is consistent with recent Mediterranean-wide monitoring: Greenpeace's 2025 "Mare Caldo" report (with DISTAV, University of Genoa) documented widespread marine heatwaves across Italian coastal waters starting as early as late winter or spring, not confined to summer months.

### Results with the 30-year baseline

![Map of marine heatwave events per cell, 30-year baseline](outputs/events_per_cell_30y.png)

Events per cell, 01-01-2016 to 21-06-2026, with the 30-year baseline. Counts are highest in the south and south-east of the box and lowest in the north-western basin.

![Monthly difference between the 10-11 year and the 30-year thresholds](outputs/threshold_difference_by_month.png)

Mean difference between the 10-11 year and the 30-year daily 90th percentile thresholds, by month: from 0.13 °C in December to 0.64 °C in July.

## Visualization

Interactive animated map of SST and detected heatwave events across the full study period, available as a standalone HTML file: [`outputs/marine_heatwave_animation.html`](outputs/marine_heatwave_animation.html) (10-day resolution, 383 frames). GitHub's file preview cannot render files this large inline: click through, then use "Download raw file" and open it locally in your browser for the full interactive experience.

## Future work

**30-year baseline**: the fixed baseline on 30 complete years (01-01-1996 to 31-12-2025) is done (`07_mhw_detection_30y_baseline.ipynb`), and the 10-11 year baseline stays as a standalone analysis. For future updates with new data, a moving baseline would use the 30 complete years before each year, shifting forward every January (1996-2025 for 2026, 1997-2026 for 2027), using complete years only so that every calendar day has the same number of samples, except 29 February, which has 7 or 8. A moving baseline absorbs the long-term warming trend: it flags events that are anomalous or extreme relative to the recent climate, but cannot be used to measure the warming itself. Its results are not directly comparable with fixed-baseline studies such as Hobday et al. (2016). The product is available from 01-01-1982, so a fixed baseline remains possible for comparison.

**Cross-check in Python**: re-run the detection with a published Python implementation of the Hobday et al. (2016) definition (per-pixel thresholds, 11-day window, 31-day smoothing, merging of events separated by short gaps) on the same data and baseline, and compare the number of events and their durations with the SQL results. Differences in the number of events and in durations are expected, because the SQL version is simpler (see "Note on scope"), so this is a comparison and not a validation.

**Automatic updates**: a script that downloads only the missing days from Copernicus Marine.

## Stack

Python for ETL (copernicusmarine CLI, xarray, NetCDF to Parquet conversion), SQL via DuckDB for analysis.

## Structure

```
data/raw/          raw NetCDF (not versioned)
data/processed/     Parquet files (not versioned)
outputs/            exported HTML visualization and PNG figures
notebooks/
  00_data_acquisition.ipynb
  01_netcdf_to_duckdb.ipynb
  02_eda_sql.ipynb
  03_mhw_detection.ipynb
  04_visualization.ipynb
  05_baseline_30y_data_check.ipynb
  06_netcdf_to_parquet_30y.ipynb
  07_mhw_detection_30y_baseline.ipynb
  08_visualization_30y.ipynb
```