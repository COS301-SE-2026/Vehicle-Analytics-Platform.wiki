# Report Metrics and Formulas

How every number on the **Weather and areas** report is calculated. The same explanations appear in the ⓘ popups on the report itself.

The source of truth is `backend/src/services/weatherAreaAnalytics.js`. The constants below are the values at the time of writing; the report also returns them in its `method` object, which is what the popups display.

## Definitions

| Term | Definition |
|---|---|
| Event types | Harsh braking, harsh acceleration, harsh cornering, over-speeding, crash |
| Crash | Only `crash_detection` rows with detail `real crash detected (device is calibrated)`. Rows with no detail are device status records, and uncalibrated detections are unreliable. Defined once in the database as `is_real_crash()`. |
| Area | A suburb, "city (other areas)" or rural area, resolved from OpenStreetMap |
| Km in an area | Each vehicle's daily km, split across areas by where its GPS showed it moving |
| Wet day | At least **1 mm** of rain that day in the area's 0.1° weather cell (about 11 km across), from Open-Meteo, on South African calendar days |
| Unknown weather | Driving with no weather data; left out of wet and dry comparisons |
| Reference period | The **28 days** before the report period |

Days with an event-data gap, and vehicles whose devices never send a given event type, are left out of both the events and the km for that event.

## Fleet event rates (cards)

| Metric | Formula |
|---|---|
| Rate per 100 km | events ÷ km × 100 |
| Chance in any 10 km | 1 − e^(−rate × 10 ÷ 100), assuming events happen at random along the distance (Poisson) |
| Days a vehicle logs at least one | vehicle-days with ≥ 1 event ÷ vehicle-days with driving |
| Vs previous 28 days | (events now ÷ km now) ÷ (events before ÷ km before) |
| Likely range of that ratio (95%) | ratio × e^(±1.96 × √(1/events now + 1/events before)); if either count is 0, 0.5 is added to both |
| Vehicle left out of an event | 0 events where fleet rate × vehicle km ÷ 100 ≥ 20 |
| Industry reference | Vendor rule of thumb: 8 per 100 miles ≈ 5 per 100 km |

A change is coloured red or green only when the whole likely range is above or below 1, and only when there were at least 25 km in the reference period.

## Charts

| Chart | Formula |
|---|---|
| This period vs previous weeks | Rate per 100 km for each period |
| Chance of at least one event on a trip | 1 − e^(−rate × trip km ÷ 100), at the fleet's rate for the period |
| Dry and wet bars | dry-day events ÷ dry-day km × 100, and the same for wet days |

## Does rain change event rates?

This section pools the report period with the reference period, because a single week rarely contains enough rain.

**All driving together:** (wet events ÷ wet km) ÷ (dry events ÷ dry km), with the same likely range as above.

**Within the same area (Mantel–Haenszel):** for each area with both wet and dry driving, let a = wet events, b = dry events, t₁ = wet km, t₀ = dry km and t = t₁ + t₀.

```
ratio = Σ(a × t₀ ÷ t) ÷ Σ(b × t₁ ÷ t)
range = ratio × e^(±1.96 × SE)
SE    = √( Σ((a + b) × t₁ × t₀ ÷ t²) ÷ (Σ(a × t₀ ÷ t) × Σ(b × t₁ ÷ t)) )     (Greenland–Robins)
```

This compares wet and dry driving in the same places, so rain that happens to fall where roads are riskier isn't mistaken for a weather effect. Prefer it when the two estimates disagree.

**Reliability badge** (an area-day is one area on one day):

| Badge | Condition |
|---|---|
| Too few wet days | wet km < 200, or wet area-days < 5 |
| Indicative only | rainy calendar days < 10, or wet area-days < 30 |
| Enough wet days | otherwise |

## Areas

| Metric | Formula |
|---|---|
| Rate in the area | area events ÷ area km × 100 |
| Fleet expects | Σ over dry, wet and unknown weather: area km in that weather ÷ 100 × fleet rate in that weather |
| Fleet rate in a weather condition | (events + overall rate × 10) ÷ ((km + 1,000) ÷ 100). Adds 1,000 km at the overall rate so a condition with little driving isn't swung by a few events. Unknown weather uses the overall rate. |
| Wet days | days with ≥ 1 mm of rain ÷ days with weather data |
| Vs previous weeks | The same rate ratio as the cards, against the area's own previous 28 days |

Areas with under 25 km of driving are left out.

## Vehicles

| Metric | Formula |
|---|---|
| Fleet expects | Σ over every area and weather condition the vehicle drove in: vehicle km there ÷ 100 × rest-of-fleet rate there |
| Rest-of-fleet rate | (others' events + fleet rate × 10) ÷ ((others' km + 1,000) ÷ 100), where "others" excludes this vehicle, so it isn't compared with itself |
| Driven wet | km on wet days ÷ all km |

## Above, below or in line with the fleet

Used for both areas and vehicles, with ratio = events ÷ fleet expects:

| Verdict | Condition |
|---|---|
| Too little data | fleet expects < 5 |
| Above fleet | ratio ≥ 1.25 and P(this many or more) < 0.001 |
| Below fleet | ratio ≤ 0.8 and P(this few or fewer) < 0.001 |
| In line | otherwise |

P is the Poisson probability of a count at least that extreme if the true rate were the fleet's. The 0.001 cut-off is strict because many areas and vehicles are checked at once, and a looser one would flag some by chance.

## Daily chart

| Metric | Formula |
|---|---|
| Line | the day's events ÷ the day's km × 100 |
| Bars | km on wet days ÷ all km that day |
| No event data | normal rate × km ÷ 100 ≥ 20 and events < 20% of that |

The normal rate is the median daily rate over days with at least 1,000 km of driving, across the report and reference periods. A flagged day is usually a device or data gap and is left out rather than shown as a false low.

## Fleet performance report

Formulas for the Fleet performance tab (safety score, distance, utilisation and fuel) are still to be added from `safetyAnalytics.js`, `distanceAnalytics.js`, `fuelAnalytics.js` and `compare.js`.
