# Manhattan Restaurant Alternatives

Type in a Manhattan restaurant and get a short list of comparable places: same cuisine, nearby, well rated, and less crowded than the one you named.

The restaurant directory comes from NYC Open Data. Ratings, review counts and price levels optionally come from Yelp. Result explanations are generated from templates filled with the underlying data, so every statement in a result can be traced to a specific field. The app makes no LLM calls.

Yelp API limits: The app uses a Yelp Places API key, which limits how many calls can be made. To stay within that limit, Yelp is queried only on demand, responses are cached, and the app enforces its own per-click, daily and lifetime call budgets (see Configuration). When a budget runs out, the app falls back to local mode without pulling review data.

## How it works

1. **Find the reference restaurant.** Matching runs locally against the directory: exact name, then alias, then the five closest fuzzy matches. You always pick from a list that shows addresses, so the app never guesses. Chains with several branches always ask you to choose.
2. **Set filters** (rating, review count, price, distance, cuisine), or keep the defaults.
3. **Click "Find alternatives".** Yelp is queried only on this click, never in the background.
4. **Review the results.** Each card shows a cuisine-match label, a plain-language explanation, the supporting data, and when the Yelp data was fetched. A map and a "Filters actually applied" panel show what was used.

### Retrieval pipeline

| Stage | Source | What happens |
|---|---|---|
| 1. Candidate selection | Local directory | Remove the reference and any branches sharing its name. Apply the distance limit and required cuisine. Rank, and keep the top 40. |
| 2. Enrichment | Yelp, with cache | Look up the reference and the 40 candidates, using cached data where possible. Apply the rating, review and price filters. Return the top 10. |
| Fallback | Local directory | If Yelp is unavailable, return the Stage 1 top 10 and label the results "Yelp data unavailable". |

Stage 2 details:
- Restaurants without a known Yelp ID are matched by name and address. Uncertain matches are skipped and shown as "not enriched" rather than guessed.
- A single click makes at most 45 Yelp calls.
- The fallback triggers on a missing key, Yelp being disabled, 401/403 or 429 responses, an exhausted call budget, or only expired cache data being available.

### Cuisine similarity

Similarity is based on cuisine labels only:

| Relationship | Score | Label |
|---|---|---|
| Same cuisine | 1.0 | "same cuisine" |
| Same family, different cuisine | 0.6 | "related cuisine" |
| Anything else | excluded | n/a |

Rating, reviews, price and distance are never part of this score. Restaurants in the *Other/Unclassified* family (Fusion, Other, Not Listed/Not Applicable, Australian) are not recommended and cannot be used as a reference, because their labels are too vague to compare.

### Filters

All limits are inclusive, and the defaults are starting assumptions you can change.

| Filter | Default |
|---|---|
| Minimum rating | 4.0 |
| Minimum reviews | 20 |
| Maximum reviews, relative | 50% of the reference's review count |
| Maximum reviews, absolute | none |
| Price cap | none |
| Maximum distance | none |
| Required cuisine | none |

When both maximum-review limits are set, the stricter one applies:
`effective_max_reviews = min(absolute_max, int(reference_reviews × ratio))`.
If the reference has no review count, the relative limit is turned off. The app explains conflicting limits and suggests which filter to relax when nothing matches. It never changes your settings silently.

### Ranking

Results are sorted by the following keys, in order:

1. Cuisine band
2. Distance band (≤1 km, ≤3 km, ≤5 km, >5 km, unknown last), using haversine distance
3. Price-level gap from the reference
4. Higher rating
5. Exact distance
6. Name

If the reference is missing the value for a tier, that tier is skipped for every candidate and listed with the reason. Unknown values never count as a match, and unknown price is not treated as cheap.

### Explanations

Each explanation is built from a template that includes a clause only when the underlying value is known. For example:

> Same cuisine (Italian); 1.2 km away; has 15% as many reviews as your reference; price information is unavailable.

## Getting started

**Requirements:** Python 3.12. The commands below are for Windows PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env      # optional: add YELP_API_KEY to enable Yelp
streamlit run app.py
```

Without a Yelp key, or with `YELP_ENABLED=false`, the app runs in **local mode**. It ranks by cuisine and distance only, the rating, review and price filters are disabled, and the interface says so.

### Configuration

Set these in `.env` locally, or in Streamlit Secrets when deployed.

| Setting | Default | Description |
|---|---|---|
| `YELP_API_KEY` | none | Yelp Fusion API key. If missing, the app runs in local mode. |
| `YELP_ENABLED` | `true` | Set to `false` to turn Yelp off entirely. |
| `YELP_DAILY_LIMIT` | `300` | Maximum Yelp calls per UTC day. |
| `YELP_TOTAL_LIMIT` | `4500` | Lifetime call budget, stored in the `yelp_quota` table. Once reached, the app falls back to local mode and shows "Yelp trial call budget used up". |

## Data

### Building the directory

```powershell
python scripts/build_directory.py
```

This script downloads the NYC DOHMH *Restaurant Inspection Results* dataset (Socrata ID `43nn-pn8j`) and:

1. Keeps Manhattan restaurants only.
2. Keeps the most recent inspection per restaurant (`CAMIS`).
3. Drops restaurants whose latest inspection is more than 18 months old.

It writes three files to `data/`:

| File | Contents |
|---|---|
| `directory.csv` | `nyc_id, name, address, zip, lat, lon, cuisine, cuisine_family`. Missing coordinates are left empty, never guessed. |
| `cuisine_families.csv` | Maps each cuisine to one of at most 15 conservative families. |
| `aliases.csv` | Header only (`alias, nyc_id, source`). Add your own aliases here. |

These files are public open data and are committed to the repo. The runtime SQLite database in `data/cache/` is created on startup and is not committed.

### Refreshing the Yelp cache

Yelp data is kept for at most 24 hours. To refresh it manually:

```powershell
python refresh.py YELP_ID [YELP_ID ...]     # refresh specific IDs
python refresh.py --ids-file ids.txt        # refresh IDs listed in a file
python refresh.py --purge-only              # delete expired entries only
```

`refresh.py` only refreshes IDs you give it. It never discovers IDs and never runs on a schedule. Mappings from NYC ID to Yelp ID can be exported and imported as CSV from the app's sidebar.

## Testing

```powershell
pytest
```

Tests use synthetic data and mocked Yelp responses, so they need no network access or Yelp key. `tests/test_app.py` runs the full app in local mode using Streamlit's `AppTest`.

## Deployment (Streamlit Community Cloud)

1. Push the repo to GitHub. Confirm that `.env`, `.streamlit/secrets.toml` and `data/cache/` are not tracked (`git ls-files`).
2. At <https://share.streamlit.io>, choose **Create app**, then select the repo, branch `main` and main file `app.py`.
3. Under **Advanced settings**, select Python 3.12 and paste your secrets in TOML format (see `.streamlit/secrets.toml.example`), or leave them empty to run in local mode:
   ```toml
   YELP_API_KEY = "..."
   YELP_ENABLED = "true"
   YELP_DAILY_LIMIT = "300"
   YELP_TOTAL_LIMIT = "4500"
   ```
4. Deploy. The app reads `data/directory.csv` from the repo and creates an empty SQLite cache on startup.

## Limitations

**Matching quality**
- Similarity uses cuisine labels only. It does not consider menu, atmosphere or food quality, and the labels in inspection data are coarse and sometimes wrong.

**Directory data**
- The directory is built from health inspections, so it can include closed restaurants and miss new ones.
- Branch detection uses exact normalized names only.
- Some restaurants have no coordinates. They are excluded from distance filtering and from the map.

**Yelp data**
- Yelp data is held for at most 24 hours, so with an empty cache every click can use up calls.
- The 45-call cap per click means some candidates may stay "not enriched".

**Hosting**
- Streamlit Community Cloud disk storage is not persistent. The cache, ID mappings and quota counter can reset on redeploy or restart, so the lifetime call limit is a safeguard rather than a guarantee. Check your usage in the Yelp developer console as well.