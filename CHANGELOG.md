# Changelog

## v2.2.0 (2026-12-24)
- A new site's terrain is fetched from USGS 3DEP around the model's 2D area: Base Terrain, the tab USGS 3DEP, Fetch terrain.
- Draw the 2D area on the HEC-RAS screens first, then fetch the terrain, or bring a raster in on the tab Local raster.
- New site: a raster brought in after the 2D area is drawn is cut to the area and a margin of 12 percent, 100 m at least.
- Not fetched yet: the flows and the land cover. A project that has its groundwater model keeps the terrain it has.
- Not yet in RiverHYPE: the HTML viewer file and the view-only copy.

## v2.1.0 (2026-12-24)
- A surface water model is now built and changed in RiverHYPE, on the HEC-RAS screens, as their model for HEC-RAS 2025.
- A new site starts here: bring a terrain in, draw the 2D area and its boundaries, then Start a model here under Groundwater model.
- An imported model's flow area, cell size, breaklines, refinement regions, roughness and boundaries are on the HEC-RAS screens.
- Take the changes lays what you changed there into the model; a surface water run and a two-way run take it first.
- Not taken from the HEC-RAS screens yet: rain and evaporation, a land cover raster, a warm-up, and a terrain file named there.
- The Run button of the HEC-RAS screens runs their model there; the groundwater model reads the Plan's own surface water run.
- Example projects: 28 Texas sites and Elwha now open with their results; one Texas site has none, since its surface run stops.
- Kissimmee and Coffey Road still open without results: run their models after one opens.
- Not yet in RiverHYPE: the HTML viewer file and the view-only copy.

## v2.0.0 (2026-12-23)
- HYPE is now RiverHYPE: a tree of rows with a pane for each, one map, a 3D view, and undo for every change.
- This update takes HYPE's place on your PC. Your HYPE projects stay where they are, and the start page offers each for import.
- A HYPE project is imported into a RiverHYPE project with its input sets, Plans and Runs; the HYPE project stays as it is.
- Not yet in RiverHYPE: panes to build a surface water model, the HTML viewer file, and the view-only copy.
- Model grid: groundwater runs on uniform squares or on a mesh layout of polygon cells, with seven layouts to choose from.
- On a mesh layout groundwater runs one-way, steady or over a period, and two-way over a period; a steady two-way Plan runs on squares.
- Particle tracking runs with MODPATH 7 on squares and with PRT on polygon cells, and names where each particle's path ended.
- PRT holds particles in water at rest and in cells that touch one other cell, so a tracking on a mesh layout runs through.
- Transport models, solute and heat, run on squares and on a mesh layout; on polygon cells their maps are not drawn yet.
- MODFLOW is 6.8.2. Results can differ slightly from 1.6: heads are kept at full precision and MODPATH reads cells as convertible.
- A Plan's solver Tolerances and Head change tolerance are set in its pane; a two-way run with the land surface on needs Strict.
- A two-way run with the land surface on has no particle tracking and no transport model yet.
- The new methods were checked on a small case of the Kissimmee example; full-size qualification runs are still to come.
- A one-way run on a mesh layout can read a small budget residual at a steady start that is nearly at rest.
- A Run's results are kept in the project's own folder, so a project carried to another PC still opens its heads and flow paths.
- A save that cannot be made says so in plain words and changes no file.
- Example projects open from the start page; Elwha and 20 Texas sites were run again here and open with their results.
- Kissimmee, Coffey Road and nine Texas sites open without results for now: run their models after one opens.
- Site Report, Conceptual Model, Cross-Site Comparison, GMS folder, data files and a run manifest are built from a Plan's Run.
- Observations: wells, water levels through time with a chart, water-table points, photos, and a fit of a Run to them.
- Nearby wells: public USGS and DBHYDRO wells from a well catalog on the PC, and a USGS well's water levels added with it.
- No installer: a new PC unpacks one zip and starts HypeDesktop.exe. An installed HYPE updates itself.

## v1.6.1 (2026-11-06)
- Two-way coupling runs with the land surface on over a period, low ground trading water with the cell that holds it.
- With the land surface on, two-way coupling takes a gridded rain on the groundwater outside the surface model's mesh.
- Groundwater with the land surface on no longer stalls where an iteration carried a cell's head past its bracket.
- Two-way Runs show seepage onto dry ground in every exchange view, and a chain stopped while preparing says it starts over.
- A two-way Run over a period counts head above the ground outside its surface water only, and names seepage onto dry ground as a drain.
- Drawn K zones and NRCS soil K land where they are drawn; earlier versions applied them mirrored north to south.
- A new example, Coffey Road in Glades County, Florida: September's rain on a high water table, two-way, results included.
- The Kissimmee River example starts with only its channels wet; the gallery offers version 3 in place of a copy opened in 1.6.0.
- Example packs carry two-way Runs over a period, and a downloaded example keeps every Plan's groundwater results.
- HTML viewer files: click a flow path for its card; a Display tab sets opacity, flow paths, particle animations and color scales.
- HTML viewer files carry every results map and both particle animations with their controls, and open at the app's zoom.
- A groundwater velocity map over a period follows the time bar, and viewer files carry it through time with its arrows.
- Not yet in 1.6.1: a steady two-way pass with the land surface on, and tracking or transport on those Runs or groundwater-only ones.

## v1.6.0 (2026-11-02)
- Model areas: draw or import any outline and name its boundaries; a project no longer starts from a reach.
- Plans: each sets its components, period, coupling and solvers and keeps its own Runs; Run outdated reruns what changed.
- Projects open in a new format, converted with a backup and rebuilt on a model area; saved projects need 1.6.0 or later.
- Two-way coupling runs over a period, the models trading water every coupling interval; steady Plans couple pass by pass.
- Each two-way Run's combined water balance: its raw difference, then what is left after the surface's created water.
- Weather over a Plan's period: rainfall (constant, a series, a gridded file or a design storm) with losses, and evaporation.
- Two-way coupling takes rain, and groundwater that rises to the ground can seep onto dry ground, shown apart in the balance.
- HEC-RAS solves every surface run 1,000 times tighter, keeping far more of its rain and draining water; reruns can differ slightly.
- A Plan's surface Tolerances: Standard by default, Faster for exploring, Tighter for checks; two-way Plans run Standard or Tighter.
- A project no longer reads as open in another window after that window closed and Windows reused its process number.
- Groundwater over a period can start on a surface that is dry at its start, taking the water up through the streambed as it wets.
- Groundwater over a period reads large floodplains' saved surfaces about 3.6 times faster, with the same results.
- A general head boundary skips the cells above its head, which MODFLOW refused, so a low regional head no longer stops a run.
- Groundwater-only Plans run on their waterbodies and boundaries, steady or over a period from their starting heads.
- Waterbodies: a lake, pond or reservoir drawn on the map, through a bed, at a fixed level or open, its level a value or series.
- Every Run gets a Site Report in HTML and PDF, results maps and a data files download; GMS exports follow the active Plan.
- Particle tracking runs two sets, Exchange and Zones, seeding fewer cells away from the water by default, and shows where water came from.
- Particle sets: place your own points, areas or lines, trace them forward or back, and read their paths, fates and zone maps.
- Particle tracking and transport read a two-way Run over a period, rebuilt as a MODFLOW run and checked against it.
- Nearby wells: public USGS and DBHYDRO wells on the map from a downloaded catalog; Find wells searches them and opens their own pages.
- Add one to Observations with its screen where documented and a USGS well's water levels; DBHYDRO's water levels open in DBHYDRO Insights.
- 29 of the 30 example sites are rebuilt on their model areas and re-run with this version.
- A new example, the Kissimmee River in Florida: Hurricane Nicole on the restored and the channelized river, results included.
- Not yet in 1.6.0: two-way coupling with the land surface on, and tracking or transport on groundwater-only Runs.

## v1.5.0 (2026-10-15)
- Events: type, paste or generate a hydrograph on a Flow or Stage boundary, and HEC-RAS runs it with start and maximum maps.
- Groundwater runs through the event: heads, exchange and the water budget at every saved time, and well readings fit over time.
- One event timeline under the map plays the water surface, depth, velocity, heads and budgets, in 2D and 3D.
- Particle tracking, solute and heat transport, the land surface, the report and the comparison all run through an event.
- Two-way coupling replaces the exchange lines: events couple in 2 minute windows, steady runs one pass per click.
- Two-way runs can be cancelled and continued and say how closely the exchange closed; exchange line projects open One-way.
- HEC-RAS 2025 build 5048 with two implicit engines, Shallow water and Diffusion wave; the explicit engine is retired.
- A surface re-run gives build 5048's results: more water through a recession, and inflow placed along the whole Upstream line.
- Land surface with the river package: seepage drains no longer sit below the river's stage, so steady seepage drops on a re-run.
- Projects with an event or two-way coupling open only in this version or later; the Elwha example is re-run on build 5048.
- Many smaller changes: a water budget warning on every run, Base timestep in place of Compute timestep, and undo fixes.

## v1.4.1 (2026-10-02)
- Streams come from the USGS 3D Hydrography Program (3DHP) as map images from zoom 11, replacing the often unavailable NHDPlus HR.
- Picks and traces follow 3DHP's stream network: either end can be clicked first, and drawn reaches take their direction from it.
- The Flow Area is sized by its width alone; the drainage area, the Bankfull depth option and the channel-width box are gone.
- The Model grid loads in a second or two and no longer blocks the app; its 3D imagery follows and is cached.
- Smaller changes: the outage notice covers the map images, exports draw 3DHP streams, and Observations say why a well's head is n/a.

## v1.4.0 (2026-10-01)
- Flow Area: smooth outlines, named boundaries, and conditions along part of a boundary.
- Groundwater on MODFLOW 6.8.0: a river package under Newton, recharge, seepage, drains, wells and solver settings.
- Exchange lines feed the groundwater exchange back to the surface model, checked pass by pass.
- Zone water budgets, a coupling check, and observations scored against the run, with photos.
- Cross-section panel: the water table, floodplain head gradients, zoom and pan, whole-reach profiles.
- Channel carving: plots docked under the map, multi-section edits, and Fit with a minimum depth.
- Undo and redo for every input, map legends, and a 3D view that draws every map layer.
- Faster particle tracking, terrain imports and project opens, with no map freezes.
- Examples re-run on the new engine; Example projects now holds Elwha, and 29 Texas calibration sites remain.
- Desktop: a second launch brings the open window forward; many smaller fixes throughout.

## v1.3.3 (2026-09-17)
- Channel: draw a centerline, or copy the main reach or a tributary, and carve a channel through cross-sections.
- Sections land where the flat LiDAR water surface changes width; with no flat surface only the two ends are placed.
- Each channel has its own row: click a section, drag its end points, set its depth or bed elevation and its slopes.
- Each section's upstream slope sets its bed from the section above; the reach slope, first to last, feeds Manning's.
- A cross-section plot shows the existing ground, the carved shape and the water surface at the design flow.
- Capacity, depth, velocity and average depth come from Manning's equation; Set depth from flow sizes a section to the flow.
- Add sections by clicking the reach, remove or regenerate them; the channel is carved between its first and last sections.
- Every terrain modification has its own row and pane; the Terrain modifications pane lists them in apply order.
- Edit on map reshapes a modification's own line or polygon without touching the reach; Done keeps, Cancel puts it back.
- Velocity: the surface run adds a Velocity (raster) row; the Results row animates the modeled flow, RAS Mapper style, in 2D and 3D.
- Layer panes have Settings and Display tabs: what you are looking at on Settings, how it is drawn on Display.
- Raster colors: continuous or discrete classes, linear or histogram breaks, preset color ramps, and a Full, View or Manual range.
- The color scale covers terrain, water surface, depth, head, concentration and temperature, matches in 3-D, and saves with the project.
- Color scale: the picker on every Display tab shows each color scale as a gradient bar, the current one checked.
- Surface results: a run shows the water surface and wetted extent only; boxes you set by hand stay as you set them.
- NAIP imagery now comes from the USGS National Map, since the previous source is no longer reachable.
- Terrain cross-sections show the water surface while its layer is on, with its elevation and depth under the plot.
- Smaller changes: selecting Wetted extent no longer starts a drawing, new transport results start collapsed, and NAIP errors show once.

## v1.3.2 (2026-09-15)
- Minor visual updates to the workflow.

## v1.3.1 (2026-09-15)
- Minor bug fixes for visualization: the step animation, its color range and the Concentration pane.
- The splash and start screens say what HYPE models, Surface Water/Groundwater Interaction Modeling, in place of the name's expansion.

## v1.3.0 (2026-09-14)
- Heat transport: a temperature model runs through MODFLOW 6 GWE with a daily stream swing; temperature maps, curves and an energy budget.
- Temperatures show in Fahrenheit under US Customary units.
- Transport results open on the maximum over the run, each column's peak over every layer and step; untick the box for a layer and a step.
- Heat: the preset row and a new heat model are named Heat; a heat model row has a checkbox that shows or hides its temperature map.
- Concentration and temperature maps play through their saved steps, on the map and in the 3-D view, with a Play button and a speed slider.
- The 3-D view shows a transport result as a slice at its layer's depth or as the cells above a cutoff, colored as on the map.
- Mass and energy budgets by flow path: mass in and removed, or buffering, lag and mean shift, along each exchange class.
- Habitat by flow path: streambed area, footprint and saturated volume per class, an optional depth filter, and a water-table map.
- Habitat: the streambed card shows the hyporheic volume, equivalent active depth and P90 path depth, and follows the depth filter.
- The Hyporheic Function Screening and its report are retired; its cited rates now seed the transport presets.
- New model: fewer preset rows, each with species options (Salt, Bromide, Chloride; Zinc, Cobalt, Nickel) and cited rates.
- Tree: Transport & Functions holds Transport Modeling and Habitat; a project saved on a screening row reopens on Transport Modeling.
- The Hydraulics Report is now the Hyporheic Hydraulics Report, named for what it covers.
- Breakthrough curves: the chart fills the pane, the wells list is the legend and readout, and Copy and Save export exactly what you see.
- Zoom and pan the breakthrough chart: wheel to zoom, drag a box, Shift-drag to pan, double-click to reset; image exports follow the view.
- Place an observation well on the map from the breakthrough curves pane, at the water table, without leaving it.
- A finished run leaves the map layers as they were; only a stage's first result turns on one layer, and that is saved with the project.
- Fixed: changing the saved time steps with a changed color range could kill the server.
- Fixed: the 3-D view could come up blank on its first visit until Reset view and Fit.
- Fixed: the breakthrough Data view left the chart showing, and tick labels on a 2.5 step dropped their decimal (2.5 read as 2).
- Fixed: reopening a project reads the particle tracking from its folder, not an older copy saved in the project file.

## v1.2.2 (2026-09-09)
- Breakthrough curves are a live chart: hover to read the concentration at any day, and copy or save the still image.
- Observation wells are one row per well: name, screen elevation, observed, computed and residual in labelled columns.

## v1.2.1 (2026-09-08)
- Fixed: a transport run could hang for minutes after solving, then fail while writing its results.
- Fixed: the transport size warning and the particle count read the whole grid box instead of the cells the model solves.
- Injection points are one row each: name, screen elevation, type, value and duration in labelled columns.
- A screen elevation can be set back to the water table from the injection points and observation wells tables.

## v1.2.0 (2026-09-07)
- Transport Modeling: solute transport models (MODFLOW 6 GWT) run on the finished groundwater solution and save with the project.
- New transport model: start from a species preset or blank; reaction, sorption and mobile-immobile transfer are independent choices.
- Injection points on the map, concentration maps by layer and step, breakthrough curves at the observation wells, and a mass budget.
- Boundaries: the model area is any drawn polygon, split into named arcs; surface and groundwater conditions hang off each arc.
- Groundwater boundary conditions: one table per boundary, a gradient category or spatially varying points entered as gradient or head.
- 2D mesh: breaklines with a cell spacing and refinement regions with a cell size, drawn on the map and saved with the project.
- Tree: a Transport & Functions branch holds Transport Modeling and the screening; Hydraulic Alternatives sits under Particle Tracking.
- Many smaller changes: standard-width panes, the report no longer pops up after particle tracking, shorter labels, a probe unit fix.

## v1.1.5 (2026-09-04)
- Boundary conditions: each line spans its whole boundary side by default, or pick two points on the map for a custom line.
- A tributary can be a stage boundary (a constant water surface elevation) instead of a flow; the width inputs are gone.
- The boundary condition overlay is yellow on a dark casing with amber value pills, and map labels no longer overlap.
- NRCS soils review: Fetch beside the map, one table of map units whose rows open their profiles, and two ways out: K field or K-zones.
- Fixed: the soils aggregation method no longer flips back on its own, and a long soil profile no longer spills past the footer.
- Subsurface properties: one hydraulic conductivity table, the base model KH and KV on its first row and each K-zone under it.
- K-zones apply whenever any exist; the use-zones checkbox is gone. Runs saved with it off now report changed inputs.
- K-zone names show as small tags on the map, and a drawn zone can be renamed in the table.
- The layer tree checks off input rows once they are ready, and selecting a boundary no longer ticks its checkbox.
- Many smaller changes: figure tips on how soils become K, a Remove button for the soils K, and the soils line only while in use.

## v1.1.4 (2026-09-02)
- USGS flow lookup: only the statistics that apply at the outlet, grouped by statistic and regression region with its publication.
- Pick which USGS statistic groups to compute (peak flow, flow duration, bankfull); hover a row's icon for its equation and limits.
- The USGS flow review is one screen: outlet and Fetch beside the map, one line per statistic group, only the results scroll.
- Fixed: the USGS, soils and NAIP review maps could lose their overlays (watershed, reach, domain, markers) after a fetch.
- Dialogs open near the top of the window instead of a tenth of the way down; the StreamStats review uses the room for its results.

## v1.1.3 (2026-09-01)
- Land cover: Get NLCD works on networks that block certificate revocation checks (the USACE "revocation status" error).
- Groundwater: sites below sea level lost every stream cell (the zone analysis then failed); a run with no stream cells now stops.

## v1.1.2 (2026-08-31)
- Land cover: Manning's n is its own map layer now, with one-click NLCD 2021 data and drawn override regions the run uses.
- Set Manning's n per NLCD class, or look it up by channel or floodplain condition after HEC's Table 3-1.
- Boundary conditions: inflow and outflow widths, placed on the model boundary where the reach crosses it; blank uses 100 ft.
- The downstream boundary can now be a stage, a constant water surface elevation, instead of a normal depth slope.
- A tributary that enters at the model boundary now runs as a boundary inflow instead of blocking the run.
- The map draws each boundary condition where the run places it, with its value, and map labels no longer sit on each other.
- Fixed: switching unit systems could rewrite tributary flows, well readings, K zones and terrain modifications.
- Smaller changes: drawing a second zone keeps the first one's values, projects open zoomed in, and reruns after reopening work.

## v1.1.1 (2026-08-27)
- The Texas calibration sites now download with their full results and open ready to explore, no rerun needed.
- Opening a downloaded example opens your copy in place; an update asks first, and downloads default to Documents\HYPE Projects.
- Look up hydraulic conductivity by sediment or rock type on Subsurface properties, after Freeze and Cherry (1979).
- The surface water engine choices are now 2D Surface Water or Diffusion Wave (Faster); the GPU option is retired.
- Map tools: streams for reach picking load a zoom level earlier and hide when zoomed out, and the cross-section tool reports slope.
- Smaller changes: an Open folder button on the Project pane, safer reach snapping, and no map zoom when a double-click ends a drawing.

## v1.1.0 (2026-08-26)
- Reaches: a named main reach plus any number of tributaries, each with its own streamflow and inflow line.
- The Main reach sizes itself from a channel width when the NHD has no drainage area.
- Draw a centerline of any length, and edit any map line as a session you can cancel.
- Projects now have their own name, shown in the header, window titles and recents.
- Projects now have a unit system, Metric or US Customary, followed by every input, readout, report and export.
- Terrain modifications: a managed list of carve lines and area edits replaces the single channel carve.
- Contour lines on the Terrain pane, at whatever interval you pick.
- An imported terrain raster now converts to metres from its own unit; before this feet were read as metres.
- The surface water Engine is now a choice: shallow water on the processor or graphics card, or Diffusion Wave.
- Get NAIP imagery from the Map layers pane, no account needed.
- Example projects is now two galleries: finished examples, and the Texas calibration sites as setups to run.
- Both galleries refresh from the releases, so a revised site shows Update available.
- The 3D view has a scale bar, Measure in every view, and a grid preview drawn at full resolution.
- Aquaveo GMS export: true grid location, the model projection, and your project units.
- HYPE now ships only as HYPE Desktop, and the size readouts no longer block a run.
- Many smaller changes: panes, tree groups and header stages regrouped, plus bug fixes and workflow polish.

## v1.0.5 (2026-08-18)
- New start page: New project, Open project and Example projects side by side with your recent projects and what changed in each release, shown once the map is ready and any time from Projects in the header (which replaces the separate New and Open links).
- Example projects: download a finished site from the start page, one at a time, and open it with all of its results to explore before building your own. Works in HYPE Desktop and in the cloud; downloads resume if interrupted.
- A loading screen now covers the app until the map is up, so the start page never appears over a blank window.

## v1.0.4 (2026-08-14)
- The update banner now waits for both update checks before it appears, so updating can no longer split into two steps when the app and the desktop shell update together.

## v1.0.3 (2026-08-14)
- Updating is now one clear step: a single banner covers both the app and the desktop shell, with one download, one restart, and buttons that say what they do (Update and restart, Download and restart, Install update).

## v1.0.2 (2026-08-14)
- Portable installs now clean up the leftover "HYPE Desktop.exe" launcher from the original download, and the portable download ships one standard launcher name (HypeDesktop.exe).

## v1.0.1 (2026-08-14)
- Faster particle tracking results: large MODPATH output now processes in minutes instead of tens of minutes, with progress shown in the run log.
- Desktop runs are no longer bound by the cloud size limits: cell count, DEM resolution, runtime, and particle caps are lifted.
- New experimental rainbow residence-time coloring: color the flow path lines and the animated particles by total or elapsed time, with a legend in the pane, on the map, in the 3D view, and in captures.
- Stalled HEC-RAS runs are now detected and stopped automatically instead of hanging.
- The 2D mesh layer now reappears when you reopen a saved project, drawn from the model's own geometry, and shows on any step while its box is checked.
- Starting a new project now returns the map to the national view and begins fully blank; settings and typed values no longer carry over from the previously open project.
- Manually drawn centerlines now take their direction from the NHD flow direction, so winding reaches no longer come out with upstream and downstream reversed.

## v1.0.0 (2026-08-11)
- First public release.
