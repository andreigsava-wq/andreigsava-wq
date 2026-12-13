One plan, four tools: building → city → infrastructure, with drywall takeoff alongside.

![One plan moving from the building planner to the city planner, the infrastructure estimator, and a drywall takeoff](assets/suite-walkthrough.gif)

I'm Andrei. I work as an estimator, and I build small tools when I need them on the job.

[![Drywall Estimator tests](https://github.com/andreigsava-wq/drywall-estimator/actions/workflows/ci.yml/badge.svg)](https://github.com/andreigsava-wq/drywall-estimator/actions/workflows/ci.yml)
[![Building Planner tests](https://github.com/andreigsava-wq/home-design-planner/actions/workflows/test.yml/badge.svg)](https://github.com/andreigsava-wq/home-design-planner/actions/workflows/test.yml)
[![City Planner tests](https://github.com/andreigsava-wq/city-planner/actions/workflows/test.yml/badge.svg)](https://github.com/andreigsava-wq/city-planner/actions/workflows/test.yml)
[![Infrastructure Estimator tests](https://github.com/andreigsava-wq/infrastructure-estimator/actions/workflows/ci.yml/badge.svg)](https://github.com/andreigsava-wq/infrastructure-estimator/actions/workflows/ci.yml)

## Suite

Four static apps on GitHub Pages. Two files leave the building planner: a floor plan for material quantities, and a building type for the site. The site summary is what the street estimate reads. Rates in the apps are example numbers you edit.

![See-through architectural cutaway showing framing, drywall and building systems](assets/xray-architecture-hero.jpg)

| Preview | App |
| --- | --- |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/home-design-planner/main/screenshot.png" width="360" alt="Building Planner: a footprint on a grid with floor area and wall length."> | **[Building Planner](https://andreigsava-wq.github.io/home-design-planner/)** · [repo](https://github.com/andreigsava-wq/home-design-planner)<br>Footprint, floors, and floor area for one building type. |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/city-planner/main/screenshot.png" width="360" alt="City Planner: a parcel grid with dwelling units, jobs, and park space."> | **[City Planner](https://andreigsava-wq.github.io/city-planner/)** · [repo](https://github.com/andreigsava-wq/city-planner)<br>Place that building type on a site: units, jobs, park space, and a simple walkability score. |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/infrastructure-estimator/main/screenshot.png" width="360" alt="Infrastructure Estimator: street quantities and cost per dwelling unit, acre, and foot of street."> | **[Infrastructure Estimator](https://andreigsava-wq.github.io/infrastructure-estimator/)** · [repo](https://github.com/andreigsava-wq/infrastructure-estimator)<br>Price the streets and utilities from the site summary, with contingency, escalation, and phased cash flow. |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/drywall-estimator/main/screenshot.png" width="360" alt="Drywall Estimator: room sizes and a sheet, mud, tape, and screw takeoff."> | **[Drywall Estimator](https://andreigsava-wq.github.io/drywall-estimator/)** · [repo](https://github.com/andreigsava-wq/drywall-estimator)<br>Sheets, mud, tape, and screws from room sizes, a plan, or an imported floor plan. |

### How the files move

Nothing is uploaded. Each file has a `schema` name and a `version`. A reader refuses a different name, and a version newer than the one it knows. The field lists are in `SCHEMA.md` in each repo.

```
home-design-planner  --floor-plan.json-->  drywall-estimator
home-design-planner  --urban-dev/building-type-->  city-planner  --urban-dev/site-summary-->  infrastructure-estimator
```

The building planner's Export JSON is the floor plan (room outlines and openings). Drywall Estimator imports it: exterior walls are one side of board, interior walls two. A tagged `urban-dev/floor-plan` file is accepted as well, and can carry a ceiling height.

The building type is footprint, floors, units, and an example cost. City Planner turns the footprint into the Building land use and writes a site summary: acres, street length, intersections, dwelling units, and jobs. It can also save two plans and export the difference. Infrastructure Estimator copies street length into the street, water, sewer, and storm lengths.

## How I build

HTML, CSS, and JavaScript modules. No build step, and nothing to install before a page runs. GitHub Pages serves the files as committed (each app repo has `.nojekyll`).

The math is in plain modules: `plan.js`, `city.js`, `cost.js`, `calc.js`, `takeoff-calc.js`, and `interchange.js`. Page scripts draw and store. Checks use `node:assert`:

```
# drywall-estimator
npm test

# home-design-planner
node test-plan.mjs

# city-planner
node test-city.mjs

# infrastructure-estimator
node test-cost.mjs
```

`npm test` in the other three repos runs the same file. None of those `package.json` files lists a dependency.

A page loads only files from its own repo. Fonts ship in `fonts/`. The drywall plan view vendors pdf.js 4.10.38 in `vendor/pdfjs/`. City Planner's 3D view is WebGL in `view3d.js`.

The pages use a viewport meta tag, CSS breakpoints, and pointer input, including pinch to zoom. Saves stay in the browser. There is no account and no analytics script.
