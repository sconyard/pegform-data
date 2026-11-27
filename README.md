# pegform-data

Match results for **Weston Pools Fishery** (Oswestry, Shropshire), anonymised and published as
one JSON file for [Drawbag](https://drawbag-cf935.web.app), a match-fishing results log.

The file is rebuilt every night at about 21:30 UTC from the results the organiser publishes on
HotFishin. It is only committed when something has changed.

**File:** [`pegform.json`](pegform.json)
**Raw URL:** `https://raw.githubusercontent.com/sconyard/pegform-data/main/pegform.json`

## No personal data

The file holds results only: no angler names, no HotFishin angler ids, and nothing that links
results to a person.

## Format

```json
{
  "schema": 1,
  "venue": "weston-pools",
  "source": "...",
  "weatherCredit": "...",
  "latest": "2026-11-26",
  "cols": ["match", "date", "lake", "peg", "pegNum", "weightOz", "status", "place", "field"],
  "results": [["GWH75ER8", "2025-05-22", "The Weir", "1", 1, 270, null, 16, 18], ...],
  "weather": { "2025-05-22": { "tempMean": 12.3, ... }, ... }
}
```

- `schema`: format version. It goes up only if the shape changes in a way that would break a reader.
- `venue`: the venue's id in Drawbag's venue list.
- `latest`: date of the newest match in the file.
- `results`: one array per result, in the order given by `cols`.

### Result columns

| Column | Meaning |
|---|---|
| `match` | HotFishin match id |
| `date` | Match date, `YYYY-MM-DD` |
| `lake` | Lake as HotFishin names it (`The Weir`, `The Canal`, `The Clay Pitt`, `The Stretton`, `Belvedere`, `Jacks`) |
| `peg` | Peg as text |
| `pegNum` | Peg as a number, or `null` if the peg isn't a plain number |
| `weightOz` | Net weight in ounces, or `null` when there's no weight |
| `status` | Why there's no weight (e.g. `DNW`), otherwise `null` |
| `place` | Finishing place among anglers on the **same lake** in that match, by weight. Ties share a place; no weight counts as last |
| `field` | Number of anglers on that lake in that match |

Results with no lake or no peg recorded are left out.

### Weather

`weather` is keyed by match date. Each day covers the whole day, midnight to midnight UK time,
at the fishery (SY10 9ER, 52.8464, -3.0487). Any value may be `null`.

| Field | Meaning |
|---|---|
| `tempMean`, `tempMin`, `tempMax` | Air temperature, °C |
| `temp3day` | Mean temperature of that day and the two before (the water lags the air) |
| `pressure` | Mean sea-level pressure, hPa (mb) |
| `pressureChange` | Change in mean pressure since the day before, hPa |
| `windMph`, `gustMph` | Mean wind speed and strongest gust at 10 m, mph |
| `windDir` | Direction the wind blew **from**, degrees (speed-weighted mean) |
| `rainMm` | Total rain, mm |
| `cloudPct` | Mean cloud cover, % |
| `sunH` | Sunshine, hours (modelled, so treat loosely) |

The last week's weather is revised as Open-Meteo's final figures arrive.

## Known quirks

These come from the published results, not from processing:

- A few matches list two anglers on the same peg.
- Some matches are dated oddly on HotFishin (e.g. a "Sunday" open dated the Saturday).
- Results for the last few days may still change while the organiser finishes entering weights.

## Credits and use

- Results: Weston Pools Fishery matches as published on HotFishin. This repo is not affiliated
  with HotFishin or the fishery.
- Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0), generated using Copernicus
  Climate Change Service information. Show this credit wherever the weather is shown.
- Intended for personal, non-commercial use.
