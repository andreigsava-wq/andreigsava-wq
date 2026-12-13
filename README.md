I'm Andrei. I work as an estimator, and I build small tools when I need them on the job.

![vanilla JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=111)
![no build step](https://img.shields.io/badge/build-none-6e7681?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/hosted-GitHub%20Pages-222?style=flat-square&logo=github)
![node:assert tests](https://img.shields.io/badge/tests-node%3Aassert-339933?style=flat-square&logo=nodedotjs&logoColor=white)

## Suite

Four apps, each a static page on GitHub Pages. Open a link and it runs. Three of them pass a JSON file you download and load in the next app. Rates and densities in the apps are labeled example assumptions.

| Preview | App |
| --- | --- |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/home-design-planner/main/screenshot.png" width="360" alt="Home Design Planner: a six-room plan on a snap grid, with floor area, wall length, and an example cost."> | **[Home Design Planner](https://andreigsava-wq.github.io/home-design-planner/)** · [repo](https://github.com/andreigsava-wq/home-design-planner)<br>Sketch rooms, doors, and windows on a snap grid, with live floor area, wall length, and a rough example cost. |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/city-planner/main/screenshot.png" width="360" alt="City Planner: a colored parcel grid with dwelling units, jobs, park space, and a walkability score."> | **[City Planner](https://andreigsava-wq.github.io/city-planner/)** · [repo](https://github.com/andreigsava-wq/city-planner)<br>Paint zones, streets, and parks, and read dwelling units, jobs, park space per resident, and a simple walkability score. |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/infrastructure-estimator/main/screenshot.png" width="360" alt="Infrastructure Estimator: site quantities and line items beside cost per dwelling unit, per acre, and per foot of street."> | **[Infrastructure Estimator](https://andreigsava-wq.github.io/infrastructure-estimator/)** · [repo](https://github.com/andreigsava-wq/infrastructure-estimator)<br>Price streets, water, sewer, storm, sidewalks, and lights, with contingency, soft costs, escalation, and phased cash flow. |
| <img src="https://raw.githubusercontent.com/andreigsava-wq/drywall-estimator/main/screenshot.png" width="360" alt="Drywall Estimator: two rooms on the left and a sheet, mud, tape, and screw takeoff on the right."> | **[Drywall Estimator](https://andreigsava-wq.github.io/drywall-estimator/)** · [repo](https://github.com/andreigsava-wq/drywall-estimator)<br>Enter room sizes on a phone, or measure a plan in the browser, and get sheets, mud, tape, and screws. |

### How the files move

You download a JSON file and open it in the next app. Nothing is uploaded. The contract is [`SCHEMA.md`](https://github.com/andreigsava-wq/city-planner/blob/main/SCHEMA.md), copied in the three repos that share it. A reader refuses a different `schema` name, and a `version` newer than the one it implements. Both formats are version 1.

```
home-design-planner  --urban-dev/building-type-->  city-planner  --urban-dev/site-summary-->  infrastructure-estimator
```

Home Design Planner writes one building type: footprint, floors, dwelling units, and an example building cost. City Planner reads it and turns the footprint, with that app's lot-coverage assumption, into the Building land use. It then writes a site summary: acres, street length, intersections, dwelling units, population, and jobs.

Infrastructure Estimator reads that summary. Street length becomes the street, water, sewer, and storm lengths. Intersections, dwelling units, and acres fill their fields. Cost per dwelling unit and per acre come from the estimate that follows. Building types on the summary are listed beside the infrastructure cost so the two example figures can be compared.

Drywall Estimator is the takeoff for a room or a plan on the device. Rooms and measurements stay in the browser (`localStorage`, and IndexedDB for the plan file). Its export is a project JSON file or a CSV of the totals.

## How I build

The pages are HTML, CSS, and JavaScript modules. There is no bundler, and nothing to install before a page runs. Each app repo has a `.nojekyll` file so GitHub Pages serves the files as they are committed. From a clone, `python3 -m http.server` is enough.

The calculations are plain modules: `calc.js` and `takeoff-calc.js` (drywall), `plan.js` (home design), `city.js` (city), and `cost.js` (infrastructure). The page scripts draw and store. The modules are checked with `node:assert`:

```
# drywall-estimator
node test-calc.mjs
node test-takeoff.mjs

# home-design-planner
node test-plan.mjs

# city-planner
node test-city.mjs

# infrastructure-estimator
node test-cost.mjs
```

`home-design-planner`, `city-planner`, and `infrastructure-estimator` also expose that as `npm test`. Those `package.json` files list no dependencies.

A page loads only files from its own repo. Source Sans 3 and Source Serif 4 ship in `fonts/` under the SIL Open Font License. The drywall plan view vendors pdf.js 4.10.38 in `vendor/pdfjs/` (Apache-2.0). City Planner's 3D view is WebGL in `view3d.js`.

The same page is laid out for a phone: a viewport meta tag, CSS breakpoints, and pointer input on the drawing surfaces, including pinch to zoom. Saves stay in the browser. There is no account and no analytics script.
