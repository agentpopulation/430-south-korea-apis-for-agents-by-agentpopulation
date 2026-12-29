<p align="center"><img src="assets/banner.svg" width="100%" alt="South Korea: 437 API endpoints for AI agents. agentpopulation.com."></p>

# South Korea API endpoints

**437 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 11 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/South_Korea_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 437 rows; the `part` files hold all 437.

Selection rule: rows where `country` is `KR` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/South_Korea_API_Endpoints_AgentPopulation_part01.csv.gz` | 437 |
| `data/South_Korea_API_Endpoints_AgentPopulation_Sample.csv` | 437 |
| `data/South_Korea_API_Services_AgentPopulation.csv` | 11 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| geoserver.janginsoft.co.kr | geoserver.janginsoft.co.kr | 179 |
| 케이지오솔루션 (ArcGIS Online) | services-ap1.arcgis.com | 70 |
| 한국원자력환경공단 (ArcGIS Online) | services-ap1.arcgis.com | 62 |
| 한국에스리 교육센터 (ArcGIS Online) | services5.arcgis.com | 37 |
| Esri Korea Marketing (ArcGIS Online) | services2.arcgis.com | 25 |
| 경성대학교 도시공학과 (ArcGIS Online) | services-ap1.arcgis.com | 25 |
| Esri Korea MCS & TechSupport (ArcGIS Online) | services1.arcgis.com | 13 |
| 고려대학교 환경수리지질연구실 (ArcGIS Online) | services-ap1.arcgis.com | 12 |
| Esri Korea Geo-Contents (ArcGIS Online) | services-ap1.arcgis.com | 12 |
| forestinfo (ArcGIS Online) | services-ap1.arcgis.com | 1 |

## Examples

- [조건부배제7. 해안선에 인접하지 않은 내륙지역](https://services-ap1.arcgis.com/G3G8PHL6mL22uPFu/arcgis/rest/services/%EC%A1%B0%EA%B1%B4%EB%B6%80%EB%B0%B0%EC%A0%9C_7__%EB%82%B4%EB%A5%99_%EC%A7%80%EC%97%AD/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · 한국원자력환경공단 (ArcGIS Online) · 2026-12-17
- [Seoul SIGUNGU Boundary](https://services2.arcgis.com/RiHDI9SnFmD3Itzs/arcgis/rest/services/Seoul_SIGUNGU_Boundary/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri Korea Marketing (ArcGIS Online) · 2026-12-17
- [Parcels](https://services-ap1.arcgis.com/mfBix3awXTR5QKEO/arcgis/rest/services/bbf3555cc2a842f1a792cb77427b1de6_pws/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · 케이지오솔루션 (ArcGIS Online) · 2026-12-19
- [Manhattan (NY) landmarks](https://geoserver.janginsoft.co.kr/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=tiger%3Apoly_landmarks&count=5&outputFormat=application%2Fjson) · geoserver.janginsoft.co.kr · 2026-12-25
- [배제29종(도로100)\_지상\_산업단지\_설비용량](https://geoserver.janginsoft.co.kr/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=kier_latent%3AS323&count=5&outputFormat=application%2Fjson) · geoserver.janginsoft.co.kr · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 258, geojson 179.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
