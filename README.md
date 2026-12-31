# SKNNR

![SKNNR concept animation: a floor plan loads, a tester walks it while four phones log signal, a coverage heatmap appears, and results export to iBwave, Wavebi and PDF](docs/assets/sknnr-highlights.gif)

SKNNR turns one to four ordinary Android phones into an indoor cellular walk-test kit. Load a floor plan, walk the building, and leave with a heatmap, an iBwave-ready CSV, a Wavebi project file and a PDF report.

**Status:** planning. The animation above is a concept with simulated data, not a recording of the app. This repository holds the specification; there is no app code yet. The next step is the feasibility phase.

## Version 1

- Logs RSRP, RSRQ, SINR, PCI, eNodeB ID, NCI and band for LTE and 5G NR
- Tracks position on the floor plan automatically, with no tapping during the walk
- Imports floor plans from a file or the phone camera
- Records pins with photos and notes
- Pairs up to four phones, each on its own carrier
- Draws heatmaps, and exports to iBwave (CSV), Wavebi (`.wavebi.json`) and PDF

Everything runs on the phones. There is no server and no user account.

## Known constraints

- Stock Android refreshes cell readings about every 2 seconds at best. The app measures each phone and limits the sample rate to match.
- The iBwave CSV layout is unconfirmed until a file that iBwave accepts is available.

## Planned stack

Kotlin and Jetpack Compose, minimum Android 12 (API 31), target Android 16 (API 36). Room for storage, ARCore for position, Nearby Connections for pairing.

Planned modules: `signal`, `position`, `session`, `pairing`, `data`, `floorplan`, `heatmap`, `export`, `app`.

## Documentation

[Product and technical build document](docs/build-document.md): requirements, architecture, data model, export formats, build plan, test plan and open decisions.
