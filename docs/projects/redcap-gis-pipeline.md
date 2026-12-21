---
hide:
  - navigation
---

<div class="project-hero" markdown>

<div class="carousel" aria-label="Project images" markdown>
<div class="carousel__track" markdown>

<div class="carousel__slide" markdown>

![Dashboard with totals and a map of inspection points over Puerto Rico's health regions](../assets/img/redcap-dashboard-top.jpg)

Dashboard map: inspection points over Puerto Rico's health regions
{ .carousel__caption }

</div>

<div class="carousel__slide" markdown>

![Dashboard legend, facility type donut chart and bar chart of inspections by health region](../assets/img/redcap-dashboard-bottom.jpg)

Facility type breakdown and inspections by health region
{ .carousel__caption }

</div>

</div>
<button type="button" class="carousel__btn carousel__btn--prev" aria-label="Previous image">‹</button>
<button type="button" class="carousel__btn carousel__btn--next" aria-label="Next image">›</button>
<div class="carousel__dots"></div>
</div>

# REDCap to GIS: Environmental Health Inspections Pipeline

<p class="project-subtitle">Python ETL from REDCap to PostGIS and an interactive map of 520 equipment inspections in Puerto Rico</p>

<ul class="chips">
<li>Python</li>
<li>PyCap</li>
<li>GeoPandas</li>
<li>PostGIS</li>
<li>Streamlit</li>
<li>pydeck</li>
</ul>

</div>

<nav class="section-nav">
<a href="#overview">Overview</a>
<a href="#workflow">Workflow</a>
<a href="#architecture">Architecture</a>
<a href="#results">Results</a>
<a href="#tools-technologies">Tools &amp; Technologies</a>
<a href="#repository">Repository</a>
</nav>

<div class="case-section" markdown>

## Overview

Inspection records collected in REDCap had coordinates but no map. I built a Python ETL in 2024 so the program could see inspections by place. The public repository is a small rebuild of that pipeline: it contains no original code or credentials.

**My role:** I designed and built this workflow end to end: the REDCap report, the Python ETL with PyCap and GeoPandas, the PostGIS load and SQL clean-up, and the web layer the program used to see inspections by region.

</div>

<div class="case-section" markdown>

## Workflow

<div class="wf-stepper wf-stepper--stack" data-single="false">
<div class="wf-stepper__head">
<p class="wf-stepper__intro">Follow the process. Expand a step for the details.</p>
<button type="button" class="wf-play" aria-pressed="true">Pause animation</button>
</div>
<ol class="wf-steps">
<li class="wf-step">
<article class="wf-card">
<div class="wf-card__top">
<span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M14 3H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"></path><path d="M14 3v6h6"></path><path d="M8 13h8M8 17h5"></path></svg></span>
<span class="wf-card__index">01</span>
</div>
<div class="wf-card__title" role="heading" aria-level="3">REDCap Report via API</div>
<div class="wf-card__panel" id="wf-p1" aria-hidden="true">
<div class="wf-card__panel-inner">
<p>Connected to the REDCap API and exported the inspection report.</p>
</div>
</div>
<button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p1"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
</article>
</li>
<li class="wf-step">
<article class="wf-card">
<div class="wf-card__top">
<span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M8 6l-6 6 6 6"></path><path d="M16 6l6 6-6 6"></path></svg></span>
<span class="wf-card__index">02</span>
</div>
<div class="wf-card__title" role="heading" aria-level="3">Extract with PyCap</div>
<div class="wf-card__panel" id="wf-p2" aria-hidden="true">
<div class="wf-card__panel-inner">
<p>PyCap pulls the report into Python, and the records are loaded into a pandas DataFrame.</p>
</div>
</div>
<button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p2"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
</article>
</li>
<li class="wf-step">
<article class="wf-card">
<div class="wf-card__top">
<span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M12 21s7-5.5 7-11a7 7 0 0 0-14 0c0 5.5 7 11 7 11z"></path><circle cx="12" cy="10" r="2.5"></circle></svg></span>
<span class="wf-card__index">03</span>
</div>
<div class="wf-card__title" role="heading" aria-level="3">Clean Coordinates &amp; Map Facility Types</div>
<div class="wf-card__panel" id="wf-p3" aria-hidden="true">
<div class="wf-card__panel-inner">
<p>Rows with empty coordinates are dropped and each coordinate pair becomes a point in a GeoDataFrame (EPSG:4326). Readable facility type names are added.</p>
</div>
</div>
<button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p3"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
</article>
</li>
<li class="wf-step">
<article class="wf-card">
<div class="wf-card__top">
<span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><ellipse cx="12" cy="5" rx="8" ry="3"></ellipse><path d="M4 5v14c0 1.7 3.6 3 8 3s8-1.3 8-3V5"></path><path d="M4 12c0 1.7 3.6 3 8 3s8-1.3 8-3"></path></svg></span>
<span class="wf-card__index">04</span>
</div>
<div class="wf-card__title" role="heading" aria-level="3">Load to PostGIS &amp; SQL Clean-up</div>
<div class="wf-card__panel" id="wf-p4" aria-hidden="true">
<div class="wf-card__panel-inner">
<p>The points are loaded into PostGIS. In the original pipeline, SQL renamed shortened columns, removed rows for certain user accounts, added facility type, region and inspector names, and set the spatial reference. The rebuild loads with <code>geopandas.to_postgis</code>; that load is untested.</p>
</div>
</div>
<button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p4"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
</article>
</li>
<li class="wf-step">
<article class="wf-card">
<div class="wf-card__top">
<span class="wf-card__icon" aria-hidden="true"><svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6l6-3 6 3 6-3v15l-6 3-6-3-6 3z"></path><path d="M9 3v15M15 6v15"></path></svg></span>
<span class="wf-card__index">05</span>
</div>
<div class="wf-card__title" role="heading" aria-level="3">Publish Map Layer &amp; Dashboard</div>
<div class="wf-card__panel" id="wf-p5" aria-hidden="true">
<div class="wf-card__panel-inner">
<p>The original pipeline published a web layer from ArcGIS Pro. The rebuild replaces it with a Streamlit and pydeck dashboard.</p>
</div>
</div>
<button type="button" class="wf-toggle" aria-expanded="false" aria-controls="wf-p5"><span class="wf-toggle__label">Details</span> <span class="wf-toggle__icon" aria-hidden="true">+</span></button>
</article>
</li>
</ol>
</div>

</div>

<div class="case-section" markdown>

## Architecture

The original data processing workflow, ending in a web layer.

![Flowchart from REDCap report and API through a GeoDataFrame, conda environment setup, script run and point storage database to a web layer](../assets/img/redcap-architecture.png){ .zoomable }

</div>

<div class="case-section" markdown>

## Results

- **520** inspection points mapped, after dropping 3 with bad coordinates
- **78** municipalities in the boundary layer
- **7** health regions
- **12** automated tests

The points come from a 2024 export. The dashboard is a snapshot and does not refresh from REDCap.

The original pipeline loaded to PostGIS and published a web layer; in this rebuild, the PostGIS load and live REDCap export are untested.

</div>

<div class="case-section" markdown>

## Tools & Technologies

- **Python & PyCap**: REDCap API extraction
- **pandas, GeoPandas & Shapely**: cleaning and point geometries
- **PostGIS & SQL**: storage and clean-up
- **Streamlit & pydeck**: interactive dashboard
- **pytest**: automated tests

</div>

<div class="case-section" markdown>

## Repository

[:octicons-arrow-right-24: View the code on GitHub](https://github.com/jcmanuco6/redcap-to-arcgis-online)

</div>
