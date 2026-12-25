# RiverHYPE: Hyporheic Exchange Explorer

RiverHYPE is a Windows desktop application for surface water and groundwater interaction
modeling. It is what HYPE became at version 2.0.0. On an example site, on a project made in
HYPE, or on a new site that starts in RiverHYPE, it runs a HEC-RAS 2025 2D surface water model
and a MODFLOW 6 groundwater model, coupled one way or both ways, tracks particles, delineates
the hyporheic zone, runs solute and heat transport on the groundwater solution, and produces
the site reports that follow. Everything runs and saves on your own computer.

This repository is the public home of RiverHYPE, and of HYPE before it: the downloads and their
updates, the example projects, the changelog and the issue tracker. Development happens in a
separate repository.

## A new site

A surface water model is built and changed in RiverHYPE, on its HEC-RAS screens. In a new
project, make a model for HEC-RAS 2025 there and draw its 2D area and its boundaries. Since
2.2.0 the terrain is then fetched around that 2D area from USGS 3DEP (**Base Terrain**, the tab
USGS 3DEP), or you bring a raster in on the tab Local raster. Start the model under
**Groundwater model**. An imported HYPE project's surface water model is on the same screens:
what you change there is taken into the model before its next run.

## What 2.2.0 does not have yet

RiverHYPE has no HTML viewer file and no view-only copy. For a new site it fetches the terrain
from USGS 3DEP. It does not fetch the flows or the land cover, as HYPE 1.6.1 did: you type the
flows and set the roughness on the HEC-RAS screens.

**If you rely on HYPE 1.6.1 for that, keep it for now and do not take the update it offers.**
An installed HYPE 1.6.1 keeps working as it is.

## Install (Windows)

There is no installer. Download `HypeDesktop-2.2.0-portable.zip` from the
[latest release](https://github.com/USACE-WRISES/hype-app/releases/latest), unpack it in a
folder you can write to, and start `HypeDesktop.exe` in the unpacked folder. Keep the folder
whole: `Update.exe`, `current\` and the other folders beside them belong to the program. No
admin rights are needed. It requires the Microsoft WebView2 Runtime, which ships with Edge on
Windows 10 and 11. The zip holds the modeling runtime, so the first start downloads nothing.
After that the program keeps itself current and offers each update in a banner.

## If HYPE is installed

HYPE offers the update itself, in two steps: first **Download and restart** for the new program
window, then **Install update** for RiverHYPE, which opens when that is done. Your projects and
your downloaded examples stay where they are, and the start page offers each HYPE project for
import. The update cannot be taken back from inside the program.

## If RiverHYPE 2.0.0 or 2.1.0 is installed

It offers 2.2.0 itself, in a banner. Your projects stay as they are. A project that was imported
in 2.0.0 says under **Groundwater model** how its surface water model is put on the HEC-RAS
screens.

## Setting up HYPE 1.6.1 on a new PC

HYPE 1.6.1 stays on its
[release page](https://github.com/USACE-WRISES/hype-app/releases/tag/v1.6.1). Since 2.0.0 its
first start needs one switch, because it looks for its modeling runtime where RiverHYPE's now
is. Before the first start, set the environment variable `HYPE_MANIFEST_URL` to
`https://github.com/USACE-WRISES/hype-app/releases/download/desktop-current/latest-desktop-1.6.1.json`.

## Example projects

The start page offers worked example sites you can download one at a time. Elwha and 28 Texas
sites open with their models already run. Kissimmee, Coffey Road and one Texas site open
without results for now: run their models after one opens.

## What changed

[CHANGELOG.md](CHANGELOG.md), also shown in the program by clicking the version number in the
header and on the start page.

## Support

Open an issue at <https://github.com/USACE-WRISES/hype-app/issues>. Include the version from
the header and, for a modeling problem, the site id or a copy of the project folder.

## How to cite

See [CITATION.cff](CITATION.cff); GitHub shows a "Cite this repository" button built from it.

## Engines and data

Terrain and streams: USGS 3DEP and 3DHP. Engines: HEC-RAS 2025 (2D surface water), MODFLOW 6
(groundwater, and particle tracking with PRT on polygon cells) and MODPATH 7 (particle tracking
on squares). Site data: USGS StreamStats, NRCS soils and NLCD land cover services.

## License

License terms are pending the organization's release decision and will be published here. Until
then, please contact the authors before redistributing or reusing the software.
