# Esri UC 2027 Map Gallery — Evidence and Technical Validation Addendum

**Status:** Internal pre-submission workpaper — not a substitute for the official portal entry  
**Review date:** 24 December 2026  
**Project:** Ankara Agricultural GIS & Weather Platform  
**Organization:** Ankara Metropolitan Municipality — Geographic Information Systems Branch Directorate

> This addendum is deliberately limited to facts visible in the 26-page dossier and the current Esri Call for Maps page. It does not invent usage statistics, field outcomes, formulas, validation results, data refresh frequencies, or deployment status. Items marked **VERIFY** require evidence from the running application, source code, data providers, or the municipality.

## 1. Critical correction: award-category criteria

The original dossier's page 5 maps the Interactive Web Map category to **Scalability**, **Engaging and insightful**, and **Meaningful visuals**. The Esri Call for Maps page currently available for the 2027 conference displays the **2026 award categories**. For Interactive Web Map, the criteria shown there are:

1. **Transparency** — clearly convey the methods and processes used to create the map.
2. **Elegance in simplicity** — balance detailed explanation with visual clarity and brevity.
3. **Educational value** — improve the reader's understanding of the methodology behind the map.

**Required document action:** Replace the three criterion labels on dossier page 5 with the three criteria above. Rebuild the evidence column around method disclosures, a clear interaction story, and explanations that teach users how to interpret the mapped information. Do not describe these as confirmed 2027 criteria: Esri's page says to review the 2026 award categories while the next submission period is still in notification/sign-up mode.

Official reference: https://www.esri.com/en-us/about/events/uc/get-involved/call-for-maps

The same page lists the conference dates as **12–16 July 2027**. Its currently visible deadline text refers to **29 May 2026**; this is not a valid 2027 deadline. Re-check the page and portal when the 2027 submission period opens.

## 2. What the current dossier already demonstrates

The following are **visible dossier/UI evidence**, not audited operational or adoption metrics:

| Evidence in the dossier | What it supports | What it does not prove |
|---|---|---|
| Page 12 shows 25 district-boundary records and 1,436 neighbourhood-boundary records in layer badges | The captured interface exposes these layer counts | Current authoritative feature totals, completeness, or successful service availability |
| Page 17 shows a Bala block/parcel search returning 60 parcels | One captured search can return and highlight multiple matching parcels | Total searchable parcel inventory or province-wide coverage |
| Page 18 compares five parcels side by side | A concrete multi-parcel comparison workflow | Accuracy of soil/crop/weather estimates or farmer outcomes |
| Pages 11 and 22 describe 15 chart/table views and show hourly forecast details | The interface provides several temporal and agricultural views | Forecast skill, uptime, or usage frequency |
| Pages 20–21 show reservoir and current-condition panels | Dated/contextual environmental information is presented | Independent validation of the upstream measurements or forecasts |
| Page 23 shows four mobile interface states | The documented interface has a mobile presentation | Device/browser compatibility testing across a representative device matrix |

**Required evidence action:** Retain these as labelled examples. For claims about platform-wide coverage, use counts queried from the authoritative production services, with the query date, service URL/identifier, filter, and returned count. For impact claims, collect actual usage and workflow evidence; do not infer benefits from feature counts.

## 3. Esri technology statement and architecture

The dossier identifies:
- Esri Leaflet 3.0.19 as the client-side bridge to ArcGIS services.
- ArcGIS REST feature services for municipal boundaries, agricultural land, and parcels.
- Esri basemap/reference services, including World Imagery, World Boundaries and Places, World Topographic Map, and World Light Gray Base.
- Leaflet 1.9.4 as the underlying open-source browser mapping framework (explicitly not an Esri product).
- Server-side proxies for selected external providers.

**Recommended wording discipline:** Explain the actual role of Esri Leaflet and the ArcGIS REST/basemap services. Do not imply that the application is built on ArcGIS Maps SDK for JavaScript or ArcGIS Experience Builder unless source-code inspection proves that those products are actually used.

**VERIFY:** Capture the live network/service evidence for at least one municipal ArcGIS Feature Service query and one Esri basemap request. Record the public service item/endpoint, layer ID, and the application interaction that uses it. Remove tokens and other secrets from evidence.

## 4. Data provenance register

The dossier identifies the following providers and use cases. The fields below are limited to what the dossier states; missing metadata is intentionally marked **not stated**.

| Provider / dataset | Use stated in dossier | Resolution / vintage stated | Still required before submission |
|---|---|---|---|
| Ankara Metropolitan Municipality GIS | Boundaries, agricultural land, parcels | Not stated | Service/layer URLs, authoritative owner, extraction date, coordinate system, update cycle |
| ASKİ | Reservoir levels | Screenshot dated 22 Dec 2026 | Official source endpoint, timestamp/time zone, update interval, definition of total vs active storage |
| HGM | Orthophoto / parcel-detail basemap | Not stated | Product/vintage, ground resolution, coverage, access terms, attribution |
| Esri | Basemaps and reference layers | Dynamic services; not stated | Exact service names/URLs, attribution text, applicable terms |
| ISRIC SoilGrids | Soil properties | Approximately 250 m | Product/version, depth interval for each variable, retrieval date, nodata handling |
| Copernicus CLC+ Backbone | Land cover | 2023; 10 m as stated in layer catalogue | Exact product identifier, class legend/version, service URL, license/attribution |
| NASA GIBS / FIRMS | Satellite imagery, environmental layers, active fire | Not stated | Exact products, acquisition/observation date, temporal latency, endpoint |
| EOX Sentinel-2 Cloudless | Sentinel-2 cloudless mosaic | 2024 is stated in the layer catalogue | Exact mosaic/product URL, compositing period, spatial resolution, attribution |
| Open-Meteo | Forecast and agricultural weather variables | Forecast horizon shown as seven days / hourly views | Exact API variables, model/source selection, request location, issue time, forecast valid time |
| RainViewer | Precipitation radar | Short-range / recent radar use described | Radar timestamp, product endpoint, temporal resolution, attribution |
| OpenStreetMap / OpenTopoMap | Alternative basemaps | Not stated | Exact tile URL, attribution, usage policy |

### Satellite naming discrepancy — must resolve

The layer catalogue on page 24 labels a layer **“HLS Satellite Imagery”**, while its description says **“Sentinel-2 Cloudless 2024 mosaic”**. The data-source table on page 7 separately lists EOX as the Sentinel-2 cloudless provider. These labels do not establish that HLS and EOX Sentinel-2 Cloudless are the same product.

**Required action:** Inspect the actual layer configuration and request URL. If the layer is EOX Sentinel-2 Cloudless, rename it and cite EOX. If it is NASA/USGS Harmonized Landsat and Sentinel-2 (HLS), provide its own product identifier and metadata. If both are used, list them as distinct layers.

## 5. Method transparency and analytical validation

The current dossier describes these methods:

| Indicator | Method stated in the dossier | Required technical disclosure |
|---|---|---|
| Crop suitability | Compare parcel-location soil pH and texture with preferred ranges for catalogued crops | Crop catalogue provenance/version; exact pH and texture intervals; ranking/tie rules; handling of missing soil values |
| Soil fertility | Score based on organic carbon, total nitrogen, and cation-exchange capacity from SoilGrids, 0–5 cm | Exact variables/units; normalization; weights; score range and class thresholds; nodata handling |
| Seven-day outlook and frost | Open-Meteo forecast at the parcel location | Requested variables; forecast run/issue timestamp; valid-time aggregation; frost threshold and day-count logic |
| Hail risk | Composite 0–100 estimate using CAPE, freezing level, lifted index, and convective inhibition | Exact formula; variable units; normalization; weights; bounds; category thresholds; missing-variable behavior; validation status |

The PDF correctly states that SoilGrids cannot represent within-parcel variation, the hail score is not field-validated, source layers differ in date/resolution/update frequency, and external services can be unavailable.

**Do not insert an assumed formula.** The exact equations, weights, thresholds, and implementation must be extracted from the production source code and matched to the values displayed in the running application. Include a compact formula box per indicator, with an example calculation only when it can be reproduced from known input values.

## 6. Public benefit and impact evidence

The current narrative supports a careful statement that the platform brings parcel search, land cover, soil screening, satellite context, weather forecasts, and reservoir information into one spatial workflow. It describes a preliminary screening tool and explicitly says that outputs do not replace field sampling, official warnings, or professional advice.

The current dossier does **not** quantify:
- active users or user roles in actual operation;
- monthly/annual sessions or successful parcel searches;
- total authoritative parcel inventory queried;
- measured response time or service availability;
- time saved compared with the previous workflow;
- documented municipal decisions or field actions influenced by the platform;
- field validation or forecast/soil model accuracy.

Use only measured values for these claims. Each metric should include its source, measurement window, calculation method, and responsible data owner. If no reliable metric exists, omit it rather than estimating it.

## 7. Submission and release checklist

- [ ] Correct page 5 to the current Esri-published Interactive Web Map criteria; label them as 2026 criteria until 2027 criteria are officially published.
- [ ] Re-check the 2027 Call for Maps portal and deadline when submissions open.
- [ ] Export a separate, web-optimized map image in PDF/JPG/PNG. Esri currently asks for a publicly accessible map URL or image file with at least one dimension of 1,920 pixels. Verify the exported file itself, not merely a screenshot embedded in the dossier.
- [ ] Verify the English public URL from a clean, unauthenticated browser session; record timestamp, HTTP result, and the final page state. Do not claim public accessibility until this succeeds.
- [ ] Resolve the HLS / Sentinel-2 Cloudless layer naming discrepancy.
- [ ] Complete the data provenance register with exact endpoints, dates, resolutions, update cycles, and attribution.
- [ ] Document formulas and thresholds directly from the implemented source code.
- [ ] Verify the example values in screenshots against the live services and label the capture dates.
- [ ] Keep soil, crop suitability, frost, hail, and reservoir outputs clearly qualified as estimates/forecasts where applicable.
- [ ] Add impact metrics only when they are supported by a reproducible query, log, or approved operational record.
- [ ] Review screenshots for personal information, internal notes, credentials, and non-public endpoints.

## 8. Release assessment

The 26-page dossier is a strong project narrative and application guide. It is **not yet a complete, evidence-backed award submission** because the category-criteria mapping needs correction and the methods, data lineage, public access, and impact claims require source-backed verification.

This addendum is an internal control document. It must not be presented as proof that the outstanding checks have passed.
