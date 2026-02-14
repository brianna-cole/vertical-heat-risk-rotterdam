# Vertical Vulnerability: Predicting Indoor Heat Risk (vertical-heat-risk-rotterdam)
Building-level indoor heat vulnerability analysis in Rotterdam using 3D BAG, Landsat LST, and socio-demographic data for equity-focused climate adaptation.

## Case Study: Rotterdam, Netherlands
> **Work in Progress:** This repository represents the design and scoping phase of the project. MVP implementation is ongoing.
---

## Executive Summary

Extreme heat events increasingly threaten public health, particularly in dense urban environments with high-rise residential buildings. While outdoor temperature is widely monitored, indoor survivability remains poorly understood, leaving residents—especially those in vulnerable buildings—at risk of heat-related illness or death.  

This project develops a reproducible workflow to assess indoor heat risk in Rotterdam, leveraging 3D building data, satellite-derived land surface temperature, and socio-structural factors. The analysis identifies buildings at highest risk and provides actionable guidance for targeted retrofits or interventions.

---

## Policy & Strategic Relevance

This work aligns with global and Dutch policy priorities:

- **SDG 11.1 / 11.3** — Safe, resilient, and sustainable housing and urban development  
- **SDG 3.d** — Strengthening capacity for health risk reduction in urban areas  
- **UN-Habitat Guidelines** — Prioritizing indoor survivability during heat events  
- **EU Climate Adaptation Strategy** — Improving urban resilience in multi-story housing  

---

## Case Study: Why Rotterdam?

Rotterdam offers an ideal environment due to:

- Dense, high-rise residential buildings with mixed heights  
- Availability of 3D BAG building geometry data  
- Publicly accessible Landsat 8 thermal imagery for urban heat mapping  
- Socio-demographic data to identify vulnerable populations  
- Urban greyness, limited tree canopy, and high impervious surface coverage  

### Local Climate Risks

- Extreme summer heat waves and urban heat island effect  
- Top-floor apartments and older buildings at greatest indoor risk  
- Vulnerable populations including elderly, children, and low-income households  

---

## Project Objectives

- Quantify indoor heat vulnerability across multi-story residential buildings  
- Identify high-risk buildings for targeted retrofits  
- Integrate building physics, urban greyness, and satellite temperature data  
- Produce decision-ready “Vertical Risk Maps” for policymakers  

---

## Methodological Overview

This project combines 3D urban modeling, satellite data analysis, and building-level risk scoring.

**Analytical Components:**

1. Building physics assessment (volume, height, Sky View Factor)  
2. Land Surface Temperature extraction from satellite imagery (Landsat 8 / GEE)  
3. Composite Building Heat Stress Score calculation  
4. Risk prioritization for targeted interventions  

---

## Technical Architecture

### Core Tools & Packages

| Tool / Package | Purpose |
|----------------|--------|
| **QGIS** | 3D BAG import, spatial visualization |
| **R / tidyverse / sf** | Data preprocessing, spatial joins, metric calculations |
| **STATA** | Statistical modeling of risk factors (optional) |
| **Google Earth Engine (GEE)** | Landsat 8 LST extraction |
| **ggplot2 / tmap** | Visualization of maps and heat-risk layers |
| **leaflet / plotly** | Optional interactive 3D risk maps |
| **Quarto** | Reproducible reporting and portfolio-ready outputs |

### Optional Extensions

- Monte Carlo simulation of indoor temperatures under extreme heat events  
- Integration of building energy performance data  
- Multi-scenario urban heat modeling (future climate projections)  

---

## Project Structure

```
Vertical-Heat-Risk-Rotterdam/
├── R/
│ ├── utils.R # CRS handling & helper functions
│ ├── building_physics.R # Extract height, volume, SVF from 3D BAG
│ ├── lst_extraction.R # Landsat 8 Land Surface Temperature processing
│ ├── risk_score.R # Building Heat Stress Score calculation
│ ├── prioritization.R # Identify high-risk buildings
│ └── plotting.R # Maps & visualizations
├── qgis/ # QGIS projects & UMEP outputs
│ └── shadow_analysis.qgz
├── data/
│ ├── raw/ # Source datasets (read-only)
│ │ ├── 3D_BAG/ # Building footprints and heights
│ │ ├── landsat/ # LST imagery
│ │ └── socio_demo/ # Income, age, vulnerability data
│ └── processed/ # Cleaned and merged datasets
├── output/
│ ├── maps/ # High-resolution 2D heat-risk maps
│ ├── 3D_visuals/ # 3D building risk renders
│ └── report.qmd # Quarto policy brief
├── renv.lock # Dependency lockfile
└── README.md # Project documentation

```
---

## Data Sources

### Urban & Geographic

- **3D BAG (Kadaster NL)** — building footprints, heights, and geometry  
- **Building age & type** — municipal records / CBS Netherlands  

### Climate & Satellite

- **Landsat 8 (Google Earth Engine)** — Land Surface Temperature (LST)  
- **Urban Sky View Factor** — derived from 3D BAG for rooftop exposure  

### Socio-Demographic

- CBS Netherlands — age distribution, income, population density  
- Municipal health data — heat-sensitive populations  

---

## Modeling Workflow

1. **Building Physics Assessment**  
   - Extract building volume, height, orientation, and Sky View Factor (SVF) from 3D BAG  

2. **Satellite Heat Exposure**  
   - Extract LST per building footprint for July 15th (peak heat) using GEE  

3. **Heat Stress Scoring**  
   - Compute composite Building Heat Stress Score combining:  
     - Height / top-floor exposure  
     - Building age  
     - Neighborhood greyness (impervious surfaces vs. green space)  
   - Score indicates relative indoor heat vulnerability  

4. **Prioritization & Mapping**  
   - Rank buildings from highest to lowest risk  
   - Produce 2D and 3D “Vertical Risk Maps”  
   - Identify 50 highest-risk buildings for immediate intervention  

5. **Reporting**  
   - Generate Quarto report summarizing methodology, findings, and recommendations  

---

## Key Indicators

**Risk Metrics**

- Building Heat Stress Score per building  
- Top-floor vulnerability assessment  
- Volume-to-green space exposure ratio  

**Equity Metrics**

- Heat risk correlation with income, age, and vulnerability indices  
- Identification of buildings in low-income, elderly-dense neighborhoods  

**Portfolio Deliverables**

- 2D heat-risk maps  
- 3D renders of top-risk buildings  
- Quarto policy brief highlighting actionable interventions  

---

## Reproducibility & Engineering Practices

- Modular R / STATA scripts  
- Dependency management via `renv`  
- Reproducible Quarto report for documentation and portfolio  
- Optional GitHub Actions CI for workflow testing  

---

## MVP Scope (Minimum Viable Product)

To ensure timely completion:

**Geographic Scope:** Rotterdam municipal boundary only  
**Hazard Scenario:** Peak summer day (July 15th, 1:00 PM)  
**Buildings:** Residential multi-story buildings only  
**Analysis:** Building Heat Stress Score per building footprint  
**Outputs:**  
- 1 baseline 2D heat-risk map  
- 3D render of top 50 highest-risk buildings  
- Quarto summary report  

**Success Criteria:**  
- Fully reproducible end-to-end workflow  
- Clear demonstration of vertical indoor heat risk  
- Maps and outputs suitable for portfolio & LinkedIn  

---

## Known Limitations

- LST derived from satellite may not reflect indoor temperatures precisely  
- Assumes static rooftop exposure at one timepoint  
- Limited granularity for building materials and HVAC systems  
- Socio-demographic aggregation at neighborhood level  

---

## Future Enhancements

**Advanced Modeling**  
- Time-series analysis of LST and indoor temperatures  
- Inclusion of building insulation and energy performance  
- Multi-scenario climate projections  

**Netherlands-Specific Extensions**  
- Integration with municipal retrofit programs  
- Identification of buildings for shading, cooling, or ventilation upgrades  
- Vertical equity analysis (risk by floor level)  

---

## Project Status

**Stage:** Design & scoping  
**Next Steps:**  
- Acquire 3D BAG and Landsat 8 datasets  
- Compute preliminary Building Heat Stress Scores  
- Generate first 3D Vertical Risk Map  
- Compile Quarto policy brief  

---

## Portfolio Purpose

This repository demonstrates the ability to:  

- Assess indoor survivability as a health determinant  
- Integrate 3D urban, satellite, and socio-demographic data  
- Identify actionable building-level interventions for policymakers  
- Build reproducible, portfolio-ready workflows  

---

## License

To be determined.

---

## Author

Brianna Cole  
Spatial Analytics | Climate Resilience | Urban Equity  

---

## Suggested Citation (Future)

Cole, B. (2026). Vertical Vulnerability: Predicting Indoor Heat Risk, Rotterdam. GitHub repository.

