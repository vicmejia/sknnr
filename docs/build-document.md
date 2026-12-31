# SKNNR product and technical build document

2026-12-24 · Victor

SKNNR turns one to four ordinary Android phones into an indoor cellular walk-test kit. A tester loads a floor plan, walks the building, and leaves with a heatmap, an iBwave-ready CSV, a Wavebi project file and a PDF report.

Two facts shape the build. Stock Android refreshes cell readings about every 2 seconds at best, so 0.1-second sampling is not reachable on an ordinary phone. iBwave publishes no CSV import format that we could find, so that export needs a sample file from an iBwave user.

## Product scope

**Who it is for:** RF engineers and in-building technicians who verify indoor coverage for one or more carriers.

**Version 1 includes**

- Automatic logging of RSRP, RSRQ, SINR, PCI, eNodeB ID, NCI and band for LTE and 5G NR
- Automatic position tracking on a floor plan, with no tapping during the walk
- Floor plans from a file or photographed with the phone camera
- Pins with photos and notes
- Up to four phones, each on its own carrier, in one walk
- Interpolated heatmaps and PDF reports, plus walk logs exported to iBwave as geocoded CSV and to Wavebi as a project file
- Sharing by email or Google Drive

**Version 1 leaves out:** iPhone, a cloud backend or user accounts, throughput and call testing, 2G and 3G, band locking, and automatic floor changes within one recording. Apple gives ordinary apps no comparable access to these readings, and the rest can follow once the core walk is reliable.

## How a walk test works

All setup happens before recording starts. During the walk the tester only walks.

1. **Create a project.** Name the building and floor, then import a floor plan or photograph one.
2. **Set the scale and location.** Tap two points a known distance apart, then place two or three plan points on a map so results carry latitude and longitude.
3. **Pair phones, if more than one.** The lead phone shows a QR code and the others scan it. Each phone shows its carrier.
4. **Check each phone.** The app measures how fast that phone refreshes its signal readings and sets the fastest selectable rate to match.
5. **Align the start.** Stand at a recognisable spot and tap it, walk about 10 metres in a straight line, and tap where you are. This fixes position and heading.
6. **Walk.** Position and signal record on their own. The screen shows the live path, current readings and warnings. Pins with photos and notes can be added at any time.
7. **Stop and review.** The app corrects the path, merges all phones and draws a heatmap per carrier and metric.
8. **Export and share.** Choose Export to iBwave or Export to Wavebi for the logs, or PDF for the report, then send the file by email or Google Drive.

## Requirements and acceptance criteria

The numeric targets are proposals to confirm in the feasibility phase; the features come from the product owner.

| ID | Requirement | Accepted when |
| --- | --- | --- |
| R1 | Log signal and cell data automatically | Every reading the phone exposes is stored with time and position. Missing values are blank, never zero |
| R2 | Track position automatically | On a 200 m loop, median error is 2 m or less and 90% of points are within 4 m, with no taps after the start |
| R3 | Choose a sample interval of 0.1 to 5 seconds in 0.1-second steps | The control moves in 0.1-second steps up to 5.0 |
| R4 | Limit the interval to the phone’s real refresh speed | Values faster than the phone’s measured speed cannot be selected, and the measured speed is shown |
| R5 | Capture a floor plan with the camera or import one | A photographed plan is cropped and straightened. PNG, JPG and PDF files import |
| R6 | Add pins with pictures and notes | Pins can be added during or after a walk and appear in the PDF |
| R7 | Pair up to four phones | Four phones record a 60-minute walk. A phone that drops out for 5 minutes loses no readings |
| R8 | Draw an interpolated heatmap | One map per carrier, technology and metric, with unmeasured areas left blank |
| R9 | Export the walk logs to iBwave as geocoded CSV | The file imports without editing into the iBwave version the customer uses |
| R10 | Export a PDF report | It contains heatmaps, statistics, path, pins, phones used and test settings |
| R11 | Share logs by email or Google Drive | Both work from the results screen. Files are sent only when the tester confirms |
| R12 | Work without a network | Everything except map tiles, email and Drive works offline |
| R13 | Export the walk logs to Wavebi | The current Wavebi opens the file with the floor plan at the right scale, and the file holds every reading. Displaying the readings is accepted with Wavebi’s paid version |

## Architecture

Everything runs on the phones. There is no server to build or operate in version 1.

```mermaid
flowchart TD
  modem["Phone modem<br/>LTE and 5G cell readings"] --> signal["Signal capture<br/>Measures refresh speed, drops repeats"]
  camera["Camera and motion<br/>Lead phone only"] --> position["Position tracking<br/>ARCore first, step counting as backup"]
  followers["Up to 3 follower phones<br/>Each on its own carrier"] --> pairing["Pairing<br/>Aligns clocks, resends missed readings"]
  signal --> session["Walk session<br/>Starts and stops all phones, matches readings to the path by time"]
  position --> session
  pairing --> session
  session --> db["Database and files on the lead phone<br/>Raw readings, path, floor plans, pins and photos"]
  db --> heatmap["Heatmap<br/>Per carrier and metric"]
  db --> export["Export<br/>iBwave, Wavebi and PDF report"]
  db --> plan["Plan view<br/>Path, pins, photos, notes"]
  export --> share["Shared by email or Google Drive<br/>when the tester confirms"]
```

**Technology choices**

| Area | Choice | Reason |
| --- | --- | --- |
| Language and interface | Kotlin, Jetpack Compose | Standard for new native Android apps |
| Android versions | Minimum 12 (API 31), target 16 (API 36) | API 31 brings the current Bluetooth permissions. [Google Play requires API 36](https://developer.android.com/google/play/requirements/target-sdk) for new apps |
| Storage | Room over SQLite, plus image files | Survives crashes and works offline |
| Position | ARCore, with motion sensors as backup | Needs no equipment in the building |
| Phone link | Nearby Connections behind an interface | Discovery and encryption are built in, and it can be swapped |
| Drawing | Compose canvas over a tiled plan image | Handles large plans without running out of memory |

**Code modules:** `signal`, `position`, `session`, `pairing`, `data`, `floorplan`, `heatmap`, `export` and `app`. The first five have no screens. Each hides its Android service behind an interface, so recorded walks can be replayed in tests.

## Signal capture and sample rate

### How fast a phone can really sample

Stock Android serves a new cell reading [at most every 2 seconds, and in some states every 10](https://android.googlesource.com/platform/frameworks/opt/telephony/+/master/src/java/com/android/internal/telephony/DeviceStateMonitor.java). Faster requests [return the previous result](https://android.googlesource.com/platform/frameworks/opt/telephony/+/9c18ff8a2e16c9634cdad487850aa3fb91dd1098/src/java/com/android/internal/telephony/ServiceStateTracker.java). Phone makers can change these values, so the app measures each phone.

| Phone state | Shortest interval on stock Android |
| --- | --- |
| Screen on, not connected to Wi-Fi | 2 seconds |
| Screen on, connected to Wi-Fi, charging | 2 seconds |
| Screen on, connected to Wi-Fi, on battery | 10 seconds |
| Screen off | 10 seconds |

At a walking speed of 1.2 m/s, 2 seconds is a reading every 2.4 m and 10 seconds is one every 12 m. The app must therefore keep the screen on and ask the tester to disconnect from Wi-Fi before recording.

### Capture rules

- **Measure the phone.** Before the first walk, request updates for 60 seconds and time the gaps between readings with new timestamps. The median gap, rounded up to 0.1 seconds, becomes that phone’s fastest interval.
- **Set the control.** The slider runs from the measured value to 5.0 seconds and defaults to the fastest. If a phone measures slower than 5 seconds, show the cause and how to fix it.
- **Request, don’t just read.** Call `requestCellInfoUpdate()`. On current Android, `getAllCellInfo()` [returns cached results and does not trigger a refresh](https://developer.android.com/reference/android/telephony/TelephonyManager?authuser=7).
- **Listen as well.** Register a `TelephonyCallback` for signal-strength changes. These arrive when the signal changes rather than on a schedule, and may add readings between requests.
- **Store each reading once.** Use the reading’s own timestamp to discard repeats and to look up the position at that moment.
- **Flag slowdowns.** If the gap grows past twice the chosen interval, warn the tester and mark that stretch.

### Fields to record

| Output | LTE source | 5G NR source | Notes |
| --- | --- | --- | --- |
| RSRP | `getRsrp()` | `getSsRsrp()` | dBm |
| RSRQ | `getRsrq()` | `getSsRsrq()` | dB |
| SINR | `getRssnr()` | `getSsSinr()` | dB. Some phones do not report it |
| PCI | `getPci()` | `getPci()` |  |
| Cell identity | `getCi()` | `getNci()` | eNodeB ID = CI ÷ 256, rounded down. Sector = remainder |
| Band | `getBands()` | `getBands()` | If blank, derive it from the channel number |
| Channel | `getEarfcn()` | `getNrarfcn()` |  |
| Area code | `getTac()` | `getTac()` |  |
| Carrier | MCC + MNC | MCC + MNC | From the cell, with the SIM’s carrier stored separately |

The source methods are in the `CellInfoLte` and `CellInfoNr` families. Confirm the values on each target phone, because makers fill them in differently.

**5G on a 4G anchor (NSA) needs its own handling.** Many phones report 5G signal strength in this mode without the 5G cell’s NCI. Record the LTE anchor and the 5G signal as two linked readings, and leave NCI blank.

## Automatic position tracking

The lead phone tracks position with ARCore, Google’s camera-and-motion tracking. When the camera loses track, step counting takes over. GPS is too weak indoors to serve as the main source.

| Method | Strength | Weakness | Use in version 1 |
| --- | --- | --- | --- |
| ARCore | Tracks real distance with no building equipment | Needs the camera facing forward, light and visual detail | Primary |
| Step counting with motion sensors | Works in the dark or when the camera is covered | Drifts with distance | Fallback |
| Wi-Fi ranging (RTT) | [Typically within 1 to 2 m](https://developer.android.com/develop/connectivity/wifi/wifi-rtt) | Needs three or more compatible access points at known positions | Later option |
| GPS | No setup | Unreliable indoors | Outdoor map reference only |

ARCore combines visual feature points with motion-sensor data, and [plain surfaces such as white walls give it little to work with](https://developers.google.com/ar/develop/fundamentals?authuser=2). Step counting is credible as a backup: one study with floor-plan constraints reported [mean errors under 0.25 m on 92 m and 175 m routes](https://pmc.ncbi.nlm.nih.gov/articles/PMC6832213/). That was one phone in controlled tests, so expect worse in the field.

### Tracking rules

- Hold the lead phone upright with a clear camera view, by hand or in a chest mount. The other phones can be carried in any way that stays the same for the whole walk.
- Store the raw path at 10 points per second, separately from signal readings.
- Convert ARCore metres to plan pixels with the start alignment. Three degrees of heading error becomes 2.6 m after 50 m, which is why alignment uses two points.
- When ARCore reports lost tracking, continue from the last good position with step counting and mark those points as lower confidence.
- When the tester returns to a place already seen, spread the accumulated error back along the path.
- Never overwrite the raw path. Store the corrected path beside it so a walk can be reprocessed.
- Offer an optional “I am here” correction. It is never required.
- Process camera images in memory only. Do not save them.

The lead phone must be [an ARCore-certified model](https://developers.google.com/ar/devices.md). The others need not be.

## Floor plans, coordinates and pins

**Getting the plan in.** The camera flow detects the page edges, corrects perspective and lets the tester adjust the corners. ML Kit’s document scanner is the first candidate. Files import as PNG, JPG or a chosen PDF page. Keep the original image and work on a copy.

**Three coordinate systems.** Keep them separate in code and convert in one shared module.

| System | Unit | Used for |
| --- | --- | --- |
| Plan | Pixels from the top-left corner | Drawing, pins, heatmap |
| Local | Metres from the plan origin | Tracking, distances, interpolation |
| Geographic | WGS 84 latitude and longitude | CSV export |

Two reference points on a map are enough to solve position, rotation and scale. A third shows the error, and the app warns when it exceeds 2 m. Compare the map-based scale with the measured one and ask the tester to recheck if they differ by more than 5%.

**Pins.** A pin holds a plan position, time, title, note and any number of photos. During a walk it drops at the current position in one tap and recording continues. The in-app camera cannot be assumed to run alongside ARCore on every phone. If it interrupts tracking, use the current ARCore frame as the photo.

## Pairing up to four phones

One phone leads and up to three follow. The lead holds the floor plan and tracks position. Each follower records only its own signal readings, and the lead matches them to the path by time. All phones must travel together, within about 1 m of the lead.

**Connection.** Use Google’s Nearby Connections in its [star layout](https://developers.google.com/nearby/connections/strategies), one hub to many spokes, which works without internet. Put it behind an interface so plain Bluetooth sockets can replace it. Two constraints apply:

- Prefer Bluetooth and avoid the library’s Wi-Fi upgrade. Joining Wi-Fi may slow cell readings to every 10 seconds, so test this in the feasibility phase.
- Ask the tester to switch Bluetooth on. Google announced that from late 2026 the library [no longer turns radios on by itself](https://android-developers.googleblog.com/2026/07/upcoming-changes-nearby-connections-api.html).

**Session protocol**

| Step | Lead | Follower |
| --- | --- | --- |
| Join | Shows a QR code with a one-time session key | Scans it and sends model, carrier and fastest interval |
| Align clocks | Exchanges 20 timed messages, keeps the fastest round trips, repeats every minute | Replies with its own clock reading |
| Start | Sends the start time and chosen interval | Uses that interval, or its own fastest if slower |
| Record | Stores the path and incoming readings | Saves each reading locally first, then sends it with a sequence number |
| Reconnect | Replies with the last sequence number received | Sends everything after it |
| Stop | Requests a final count from each phone | Confirms the count, or resends what is missing |

**Rules**

- Clock error between phones must stay under 100 milliseconds, about 12 cm of walking.
- A follower that loses the lead keeps recording. If the link never returns, its file can be merged later.
- If the lead stops, followers continue for 10 minutes and then save and close.
- Reject a second phone on the same carrier only with a warning. Comparing two phone models is a valid test.

## Heatmap

The heatmap estimates signal between readings with inverse distance weighting: nearby readings count more than distant ones. It is quick enough to run on the phone and easy to explain in a report. Kriging can come later if engineers ask for error estimates.

1. Take one carrier, technology and metric. Exclude repeated readings and, by default, low-confidence positions.
2. Group readings into 1 m squares and take the median of each, so a pause does not dominate.
3. For each 0.5 m cell, combine up to 12 readings within 8 m, weighted by 1 ÷ distance².
4. Leave a cell blank when no reading lies within 8 m. The map never guesses beyond that.
5. Smooth the edges for display only. Exports and statistics use the actual readings.

The radius, cell size and weighting are starting values, stored in settings and printed in the report. The method ignores walls, and the report says so.

**Colours.** Use fixed, editable ranges so two walks can be compared. Proposed RSRP defaults are above -80 dBm, -80 to -90, -90 to -100, -100 to -110, and below -110. Use a colour-blind-safe scale and always show the legend.

**Speed target:** a 5,000 m² floor redraws in under 2 seconds on a mid-range phone. Compute off the main thread and cache each finished map.

## Data model

Signal readings and position points are stored separately and joined by time. This lets the path be corrected, or a late phone merged, without touching the original measurements.

| Table | Key fields |
| --- | --- |
| Project | id, name, address, created time |
| Floor plan | id, project, image files, scale, reference points, conversion values |
| Walk | id, floor plan, start and end time, chosen interval, start alignment, app version |
| Device | id, walk, role, model, Android version, carrier, measured fastest interval, clock offset |
| Position point | walk, time, raw x and y, corrected x and y, source, confidence |
| Signal reading | id, device, sequence number, reading time, technology, serving or neighbour, all fields in the capture table |
| Pin | id, floor plan, walk, x and y, time, title, note |
| Photo | id, pin, file path |

- Times use the phone’s continuous clock in nanoseconds, plus one wall-clock reference per walk.
- Store missing values as null. Android marks them with a very large number, which must never reach an export.
- The combination of device and sequence number is unique, so resent readings cannot create duplicates.
- Write readings to disk within one second, so a crash loses at most the last reading or two.

## Exports and sharing

### CSV for iBwave

The results screen has an **Export to iBwave** button. It saves the logs of one walk, for all phones or selected carriers, as a file the tester can import into iBwave.

**The exact iBwave layout is unconfirmed.** Its public material names the measurements it handles but not a CSV format. Build the exporter from an editable column template, so matching a real iBwave file means changing the template and not the code.

Until then, use this layout: one row per phone per reading. The values below are invented examples.

```csv
timestamp_utc,device,carrier,tech,latitude,longitude,floor,x_m,y_m,rsrp_dbm,rsrq_db,sinr_db,pci,enodeb_id,sector_id,nci,band,channel,position_confidence
2027-01-15T15:04:02.100Z,A,Carrier 1,LTE,40.000010,-75.000020,3,12.4,8.1,-91,-11,14,212,84321,2,,B66,66786,high
2027-01-15T15:04:02.300Z,B,Carrier 2,NR,40.000010,-75.000020,3,12.6,8.1,-97,-12,9,501,,,5276311553,n41,520110,high
```

Check exported values against the ranges in the [iBwave Mobile Survey datasheet](https://www.ibwave.com/storage/app/media/pdf/datasheets/iBwave-Mobile-Survey-datasheet.pdf). For LTE it lists RSRP from -140 to -40 dBm, RSRQ from -20 to -3 dB and eNodeB ID from 0 to 1048575. Report values outside a range to the tester and do not alter them.

### Wavebi project file

[Wavebi](https://claude.ai/artifact/Trx92BEoXrjosDmvM76iii) is the in-building design tool built earlier. Sending walk logs to it lets an engineer compare measured signal with the coverage Wavebi predicts.

**Importing walk tests will be part of Wavebi’s paid version.** SKNNR builds only the export. The current Wavebi opens its own `.wavebi.json` project files and imports floor plan images or PDFs. It has no way to import or display walk-test readings.

| Part | What it does | Where the work is |
| --- | --- | --- |
| Export to Wavebi | Saves one walk as a `.wavebi.json` file with the floor, the plan image, its scale and the readings | SKNNR |
| Import walk test | Adds the readings to the design that is already open, matched to a floor | Wavebi paid version |
| Measured layer | Draws readings on the plan and shows measured minus predicted signal | Wavebi paid version |

**File rules**

- Set `app` to `wavebi` and `version` to `1`. Wavebi rejects a file without that `app` value or a `floors` list.
- Store the plan image in `assets`, and point to it from the floor’s `img` with its size and `ppm`, the pixels per metre.
- Use metres from the plan’s top-left corner, with y increasing downward. SKNNR’s local coordinates should use the same convention so nothing needs converting.
- Put readings in a new `walkTests` list: time, floor, x, y, carrier, technology, band, channel, RSRP, RSRQ, SINR, PCI, cell IDs and position confidence.
- Leave antennas, cables and walls empty. SKNNR does not measure them.

A small sample file built to these rules was accepted by Wavebi’s current project reader, which kept the `walkTests` data but does not use it. Opening a file replaces the project on screen, which is why Wavebi needs a separate import for adding a walk to an existing design.

### PDF report

1. Summary: building, floor, date, carriers and pass rate against the chosen threshold
2. One heatmap page per carrier and metric, with legend and walked path
3. Statistics per carrier: count, minimum, median, maximum, and share of readings in each colour range
4. Cells and bands seen
5. Pins with photos and notes
6. Method: phones, measured refresh speed, tracking confidence and interpolation settings

### Sharing

- **Email:** open the phone’s share sheet with the files attached, so the tester sends from their own mail app. When files exceed 20 MB, suggest Drive.
- **Google Drive:** ask only for the [`drive.file` permission](https://developers.google.com/workspace/drive/api/guides/api-specific-auth). It covers files the app creates or the user opens with it, and Google classes it as non-sensitive. Uploads wait for a connection and resume if interrupted.
- **Project file:** a single archive with the plan, raw data, pins and photos, for backup or for opening on another phone.

## Permissions, privacy and reliability

| Permission | Why | If refused |
| --- | --- | --- |
| Precise location | Android requires it to read cell information | Recording cannot start |
| Camera | Tracking, floor plan capture, pin photos | Step counting only, with a warning |
| Physical activity | Step counting | No fallback when the camera loses track |
| Nearby devices (Bluetooth) | Pairing | Single-phone walks only |
| Notifications | Recording status | Recording still works |

**Keeping a recording alive.** Run capture in a foreground service of type `location`, adding `connectedDevice` when phones are paired. Android [requires a declared type and matching permissions](https://developer.android.com/develop/background-work/services/fgs/service-types), and a location service must start while the app is on screen. Keep the lead’s app on screen throughout, because ARCore needs the camera.

**Privacy.** Data stays on the phones until the tester shares it. Do not collect phone numbers, IMEI or SIM serial numbers. Encrypt the pairing link and reject any phone without the session key.

**Reliability targets**

- A 60-minute walk uses less than 35% of the lead phone’s battery.
- Watch the phone’s heat level. Reduce drawing first, and never reduce logging without a warning.
- After a crash or restart, offer to recover the walk up to the last saved reading.

## Build plan

The estimate is about 22 weeks for two Android engineers, a half-time tester and a part-time designer. It is a planning figure to revise after the feasibility phase.

| Phase | Weeks | Work | Gate to move on |
| --- | --- | --- | --- |
| 1. Feasibility | 1 to 3 | Refresh speed, tracking and pairing on real phones | Position targets look reachable, phone models chosen |
| 2. Single-phone walk | 4 to 9 | Floor plans, automatic tracking, logging, recovery | A 60-minute walk records and survives a crash |
| 3. Results and sharing | 10 to 14 | Heatmap, pins, iBwave, Wavebi, PDF, email, Google Drive | iBwave opens the CSV without edits |
| 4. Four-phone walk | 15 to 19 | Pairing, clock alignment, reconnect, merge | No readings lost after a 5-minute dropout |
| 5. Field trial | 20 to 22 | Real buildings, fixes, release preparation | All requirements accepted in three buildings |

**Feasibility tasks**

- Measure cell refresh speed on four phone models, on and off Wi-Fi
- Record which models report SINR, NCI and band on LTE, standalone 5G and NSA 5G
- Walk a marked 200 m loop with ARCore and measure the error
- Link four phones by Bluetooth for 60 minutes and check that refresh speed holds
- Measure battery and heat on the lead phone for 60 minutes
- Get a CSV file that iBwave accepts

## Test plan

Real phones on real networks decide whether this product works. Emulators cover only the logic.

| Area | Test | Pass mark |
| --- | --- | --- |
| Refresh speed | Run the 60-second check on every target model, on and off Wi-Fi, charging and on battery | Measured value repeats within 0.5 seconds |
| Signal accuracy | Walk beside a professional tool or the phone’s service menu | Median RSRP within 3 dB |
| Position | Walk a marked 200 m loop in an office, a car park and a plain corridor, five times each | R2 targets |
| Lost tracking | Cover the camera for 20 seconds mid-walk | Path continues and is marked low confidence |
| Pairing | Four phones for 60 minutes, moving one out of range for 5 minutes | No missing or duplicate readings |
| Clock alignment | Trigger one event seen by all phones | Within 100 milliseconds |
| Coordinates | Export known points and plot them on a map | Within 2 m of the reference points |
| Heatmap | Feed synthetic readings with a known answer | Matches the expected grid |
| iBwave | Import the CSV into the customer’s version | Loads without edits, with points in the right place |
| Wavebi | Open the file in the current Wavebi. Once the paid version is available, import it into an existing design | Scale matches SKNNR. In the paid version, positions and values match and the design is unchanged |
| Interruptions | Incoming call, low battery, forced close, permission removed | Walk is recoverable |

## Risks and open decisions

### Decisions for the product owner

| Decision | Recommendation | Needed by |
| --- | --- | --- |
| Accept about 2 seconds as the fastest rate on ordinary phones? | Yes. Faster sampling needs rooted phones or a chipset maker’s tools, which is a separate product | Start of the feasibility phase |
| Who can supply a CSV that iBwave already accepts, and which iBwave version? | Ask an iBwave user or iBwave support | Before export work starts |
| Which phone models must be supported? | Choose four, with at least one ARCore-certified lead | Start of the feasibility phase |
| Google Play or private distribution? | Private for the field trial, then Play | Before the field trial |

### Main risks

| Risk | Effect | Response |
| --- | --- | --- |
| A phone model refreshes slowly or omits SINR or NCI | Gaps in data | Test models first and publish a supported list |
| ARCore loses track in plain or dark areas | Position errors | Step-counting fallback, confidence marks, optional correction |
| The pairing link slows cell readings | Fewer readings | Bluetooth only, checked in the feasibility phase |
| iBwave rejects the file | Main export unusable | Template-based exporter and an early sample file |
| Heat or battery drain on the lead phone | Walk cut short | Measure in the feasibility phase and support charging during a walk |
| Four phones carried close together affect each other’s signal | Biased readings | Compare grouped and separate readings, then specify a mount |

## Sources

- Android source: [cell reading intervals](https://android.googlesource.com/platform/frameworks/opt/telephony/+/master/src/java/com/android/internal/telephony/DeviceStateMonitor.java), [cached results](https://android.googlesource.com/platform/frameworks/opt/telephony/+/9c18ff8a2e16c9634cdad487850aa3fb91dd1098/src/java/com/android/internal/telephony/ServiceStateTracker.java) and [the matching compatibility test](https://android.googlesource.com/platform/cts/+/refs/heads/master/tests/tests/telephony/current/src/android/telephony/cts/CellInfoTest.java)
- Android documentation: [TelephonyManager](https://developer.android.com/reference/android/telephony/TelephonyManager?authuser=7), [foreground service types](https://developer.android.com/develop/background-work/services/fgs/service-types), [Wi-Fi RTT](https://developer.android.com/develop/connectivity/wifi/wifi-rtt), [Google Play target level](https://developer.android.com/google/play/requirements/target-sdk)
- Google: [ARCore fundamentals](https://developers.google.com/ar/develop/fundamentals?authuser=2), [ARCore performance](https://developers.google.com/ar/develop/performance), [ARCore devices](https://developers.google.com/ar/devices.md), [Nearby Connections strategies](https://developers.google.com/nearby/connections/strategies), [Nearby Connections change, July 2026](https://android-developers.googleblog.com/2026/07/upcoming-changes-nearby-connections-api.html), [Drive permissions](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)
- iBwave: [Mobile Survey datasheet](https://www.ibwave.com/storage/app/media/pdf/datasheets/iBwave-Mobile-Survey-datasheet.pdf)
- Research: [smartphone step tracking with floor-plan constraints](https://pmc.ncbi.nlm.nih.gov/articles/PMC6832213/)

The LTE and 5G method names, the NSA behaviour and the ML Kit suggestion come from general Android knowledge. The team should confirm them during the feasibility phase.
