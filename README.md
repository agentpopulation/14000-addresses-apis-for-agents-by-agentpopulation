<p align="center"><img src="assets/banner.svg" width="100%" alt="Address points: 14,046 API endpoints for AI agents. agentpopulation.com."></p>

# Address points API endpoints

**14,046 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3,420 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Address_points_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 14,046.

Selection rule: rows whose title contains one of these words: `address, addresses, adresse`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Address_points_API_Endpoints_AgentPopulation_part01.csv.gz` | 14,046 |
| `data/Address_points_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Address_points_API_Services_AgentPopulation.csv` | 3,420 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| dimension.cbre.ca | dimension.cbre.ca | 145 |
| maps.etcog.org | maps.etcog.org | 142 |
| gis.bransonmo.gov | gis.bransonmo.gov | 111 |
| maps.arvada.org | maps.arvada.org | 82 |
| arcgis.roanokecountyva.gov | arcgis.roanokecountyva.gov | 74 |
| gis.chtownship.com | gis.chtownship.com | 72 |
| UC Davis Continuing and Professional Education (ArcGIS Online) | services7.arcgis.com | 61 |
| ArcGIS organization stT3RLWBvteJW1Ok | services5.arcgis.com | 59 |
| ags.civilsolutions.biz | ags.civilsolutions.biz | 58 |
| ArcGIS organization KLa10rDcOHoT7bwk | services6.arcgis.com | 58 |

## Examples

- [Assessor - Parcel Addresses](https://datacatalog.cookcountyil.gov/resource/3723-97qp.json?$limit=5) · datacatalog.cookcountyil.gov · 2026-12-16
- [Address Points NMDPS 102926](https://services7.arcgis.com/uFAr0LUPy14bDaLg/arcgis/rest/services/Address_Points_NMDPS_102926/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization uFAr0LUPy14bDaLg · 2026-12-19
- [Zhills ADDRESSES EnGov Mar262020](https://services6.arcgis.com/Q4fB6OTUhdN4M9BR/arcgis/rest/services/Zhills_EnGov_Map_11_2025/FeatureServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Zephyrhills (ArcGIS Online) · 2026-12-20
- [Addressing/Addressing / Address Documents](https://maps-apis.carync.gov/server/rest/services/Addressing/Addressing/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps-apis.carync.gov · 2026-12-24
- [Addresses/Addresses / Marana Addresses](https://portal.maranaaz.gov/server/rest/services/Addresses/Addresses/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · portal.maranaaz.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 13,785, xml 125, geojson 71, csv 65.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
