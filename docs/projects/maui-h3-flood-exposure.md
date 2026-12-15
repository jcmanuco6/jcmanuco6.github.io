---
hide:
  - navigation
---

<div class="project-hero" markdown>

# Maui County Property Exposure: Flood Zones and Sea Level Rise

<p class="project-subtitle"><strong>Independent Case Study.</strong> A property risk and exposure study of county-assessed value in Maui County's 1% annual chance flood zones and 3.2 ft sea level rise area.</p>

<ul class="chips">
<li>Python</li>
<li>GeoPandas</li>
<li>H3</li>
<li>deck.gl</li>
</ul>

</div>

<nav class="section-nav">
<a href="#core-question">Core Question</a>
<a href="#data">Data</a>
<a href="#h3-indexing-architecture">H3 Architecture</a>
<a href="#outputs">Outputs</a>
<a href="#limits">Limits</a>
<a href="#next-steps">Next Steps</a>
</nav>

<div class="case-section" markdown>

## Core Question { #core-question }

How much county-assessed property value in Maui County sits in FEMA 1% annual chance flood zones, and how much more is exposed under 3.2 ft of sea level rise?

**Problem.** Parcel values, flood zones and the sea level rise area are published as three separate layers. None of them alone answers the question.

**Approach.** I flag every parcel against both hazard layers, keep the two flags separate, and count value as newly exposed only when a parcel is inside the sea level rise area and outside today's 1% zones.

</div>

<div class="case-section" markdown>

## Data { #data }

All three layers are public ArcGIS REST services, queried for Maui, Molokaʻi and Lānaʻi and saved as GeoParquet.

| Source | Used for | License and use notes |
|---|---|---|
| [Maui County Parcels](https://geodata.hawaii.gov/arcgis/rest/services/ParcelsZoning/MapServer/30), geodata.hawaii.gov | Parcel polygons, land and building value | Credit: County of Maui; Hawaii Statewide GIS Program. Not survey grade; attributes are for assessment purposes only. No open license stated. [Metadata](https://files.hawaii.gov/dbedt/op/gis/data/niparcels.pdf) |
| [FEMA NFHL Flood Hazard Zones](https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer/28) | 1% annual chance zones | No license or attribution requirement stated on the layer. Credit: FEMA |
| [Sea Level Rise Exposure Area, 3.2 ft](https://geodata.hawaii.gov/arcgis/rest/services/Climate/MapServer/45) | Sea level rise flag | Credit: SOEST, UH CGG, PacIOOS, Tetra Tech, Inc. No open license stated; [PacIOOS](https://www.pacioos.hawaii.edu/shoreline/slr-hawaii/) places the risk of use on the user |

</div>

<div class="case-section" markdown>

## H3 Indexing Architecture { #h3-indexing-architecture }

### Why a grid

**Problem.** Parcels differ widely in size and shape, so a parcel map is hard to compare from one place to another.

**My choice.** I roll parcel points up to H3 cells, which are close to equal in area. The hazard test happens on parcels first; H3 only aggregates the results.

### Why resolution 9

A resolution 9 cell averages about 0.1 km². I chose it as a middle ground: fine enough to keep shoreline clusters apart from parcels farther inland, coarse enough to draw the county as 4,963 cells in one browser map.

### Why one interior point per parcel

**Problem.** A zone boundary often cuts through a parcel, and the parcel layer gives one value for the whole polygon. It does not say where on the land that value sits.

**The options.** The point rule counts a parcel's full value only if its interior point is inside the zone. Any-touch counts every one of those parcels and also every parcel a zone only clips, so it can never come out lower. Area weighting gives partial credit for any overlap, including parcels whose point falls outside the zone; I have not yet run area weighting in the repo, so I don't report a figure for it.

**My choice.** I use the point rule. Each parcel gets exactly one answer per hazard and lands in one cell, no value is split or counted twice, and I do not have to assume value is spread evenly over the land. The cost: a parcel with structures inside a zone and its point outside is missed, and the reverse is counted in full.

</div>

<div class="case-section">
<div class="wf-stepper" data-single="false">
  <div class="wf-stepper__head">
    <p class="wf-stepper__intro">Follow the process. Expand a step for the details.</p>
    <button type="button" class="wf-play" aria-pressed="true">Pause animation</button>
  </div>
  <ol class="wf-steps">
    <li class="wf-step">
      <article class="wf-card">
        <div class="wf-card__top">
          <span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6l6-3 6 3 6-3v15l-6 3-6-3-6 3z"/><path d="M9 3v15M15 6v15"/></svg></span>
          <span class="wf-card__index">01</span>
        </div>
        <h3 class="wf-card__title">Fetch</h3>
        <div class="wf-card__panel" id="wf-p1" aria-hidden="true">
          <div class="wf-card__panel-inner">
            <p>A Python script pages through the three services and saves each layer as GeoParquet.</p>
          </div>
        </div>
        <button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p1"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
      </article>
    </li>
    <li class="wf-step">
      <article class="wf-card">
        <div class="wf-card__top">
          <span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg></span>
          <span class="wf-card__index">02</span>
        </div>
        <h3 class="wf-card__title">Flag Parcels</h3>
        <div class="wf-card__panel" id="wf-p2" aria-hidden="true">
          <div class="wf-card__panel-inner">
            <p>One interior point per parcel carries land plus building value. The point is flagged for FEMA 1% zones, the 3.2 ft area, and newly exposed.</p>
          </div>
        </div>
        <button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p2"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
      </article>
    </li>
    <li class="wf-step">
      <article class="wf-card">
        <div class="wf-card__top">
          <span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><circle cx="5" cy="6" r="2"/><circle cx="5" cy="18" r="2"/><circle cx="12" cy="12" r="2"/><circle cx="19" cy="6" r="2"/><circle cx="19" cy="18" r="2"/><path d="M7 7l3 3.5M7 17l3-3.5M14 10.5L17 7M14 13.5L17 17"/></svg></span>
          <span class="wf-card__index">03</span>
        </div>
        <h3 class="wf-card__title">H3 Resolution 9 Rollup</h3>
        <div class="wf-card__panel" id="wf-p3" aria-hidden="true">
          <div class="wf-card__panel-inner">
            <p>Points are indexed to resolution 9. Each cell sums parcel rows and value, FEMA zone rows and value, sea level rise value, and newly exposed value.</p>
          </div>
        </div>
        <button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p3"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
      </article>
    </li>
    <li class="wf-step">
      <article class="wf-card">
        <div class="wf-card__top">
          <span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M14 3H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"/><path d="M14 3v6h6"/><path d="M9 15l2 2 4-4"/></svg></span>
          <span class="wf-card__index">04</span>
        </div>
        <h3 class="wf-card__title">Flat H3 Map</h3>
        <div class="wf-card__panel" id="wf-p4" aria-hidden="true">
          <div class="wf-card__panel-inner">
            <p>Each cell is colored by the share of its value in FEMA 1% zones, and cells with newly exposed parcels are outlined. A summary panel and three totals sit below the map.</p>
          </div>
        </div>
        <button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p4"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
      </article>
    </li>
  </ol>
</div>
</div>

<div class="case-section" markdown>

## Outputs { #outputs }

$4,236,205,200 of county-assessed value sits in FEMA 1% annual chance zones. A further $1,777,962,400 is inside the 3.2 ft area and outside those zones.

| Slice | Parcel rows | County-assessed value |
|---|---:|---:|
| Total analyzed | 51,243 | $72,855,633,200 |
| In FEMA 1% zones (A, AE, AH, AO, V, VE) | 3,191 | $4,236,205,200 |
| In 3.2 ft SLR Exposure Area | 1,302 | $2,939,310,300 |
| Of those, also in FEMA zones | 826 | $1,161,347,900 |
| Of those, outside FEMA zones (newly exposed) | 476 | $1,777,962,400 |

H3 rollup: 4,963 resolution 9 cells.

<iframe class="map-frame" src="/demos/maui-h3-flood/" width="100%" height="600" style="border:none; border-radius: 8px;"></iframe>

</div>

<div class="case-section" markdown>

## Limits { #limits }

- Assessed value is not market value.
- Values are gross land plus building. Exemptions are not subtracted.
- One point per parcel.
- One sea level rise scenario, 3.2 ft.
- The sea level rise layer is not flooding alone. On Maui island it combines passive flooding, annual high wave flooding and coastal erosion. On Molokaʻi and Lānaʻi it models passive flooding only.
- Counts are parcel rows. 7 rows repeat a TMK, and those repeats carry $0.
- The fetch step drops rows with identical geometry, so stacked condo units may be undercounted.
- The parcel layer is dated April 15, 2026 and was fetched December 12, 2026. The service listed 51,245 records on December 15, 2026.
- 29 invalid FEMA polygons were not repaired.
- There is no building-level damage model.
- 104 of the 476 newly exposed parcels are assessed at $0, so the $1.78B comes from the other 372.

</div>

<div class="case-section" markdown>

## Next Steps { #next-steps }

- Reconcile the two-record gap: order the paged queries and deduplicate on record ID instead of geometry.
- Repair the invalid FEMA polygons and compare totals.
- Add area-weighted and any-touch runs to the repo so the join rule choice can be checked.
- Run the 0.5, 1.1 and 2.0 ft scenarios.
- Report 0.2% annual chance zones separately.
- Show value net of exemptions beside gross value.

</div>
