# Assignment: Advanced QGIS
## Worth: 30 Points

## Background

This assignment introduces advanced QGIS techniques that bridge the gap between desktop GIS and programmatic GIS: the Graphical Modeler for building reusable geoprocessing workflows, origin-destination matrix analysis, PyQGIS scripting from the Python console, and running processing algorithms via Python. These skills are especially valuable because they allow you to automate repetitive tasks and document your analysis methodology in a reproducible way.

## Deliverables

Submit a Pull Request merging a branch named `assignment` into `master`. Your branch must contain:

| File | Points | Tutorial |
|------|--------|----------|
| `screencap-piracy-hotspots.png` | 7 pts | Tutorial 1 — Graphical Modeler |
| `screencap-shortest-paths.png` | 7 pts | Tutorial 2 — Origin-Destination Matrix |
| `airports.txt` | 7 pts | Tutorial 3 — PyQGIS Basics |
| `screencap-precip-by-year-table.png` | 9 pts | Tutorial 4 — Processing via PyQGIS |

## Assignment

### Step 0 — Create Your Working Branch

Clone this repository using GitHub Desktop. Create a new branch named `assignment` and do all your work there.

---

### Tutorial 1 — Graphical Modeler (Piracy Hotspot Analysis)

Follow: [qgistutorials.com/en/docs/3/processing_graphical_modeler.html](http://www.qgistutorials.com/en/docs/3/processing_graphical_modeler.html)

The QGIS Graphical Modeler lets you chain together multiple geoprocessing tools into a single reusable workflow — similar to ModelBuilder in ArcGIS. This tutorial uses reported piracy incident data to build a model that buffers points, dissolves overlapping buffers, and counts incidents per cluster to identify hotspot zones.

**Deliverable:** At the final step of the tutorial, take a screenshot of your QGIS Desktop showing the piracy hotspot model output on the map and save it as `screencap-piracy-hotspots.png`.

> **File naming:** The deliverable file is `screencap-piracy-hotspots.png` — note the correct spelling of "hotspots" (not "hostspots").

---

### Tutorial 2 — Origin-Destination Matrix

Follow: [qgistutorials.com/en/docs/3/origin_destination_matrix.html](http://www.qgistutorials.com/en/docs/3/origin_destination_matrix.html)

The origin-destination matrix tool calculates the shortest network distances between every combination of origin points and destination points — producing a table of pairwise distances or travel times. This is used in transportation planning, logistics, and accessibility analysis.

**Deliverable:** At the final step, take a screenshot of your QGIS Desktop showing the results and save it as `screencap-shortest-paths.png`.

---

### Tutorial 3 — Getting Started with PyQGIS

Follow: [qgistutorials.com/en/docs/3/getting_started_with_pyqgis.html](http://www.qgistutorials.com/en/docs/3/getting_started_with_pyqgis.html)

PyQGIS is the Python API for QGIS, allowing you to automate GIS tasks, access layer data, run geoprocessing tools, and export results entirely through Python code — all from within the QGIS Python Console. This tutorial exports airport data from a vector layer to a text file using a Python script.

**Deliverable:** Upload the `airports.txt` file you generated at step 12 to the `assignment` branch of this repository.

> **QGIS Python Console:** Open it via `Plugins` → `Python Console` or press `Ctrl+Alt+P`. The console has an Editor tab (for writing multi-line scripts) and a console tab (for interactive commands). Use the Editor for this tutorial.

---

### Tutorial 4 — Running Processing Algorithms via PyQGIS

Follow: [qgistutorials.com/en/docs/3/processing_algorithms_pyqgis.html](http://www.qgistutorials.com/en/docs/3/processing_algorithms_pyqgis.html)

This tutorial uses Python to call QGIS processing algorithms programmatically — specifically running a zonal statistics algorithm to calculate precipitation totals by year. This is a powerful pattern: any geoprocessing tool you can run manually in QGIS can also be run from Python with `processing.run()`, which means you can batch-process hundreds of files in a loop.

**Deliverable:** At step 15, take a screenshot of the attribute table showing the precipitation statistics by year and save it as `screencap-precip-by-year-table.png`.

---

## Submission

When you have all four deliverables:
1. Add them to the `assignment` branch in your local repository
2. Commit with a descriptive message (e.g., `Add advanced QGIS deliverables — modeler, OD matrix, PyQGIS, precip table`)
3. Push to GitHub and open a Pull Request from `assignment` → `master`
4. Do not merge — leave the PR open for instructor review
