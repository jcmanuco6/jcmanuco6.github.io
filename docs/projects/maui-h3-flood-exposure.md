---
hide:
  - navigation
---

<div class="project-hero" markdown>

# Maui H3 Flood Risk: Parcel Value Exposure

<p class="project-subtitle"><strong>Independent Case Study.</strong> Translating FEMA and Sea Level Rise zones into financial exposure for 51,243 parcels.</p>

<ul class="chips">
<li>Python</li>
<li>GeoPandas</li>
<li>H3</li>
<li>PyDeck</li>
</ul>

</div>

<nav class="section-nav">
<a href="#problem-statement">Problem Statement</a>
<a href="#data-technical-architecture">Data &amp; Technical Architecture</a>
<a href="#results-impact">Results &amp; Impact</a>
</nav>

<div class="case-section" markdown>

<h2 id="problem-statement">Problem Statement</h2>

Flood maps show where water can reach — not what's at stake. This project converts Maui County's FEMA flood zones into a dollar figure: $4.24B in assessed property value sits inside today's 1% annual-chance floodplain.

A further $1.78B sits outside FEMA's current boundary but inside Hawaii's 3.2 ft sea-level-rise zone — value with no flood-insurance mandate and no flag on today's maps. That gap is the finding most flood-risk portfolios don't surface.

</div>

<div class="case-section">
<h2 id="data-technical-architecture">Data &amp; Technical Architecture</h2>
<p>51,243 Maui County parcels, each reduced to one interior point and spatially joined to the FEMA and SLR layers (not hexagon-to-zone, which double-counts edge parcels), then rolled up to H3 resolution-9 hexagons for a uniform grid across Maui, Molokaʻi and Lānaʻi. Figures are county-assessed value, not market price.</p>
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
            <p>A Python script pages through the ArcGIS REST services for Hawaii parcels, the FEMA National Flood Hazard Layer, and the State of Hawaii 3.2 ft sea level rise area, then saves each layer as GeoParquet.</p>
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
            <p>Each parcel is reduced to one representative point carrying its assessed value (land plus building). Points are flagged as inside a FEMA Special Flood Hazard Area, inside the 3.2 ft sea level rise area, or newly exposed, meaning inside the sea level rise area but outside today's FEMA zones.</p>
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
            <p>Parcel points are indexed to H3 resolution 9 hexagons, and parcel counts and assessed value are summed per cell, in total and for each flag, so exposure can be compared cell by cell.</p>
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
        <h3 class="wf-card__title">PyDeck Map</h3>
        <div class="wf-card__panel" id="wf-p4" aria-hidden="true">
          <div class="wf-card__panel-inner">
            <p>A PyDeck H3 hexagon layer renders the result on a free CARTO basemap: hexagon height shows assessed value in FEMA zones, and color shows the FEMA share of each cell's value. Tooltips list parcels, assessed value, value in FEMA zones and newly exposed value.</p>
          </div>
        </div>
        <button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p4"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
      </article>
    </li>
  </ol>
</div>
</div>

<div class="case-section" markdown>

## Results & Impact

- Analyzed 51,243 parcels across Maui, Molokaʻi and Lānaʻi.
- $4,236,205,200 of assessed value sits inside FEMA flood zones.
- $1,777,962,400 of assessed value is newly exposed at 3.2 ft of sea level rise, outside today's FEMA zones.

## Limits

Values are assessed values, not market value.

<iframe src="/demos/maui-h3-flood/" width="100%" height="600" style="border:none; border-radius: 8px;"></iframe>

</div>
