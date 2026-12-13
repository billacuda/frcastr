# Changelog

All notable changes to frcastr are documented here.

## [Unreleased]

### ⚙️ Changed

- **Publisher.** frcastr is now published by Billacuda Works: the copyright line, the file details
  of every exe and dll, and the README.

## [0.15.3] - 2026-11-21

### 🛠️ Fixed
- **Radar map works again.** CARTO's dark base map now needs an API key, and RainViewer's free
  radar stops at zoom 7, showing "Zoom Level Not Supported" past it. The base map is now
  OpenFreeMap (light and dark, no key), and radar tiles beyond zoom 7 are stretched from zoom 7.
  This applies to the Radar page and the radar widget.

### 🔒 Security
- **Ingest log lines can't be forged.** A rejected reading's channel name is logged with its line
  breaks removed.
- **Unused jQuery, jQuery Validation, and Bootstrap copies removed.** Nothing loaded them; Bootstrap
  comes from the CDN.

### ⚙️ Changed
- **Code scanning skips generated code.** The .NET security build no longer reports compiler
  warnings from Razor and Regex source-generator output in `obj/`.

## [0.15.2] - 2026-11-16

### Security
- **Setup no longer builds SQL from names.** The database name and the service account name are
  now sent to SQL Server as parameters and quoted there. Before, a name containing `]` could end
  the statement early during setup.
- **Dashboard names can't inject markup.** The copy and delete buttons in the dashboard menu put the
  dashboard's name inside their click handler, so a name containing `'` could break out of it and
  run a script for anyone who opened the menu. The name is now escaped into a data attribute.
- **Widgets escape everything they print.** The widget type is escaped, and the temperature unit
  read from the browser can only be C or F.
- **Logo upload and removal never use a supplied path.** The upload saves the file under a fixed
  name with an extension from the allowed list, and removing the logo deletes that file by name,
  not by the stored URL.
- **RainViewer links open with `noopener`.** The radar attribution link no longer gives the opened
  page access to the dashboard's window.

### Changed
- **Code scanning.** DevSkim, OSV-Scanner, Semgrep, PSScriptAnalyzer, ESLint, and a .NET security
  build with SecurityCodeScan now run on every push and report to the repository's Security tab.
  Workflow actions are pinned to exact commits. The Trivy workflow, which had no Dockerfile to
  scan, was removed.
- **Contributing and security policies.** Added `CONTRIBUTING.md`, `SECURITY.md`, and issue
  templates.
- **Analyzer cleanups.** The NWS points pattern is a generated regex, the setup and test-connection
  code passes cancellation tokens through, and a few smaller code-quality notes were fixed.

## [0.15.1] - 2026-11-15

### Removed
- **AirNow API key mode.** AirNow retired the `observation/latLong/current` service the API mode
  used on 2026-10-01, and it now answers HTTP 410. AirNow sources now read the RSS feed only:
  set `{"provider":"airnow","feedId":<id>}` (the number from
  `feeds.airnowapi.org/rss/realtime/<id>.xml`) or a full `rssUrl`. An existing source still
  configured with `apiKey` reports a clear message telling you to switch to `feedId`. The
  "AirNow" preset in Admin → Data Sources now fills in the RSS config, and the separate RSS preset
  was folded into it.

## [0.15.0] - 2026-11-15

### Added
- **AirNow RSS feed mode (no API key).** An AirQuality source can now read AirNow's EnviroFlash
  RSS feed instead of the JSON API. Set `{"provider":"airnow","feedId":287}` (the number from
  `feeds.airnowapi.org/rss/realtime/<id>.xml`) or a full `rssUrl`. Admin → Data Sources has a new
  "AirNow RSS feed" preset for it. The highest AQI in the feed is written to `aqi.outdoor`.

### Fixed
- **AirNow Test only said "Adapter returned 0 readings".** Every failure (bad config, missing key
  or location, HTTP error, AirNow error response, no reporting area in range) was swallowed. Each
  one now produces a specific message, shown by the Test button and in the source's last error.
  The API key is never included in the message.
- **AirNow config with numeric values was ignored.** `"distance": 25` or `"latitude": 44.05`
  written as numbers made the whole config fail to parse, which silently dropped the API key too.
  Numbers and strings are both accepted now, and lat/lon are parsed culture-invariantly.
- **AirNow `-1` AQI values** (AirNow's "no data" marker) are now ignored when choosing the highest
  AQI.

## [0.14.0] - 2026-09-11

### 🛠️ Fixed
- **The Weather Animation widget could get stuck on rain (or lightning) for days after the sky
  cleared up.** It let a live rain gauge or lightning sensor outrank the forecast, but never
  checked whether that sensor's reading was actually still current — a channel that went quiet
  left its last stored value in place (readings are looked back up to 7 days), so a dead or
  disconnected rain gauge's last nonzero reading kept overriding a perfectly sunny forecast
  indefinitely. Restarting the service didn't help, since the stuck value lived in the database,
  not in memory. The widget now checks the same staleness list the dashboard already uses to gray
  out widgets, and falls back to the forecast-based sky when the sensor reading behind it is
  stale.

## [0.13.0] - 2026-08-04

### ⚙️ Changed
- **Temperature, humidity and dew point are no longer logged from internet sources.** A Pull or
  AirQuality source writing `temperature.*`, `humidity.*` or `dewpoint.*` was feeding the same
  station-wide channels the MQTT sensors feed, so a regional figure fetched off the web landed on
  the history graph beside the station's own readings and could hold an all-time record the
  station never measured. Those channels are now dropped at ingest and come from devices only.
  Air quality, wind, pressure and rainfall from a pull source are unaffected. Records already
  contaminated are repaired once, on the first boot after this upgrade: each affected extreme is
  recomputed from device data, and one with nothing behind it is removed. The readings a pull
  source wrote before this change stay in the database, but they are no longer read back: the
  Period Summary charts, the Monthly Data averages and the all-time records are all built from
  device data alone.
- **Cloud coverage and wind direction are out of the Period Summary.** The Period Summary drew a
  line for every channel that had data, including a dead one and a compass bearing whose average
  and range say nothing — the same two the All-Time Records table and the Monthly Data picker
  already leave out. A chart widget pointed at wind direction by name still gets it; only the
  everything-at-once view makes the cut.
- **Cloud coverage is not collected any more.** Nothing logged it and nothing but the Weather
  Animation widget read it, so it is gone from the Open-Meteo and NWS pull queries and from the
  All-Time Records tab and Monthly Data picker.
- **The Weather Animation widget picks its sky from the forecast.** It used the `cloud.coverage`
  reading, which no longer exists; it now maps the current period's condition text to clear,
  partly cloudy or overcast. Precipitation and lightning still come from the station's own
  sensors — a real reading beats a forecast — and a station with no forecast source configured
  gets the sun, rain and wind scenes as before.

### 🛠️ Fixed
- **The hot-period thermometer showed on some 90° tiles and not others.** The marker tested the
  raw Celsius value against 32.2 °C while the tile printed a rounded Fahrenheit number, so
  everything from 32.0 °C to 32.19 °C displayed `90°` with no thermometer beside it. The test now
  rounds the way the display does — and always in Fahrenheit, so toggling the navbar between °C
  and °F no longer moves which periods are marked. The daily and hourly strips mean different
  things by it, which their tooltips now say: a day is marked when its *high* reaches 90 °F, an
  hour when that hour does.
- **The thermometer was clipped off the edge of narrow forecast tiles.** The glyph was sized on
  the assumption of one emoji per tile, so the sky-and-thermometer pair overflowed the tile and
  was cut off by it — inconsistently, since the 7-Day and Hourly strips scale their icons
  differently. A marked tile now sizes the pair to fit.
- **NWS forecasts from a `units=si` source were about 18° too cold.** The adapter read the unit
  the API reported and then converted from Fahrenheit regardless, so a Celsius response was
  converted a second time. It honors the reported unit now.
- **The moon disappeared from the Weather Animation on cloudy nights.** The night moon and its
  phase glyph were drawn only in the clear and partly-cloudy scenes, so an overcast, rainy, snowy
  or stormy night showed no sky at all. The moon now sits behind the cloud in every night scene.
  Daytime scenes are unchanged — a sun behind a rain cloud reads as the wrong weather, while a
  moon behind one just reads as night.

## [0.12.0] - 2026-08-04

### ➕ Added
- **A "Two columns on phones" choice per dashboard.** The dashboard menu carries a switch that
  pairs widgets on a phone the way they sit on the desktop: two side by side stay side by side,
  while a widget alone in a desktop row still spans the width. It is saved against the dashboard
  and copied when a dashboard is duplicated, and a browser already narrow enough to be in phone
  mode redraws the moment it is toggled rather than on the next load.
- **A "Hide on phones" switch on every widget.** The Add and Edit Widget modals carry a toggle
  that keeps a widget out of the phone stack while leaving it on desktop — for the ones that don't
  earn a full-width row on a small screen. A widget that isn't hidden stores nothing in its config,
  the same convention the color and density controls use.
- **A thermometer marker on hot forecast periods.** The 7-Day and Hourly Forecast strips now show
  🌡️ beside the condition glyph when the temperature reaches 90 °F — the day's high for a daily
  tile, the hour's own temperature for an hourly one. The threshold is held in Celsius (32.2 °C),
  so the same periods stay marked when the navbar toggles between °C and °F.

### 🛠️ Fixed
- **Every widget was a squashed letterbox on a phone.** Below 768 px the grid gave each widget the
  full width but kept its *desktop* row height, and then calibrated cell height so the whole
  desktop layout squeezed into one phone viewport — a widget that was square on a monitor came out
  roughly 4:1, with values and forecast strips unreadable. Phones now get a single-column stack
  ordered by the desktop layout, where each widget's height comes from an aspect ratio suited to
  its type — 2.4:1 for single-value tiles, 1.8:1 for forecast strips, near-square for the radar —
  and the page scrolls to whatever that adds up to. Nothing has to be authored: every existing
  dashboard gets a usable phone view for free. Desktop and tablet layouts are unchanged.
- **The outdoor and indoor temperature tiles were cut off at the top on a phone.** They stack four
  lines — the temperature, humidity and dew point, today's high and low, and the reading's age —
  and each line is sized as a share of the widget's own height. Those shares were written for a
  tile of one or two lines and sum past the height at four, so the stack overflowed its box and,
  being centered, lost the top of the digits. The shares are now drawn from a budget that accounts
  for how many lines a tile actually renders, and the timestamp scales with the widget instead of
  sitting at a fixed 14px that a short tile could ill afford. The temperature and Air Quality tiles
  also get a taller card on phones, with a floor under it so a widget paired into a two-column row
  still has room for all four lines rather than the ratio alone deciding.
- **A phone visit could overwrite the dashboard's saved mobile layout.** Drag and resize were
  already disabled there, but gridstack still fires its `change` event while compacting the grid
  during load, so a machine-generated arrangement was saved over whatever was stored. The phone
  stack is derived rather than authored, so it is now neither read nor written.
- **The dashboard kept the wrong layout after a phone was rotated.** The breakpoint was read once
  at page load, so turning a phone sideways — or unfolding a foldable — left it in whichever mode
  the first paint happened to see. It is now a live media query that rebuilds the grid on the way
  across, releasing the radar's map so it stops fetching tiles for an element that is gone.
- **Forecast strips rendered a dozen slivers in a narrow widget.** The 7-Day and Hourly strips now
  cap how many periods they draw by the width their own container actually has, so a narrow widget
  shows fewer, legible columns — on a wide dashboard as well as on a phone.
- **The thermometer icon appeared at random on the forecast strips.** It was never a heat
  indicator: it was what `conditionIcon` returned when a condition string matched none of its
  keywords, so a tile lost its weather glyph entirely. Open-Meteo emits "Unknown" for WMO codes
  outside its map, and NWS short forecasts such as "Hot", "Areas Of Smoke" and "Blustery" matched
  nothing either. Those keywords are now recognized — smoke, smog, dust, sand and ash join the fog
  tier, hail joins sleet, blustery and squall join the wind tier, and bare "Hot"/"Cold" fall
  through to sun and snowflake — and anything still unmatched renders partly cloudy, which claims
  neither clear skies nor a storm.

## [0.11.0] - 2026-08-03

### 🔒 Security
- **Data source credentials are encrypted at rest.** A source's `Config` holds the MQTT broker
  password, every upstream API key and the hash of a push source's key, and it sat in the database
  in the clear. It is now encrypted with ASP.NET Data Protection through an EF value converter, so
  the encryption happens in one place and none of the fourteen readers — every adapter, the MQTT
  ingestion service, the push key lookup — needed to know about it.
  - Values written before this are recognised by the absence of a marker prefix and read through
    unchanged, then rewritten encrypted by a one-time startup pass. Upgrading needs no manual step.
    The pass cannot be a SQL migration: the encryption belongs to the app and its key ring, which a
    migration script has no access to.
  - A value that cannot be decrypted raises an error naming the key folder rather than reading as
    empty. Treating it as empty would present the source as unconfigured and let the next save
    write that emptiness over a secret that is unreadable rather than lost.
  - **The Data Protection key ring is now as valuable as a database backup.** Restoring one without
    the other leaves every source's config unrecoverable, and the remedy is to clear the affected
    Config and re-enter its credentials. See "Data source secrets" in the README.
- **The Data Protection application name is set explicitly.** It defaulted to a value derived from
  the content root path, so renaming or moving the IIS site silently changed the key isolation
  scope and everything encrypted under the old one stopped decrypting — survivable when the key
  ring only protected auth cookies, not once stored secrets depend on it. **Upgrading signs every
  user out once**, as existing cookies were issued under the old scope.

### 🛠️ Fixed
- **`hasConfig` would have reported every data source as configured** once `Config` became
  ciphertext. It tested `Config != ""` in SQL, and Data Protection is randomised — the same
  plaintext encrypts differently every time, so the comparison encrypted a fresh empty string on
  each query and never matched. It is a null check now, and nothing else filters on the column's
  contents.

## [0.10.0] - 2026-08-03

### 🛠️ Fixed
- **Hourly and daily aggregates were built from a sliver of their bucket, and the rest of the raw
  readings were deleted unaggregated.** Both aggregation services took their retention cutoff as
  `UtcNow.AddDays(-retention)` — an instant landing mid-hour — but grouped readings into whole-hour
  buckets and then pruned everything before that instant. The hourly service runs at two minutes
  past, so the boundary bucket was written from its first two minutes, its readings were deleted,
  and on the next run the remaining fifty-eight minutes were grouped into that same bucket, skipped
  by the dedup because a row already existed, and deleted too. Every hourly average, minimum and
  maximum older than the raw retention window stood on roughly two minutes of a sixty-minute hour;
  the daily rollup lost the same way, a day at a time. Both cutoffs now snap down to a bucket
  boundary, so a partial bucket is never aggregated or pruned.
  - A unique index on `(ChannelName, SourceId, DeviceId, Granularity, PeriodStart)` now backs the
    application-level dedup, turning any recurrence into a failed transaction rather than silent
    loss. The migration de-duplicates existing rows first — keeping whichever covers the most
    readings — because migrations run at startup and a bare index creation against an already
    affected database would refuse to boot the app.
  - Neither service groups by `Unit` any more. A source spelling a unit two ways within one bucket
    used to split it in two, which the new index would reject outright.
  - This repairs the mechanism, not the history. Aggregates already written from partial buckets
    stay as they are; raw readings still inside the retention window are untouched.
- **Weather alerts never displayed.** `/api/weather/alerts` returned a hardcoded `null`, so the
  widget showed "No active alerts" regardless of what the refresh service had stored. It now serves
  the most recent unexpired `AlertCache` row.
- **A sensor that died before a restart never went stale.** The staleness tracker is in-memory and
  began empty on boot, and an entry only appears when a reading arrives — which for a dead sensor
  never happens, so its tile showed a last-known value indefinitely with no warning. Startup now
  primes the tracker from the latest stored reading per channel and device.
- **A device's offline threshold only governed the alert email, not the dashboard.** The stale
  marker read the station-wide setting, so a duty-cycled sensor — an ESP32 waking every five
  minutes — was flagged between every pair of readings no matter what its own threshold said.
- **Trends mixed sensors together.** A bare channel key matched every device reporting that
  channel, so on a station with two sensors on one canonical channel the sample window interleaved
  them and newest-minus-oldest compared different thermometers. A bare key now means the station's
  view — sourceless readings plus the primary device's — matching what current conditions publish
  under the same key.
- **Current conditions grouped the entire readings table** on every cache miss, every fifteen
  seconds. The scan is now bounded to a recent window.

### ⚙️ Changed
- **Purging history recalculates the all-time records it invalidates.** A record whose high or low
  was set inside the purged range used to keep standing on a reading that no longer existed. Any
  affected record is now recomputed from what survived — across both raw readings and aggregates,
  since once raw rows age out an aggregate is the only remaining evidence of an extreme — and one
  with nothing left behind it is deleted rather than left holding a number no data supports. The
  **All-time records** checkbox now means "delete the rows outright"; leaving it off keeps them and
  recalculates. Preview reports how many will be reset, and the result and the audit entry report
  how many were recalculated and how many were cleared.
  - A record that lands on an aggregate can only be dated to that bucket's start — the exact minute
    went with the raw rows.
- **The purge takes a date range and a sensor**, replacing the single "everything before a date"
  cutoff. Both dates read as inclusive in the station's time zone and either may be left open, so
  picking one day for both bounds purges exactly that day. Narrowing to one sensor leaves the
  forecast and alert caches alone, since they are station-wide; combined with **Everything** it
  erases one sensor's entire history and nothing else. An unbounded purge now has to be asked for
  explicitly rather than falling out of a request that omitted its dates.
- **MQTT messages and push batches write in one round trip.** All-time records were updated one
  channel at a time, each with its own save, so a payload carrying temperature, humidity and
  battery cost three read-modify-write cycles; a hundred-reading batch cost two hundred.
- **Push ingest can attribute readings to a device** via an optional `device` key naming an already
  registered Device ID. Unlike MQTT it does not auto-register — a push source is authenticated by a
  shared key, so a typo is reported back rather than silently creating a device. Readings without
  the key stay station-wide, which is what existing clients send.

### 🔒 Security
- **CSRF protection across the JSON APIs.** Every non-GET action on every controller now validates
  an antiforgery token; the API-key ingest routes opt out, having no session to forge against. A
  rejected token returns an explanation rather than an empty 400, since a stale one is the ordinary
  result of leaving a tab open past a session rollover.
- **Sensor names are escaped in the purge results.** They are auto-registered from MQTT topic
  segments — attacker-influenced text arriving on the broker, not something an admin typed.
- **SVG logo uploads are rejected.** `/uploads` is served same-origin, so an SVG logo is a stored
  script that runs when its URL is opened. Uploads are now capped at 5 MB, checked against the
  leading bytes of the format they claim, and clear any previous logo — including an `.svg` left by
  an older build. `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy` are set ahead
  of the static file handlers.
- **Data source secrets are no longer rendered into the page.** The Data Sources table embedded each
  source's full config — the MQTT broker password and every upstream API key — in a `data-source`
  attribute on every row. Neither the table nor the list endpoint carries it now; the edit form
  fetches it when opened.
- **History, export and monthly data are bounded and rate limited.** All three are anonymous, and
  `period=year` could ask the server to materialise every row the station holds, with export
  additionally buffering it all as a string. Each storage tier is now capped in SQL, and the bulk
  endpoints get their own window separate from the global limit.
- **The OpenAPI document requires an administrator** in production, matching the Scalar UI in front
  of it.
- **Deploys no longer wipe the Data Protection key ring.** `deploy.ps1` mirrors the publish output
  with `robocopy /MIR`, which deleted `data-protection-keys` because it is generated at runtime and
  never published — signing every user out on each deploy. It is now excluded alongside `uploads`.
- **The session timeout survives a configuration reload.** `Auth.SessionTimeoutHours` was applied by
  mutating the cookie options instance held at startup, and `setup-generated.json` is registered
  with `reloadOnChange`, so any reload rebuilt those options and silently reverted to the 30-day
  sliding default. It is a post-configure hook now.
- **Unhandled exceptions render the error page.** Neither `UseExceptionHandler` nor
  `UseStatusCodePages` was registered, so `Pages/Error` was unreachable and production returned a
  bare 500 with an empty body.

### ESP32 firmware
- The deep-sleep entry point is marked `[[noreturn]]`, so the path after a failed sensor read is
  provably unreachable rather than resting on the compiler inlining three frames to see it.
- The README notes that a device's offline threshold now governs the dashboard's stale marker as
  well as the alert email — which is what lets a five-minute duty cycle stop being flagged between
  readings.

## [0.9.0] - 2026-07-31

### ➕ Added
- **Monthly Data**, a new History tab between Period Summary and All-Time Records. All twelve
  months across the top, with that month's **avg high**, **avg**, **avg low** and the number of
  **days** the averages stand on beneath each one. A year selector switches between the years on
  record and an **All time** column that pools each month across every year — recomputed from the
  underlying daily figures rather than averaged from the per-year averages, so a month with three
  days in one year cannot outweigh a full month in another. A month that recorded nothing shows
  `–`; one that has not happened yet shows `n/a`; one still being lived in averages the days it
  has. Any logged channel can be picked, not just temperature.
  - Served by `/api/weather/monthly`, which returns every year in a single response, so switching
    years never goes back to the server. Days are bucketed in SQL — one row per day rather than a
    month of per-minute readings pulled into memory — and read off the station's local calendar,
    not UTC's, so a station west of Greenwich is not filed into next month at dinner time.
    Averages route through the same raw/hourly/daily tiers the History chart uses, so a month
    reads the same whichever tier still holds it.
- **The daily forecast shows a high and a low** beneath each condition icon. The low was always in
  the data — it lives in the overnight period the widget's daytime filter throws away — so the
  extremes are now taken across every period of the day. The pair shares one degree sign and drops
  the unit letter to fit; a day down to its last period has no spread left and still renders as the
  single figure it is.

### ⚙️ Changed
- **Dew point reads in whole degrees** on the humidity and temperature tiles. It is a derived
  companion to the reading the tile is actually about, and a tenths digit on it competed with the
  value above it.
- **The History channel list sizes itself to its channels.** It was a fixed 190px with the labels
  truncated, which cut per-device keys like `temperature.indoor@attic-02` down to
  `temperature.indo…` — exactly the part that tells two sensors apart. It now grows to the widest
  channel, up to a ceiling that keeps a pathological label from crowding out the chart.

### 🛠️ Fixed
- **Chart tooltips named the value but never the moment.** Scatter datasets are `{x, y}` objects
  with no chart labels behind them, so Chart.js had nothing to put in the tooltip title and left it
  empty — a point could be read off but not placed in time. Each point now carries its own local
  date and time, to the minute on every view but a year's, whose points are one per month.

## [0.8.2] - 2026-07-31

### 🛠️ Fixed
- **The Period Summary chart drew humidity as a staircase.** Sensors report relative humidity to a
  tenth of a percent and it is logged that way, but `channelConv()` rounded the series to whole
  percent before plotting, quantizing every point onto an integer step and flattening the real
  movement between them. Humidity now converts at one decimal, so the curve follows the readings.
  The chart tooltips and the all-time records table read off the same conversion and pick up the
  tenths with it; the widget tiles deliberately do not, and keep showing whole percent — a glance
  surface has no use for a digit that flickers on every poll, the same reasoning that keeps forecast
  temperatures whole regardless of **Display → Show tenths**.

## [0.8.1] - 2026-07-31

### 🛠️ Fixed
- **Timestamps showed UTC instead of local time**, putting an evening record or a recent sighting on
  tomorrow's date. Two distinct causes, both now fixed everywhere they appear:
  - `/api/weather/records` served timestamps with no zone. They are stored in UTC but read back
    from the database with an unspecified `DateTimeKind`, so they serialized bare and the browser
    took them as already-local. They are now tagged UTC on the way out — the same treatment history
    points already got — and the **All-Time Records** table converts them. The table also runs its
    dates through the page's existing `utcTs()` guard, so an untagged instant can no longer be
    misread.
  - Server-rendered timestamps were formatted on the server, which has no idea what zone the viewer
    is in. A new `local-time.js` formats any element carrying a `data-utc` attribute in the
    browser's own local time and hangs the full timestamp off its tooltip; the server keeps writing
    its own text as the no-JavaScript fallback. Applied to **Last Seen** on Devices, **Last Polled**
    on Data Sources, **Last Triggered** on Webhooks, the audit timestamps on Audit Log and the admin
    dashboard's recent activity, **Created** on Users, and the oldest/newest bounds on Data.
- **The History date pickers opened on the wrong day** for anyone behind the server's clock — a UTC
  server handed an evening visitor in the Americas tomorrow's date and an empty chart. Both the
  chart and export date default to the browser's own calendar day now.

## [0.8.0] - 2026-07-28

### ➕ Added
- **Per-widget padding and text size**: the Add and Edit Widget dialogs gained two sliders —
  **Padding** (0-16px) and **Text size** (60-200%) — saved into the widget's config alongside the
  existing custom text color. Both ride CSS custom properties (`--widget-pad`,
  `--widget-font-scale`) applied to the widget element, the same mechanism the color option already
  used, so all 20 widget types pick them up without any renderer knowing they exist. Sliders preview
  live on the dashboard behind the Edit dialog and revert if you cancel. A widget left on the
  defaults stores neither key, so it keeps tracking the baseline.
- **All-time daily high/low on the Air Quality widget**, matching the outdoor/indoor/water
  temperature tiles. `hiLowHtml()` took a `unit` argument it never used; it now takes an optional
  formatter instead, defaulting to the temperature treatment the temperature tiles share, so AQI can
  render whole-number extremes with no unit conversion and no degree sign.

### 🛠️ Fixed
- **Forecast widgets silently dropped periods they were configured to show.** Both the daily and
  hourly renderers capped the list a second time by measured width — one item per 72px (daily) or
  64px (hourly) — so a widget set to 7 days rendered 5 on a tablet-sized dashboard with no
  indication the rest existed. The cap is gone; every configured period is now rendered and the
  contents scale to fit instead, sized from the item count via container-query units so they reflow
  on resize with no measurement. The daily widget also collapses to one entry per calendar day,
  which matters when two forecast sources aggregate into multiple daytime buckets for one day.
- **All-Time Records listed wind direction**, whose all-time min/max converge on 0° and 359° and
  say nothing. `/api/weather/records` now filters it out. The rows stay in the database and are
  still written — they are just not served.

### ⚙️ Changed
- **Tighter widget padding and larger forecast type.** Widget padding drops from 8px to 4px.
  `.widget-body` is the container-query context that every value inside a widget scales against, so
  the reclaimed space goes straight into larger readings on the outdoor, indoor, air quality,
  feels-like, water temperature and date/time tiles. Forecast strips also scale considerably larger
  and spread over the widget's full height: the day/hour label, condition icon, temperature and
  precipitation chance all size off the same terms, so they grow and shrink together and the strip
  keeps its proportions at any widget size and period count.
- **Forecast temperatures are always whole degrees**, regardless of the **Display → Show tenths**
  setting added in 0.7.0 — that entry listed forecasts among the places tenths applied, and this
  narrows it. A forecast is an estimate, so a tenths digit implies a precision the source does not
  have. Live sensor readings, daily hi/lo, the records table and the history chart are unaffected.
- **New forecast widgets default to 7 days** instead of 5.

## [0.7.0] - 2026-07-28

### ➕ Added
- **DS18B20 sensor support** in the ESP32 reference firmware (`esp32/frcastr-sensor/`): a new
  `SENSOR_DS18B20` option alongside the existing SHT3x and DHT22 choices, wired over 1-Wire via the
  `OneWire`/`DallasTemperature` libraries. DS18B20 is temperature-only, so its state payload omits
  `humidity` entirely rather than publishing a bogus value — the server-side field mapping already
  treats missing fields as absent, so no data source changes are needed.
- **Tenths-precision temperature display**: a new **Display → Show tenths** setting
  (`Display.TemperatureDecimals`) switches every temperature reading in the app — dashboard tiles
  (outdoor/indoor, feels-like, water temp, dew point, daily hi/lo, forecast), the All-Time Records
  table, and the Period Summary chart's plotted resolution — between whole-degree and one-decimal
  display. The tenths digit renders in smaller text (`72.4°`), matching the existing convention used
  for secondary unit labels inside widgets. Off by default, so existing dashboards are unaffected
  until turned on.

### 🛠️ Fixed
- **All-Time Records ignored every display-unit setting**: the table printed the canonical stored
  value for every channel — °C, km/h, hPa, mm — with no conversion and no unit suffix, regardless of
  the navbar C/F toggle or the wind/pressure/rain units chosen in Settings. It's the one place in the
  app that didn't already do this; the Period Summary chart converts every point through the same
  `channelConv`/`convertPoint` helpers, which the Records table now reuses.

### ⚙️ Changed
- **Build against .NET 10.0.10** — bumped the pinned `Microsoft.EntityFrameworkCore.*`, `Microsoft.AspNetCore.Identity.EntityFrameworkCore`, `Microsoft.AspNetCore.Identity.UI` and `Microsoft.AspNetCore.OpenApi` package references from 10.0.9 to 10.0.10, and the `dotnet-ef` local tool in `.config/dotnet-tools.json` to match. The direct `Microsoft.OpenApi` 2.11.0 pin from 0.6.2 stays and is still doing work: `Microsoft.AspNetCore.OpenApi 10.0.10` still declares the vulnerable `Microsoft.OpenApi 2.0.0` transitively.

## [0.6.2] - 2026-07-26

### 🔒 Security
- **Pinned `Microsoft.OpenApi` to 2.11.0** to clear CVE-2026-49451 (GHSA-v5pm-xwqc-g5wc, high / CVSS 7.5): a circular schema reference sends the document reader into uncontrolled recursion and terminates the process by stack overflow. The vulnerable 2.0.0 arrived transitively through `Microsoft.AspNetCore.OpenApi 10.0.9`, and upgrading that package does not help — even its newest patch still declares `Microsoft.OpenApi 2.0.0` — so the fix is a direct reference in `frcastr.Web`. The advisory patches both the 2.x line (2.7.5) and the 3.x line (3.5.4); 2.x is the one ASP.NET Core 10 is built and tested against, and 3.x is a major release adding OpenAPI 3.1 support, so this stays on 2.x. Real exposure was theoretical: frcastr only *generates* an OpenAPI document from its own endpoints and never parses one supplied by anyone, and the flaw is in the reader.

## [0.6.1] - 2026-07-26

### 🛠️ Fixed
- **Humidity vanished from a temperature tile bound to a device's own channel**: companion channels (humidity, dew point) were resolved from the widget's *canonical* channel rather than the one it is actually bound to, so a tile on `temperature@indoor-01` — what a source publishes when its `fieldMapping` names bare `temperature`/`humidity` instead of a room — looked for `humidity.indoor@indoor-01` and then `humidity.indoor`, neither of which exists, and showed no humidity at all. The outdoor tile hid the same bug behind a wrong answer: `humidity.outdoor` from the pull source existed, so the sensor's tile paired its own temperature with the NWS station's humidity. Companions are now derived by swapping the leading segment of the bound channel (`temperature@indoor-01` → `humidity@indoor-01`, `temperature.attic` → `humidity.attic`) and resolved most-specific first — the bound channel's companion on the bound device, then the canonical companion on that device, then the same two station-wide. Widgets bound to canonical channels resolve exactly as before.

## [0.6.0] - 2026-07-26

### ➕ Added
- **Admin → Data, with a history purge**: a new page showing what is stored — row counts and the oldest/newest timestamp for raw readings, hourly and daily aggregates, all-time records, and the forecast and alert caches — plus a purge that removes everything or everything before a date, per store. Retention was passive until now (`Weather.*RetentionDays` rolling data off in the background), so recovering from a miscalibrated sensor or a test rig meant writing SQL by hand. **Preview** reports exactly what would go before anything is deleted, and the purge button stays disabled until `PURGE` is typed. Deletes run in 50,000-row batches, because one unbounded `DELETE` over a year of readings escalates to a table lock and stalls ingestion. Only the six weather stores are touched — devices, data sources, widgets, dashboard layouts, users, settings and the audit log are never in scope. Under a date cutoff, an all-time record is removed only when its high *and* its low both predate the cutoff, so a record still anchored by a surviving reading stays. Audit-logged as `Data.Purged`.
- **Water Temperature widget** for a pool or spa: the reading sits over an animated water scene that changes with it — icy below 77 °F, cool to 84 °F, open water to 90 °F, steamy above. Thresholds are editable per widget, so a hot tub and a cold plunge can each use their own. They are stored in °C to match how readings are stored, and shown in whatever unit the site is currently displaying. Reports on the new canonical `temperature.water` channel, which also gets tighter sanity bounds (−5 – 60 °C) than the `temperature.*` family fallback.
- **Channel display labels**: a channel can be shown under a friendly name — call `temperature.indoor` "mqtt" on screen — without renaming it. Channel names are load-bearing (sanity bounds match on the `temperature.` prefix, the calculated channels look up `temperature.indoor`/`.outdoor` by exact name, and °C/°F conversion tests the same prefix), so the stored name stays canonical and the label is layered on for display only. Edited under the new **Admin → Channels** page, which lists every known channel key with its current reading, so a single device's key (`temperature.indoor@outdoor-01`) can be labeled without touching the channel the rest of the station shares. Resolution goes most-specific first: exact key, then canonical channel, then the key itself. Labels appear in the History sidebar, chart and records table and in the widget channel pickers, where the option's *value* stays the channel key — widgets bind by key, so clearing a label can never break a widget. The CSV export keeps canonical names, since two exports of the same data must not disagree.
- **Device column in the CSV export and the All-Time Records tab**, and a warning on **Admin → Devices** when two enabled devices report the same canonical channel — the condition behind merged history and records that overwrite each other, which nothing surfaced until now.
- **Test mode** for previewing dashboards: an administrators-only panel that overlays simulated readings on the dashboard so layouts, animations and new widgets can be exercised without waiting for the weather. Any channel can be set, including ones no sensor reports yet, and scenario presets (Freezing, Hot & humid, Storm, Pool day, Cold plunge, Hot tub) fill several at once. Nothing is recorded and nothing is sent: the module only mutates the in-memory poll result the dashboard is about to draw, and state lives in `localStorage`. A banner stays on screen the whole time it is active. The gate is server-side — the script and panel render only inside `@@if (User.IsInRole("Administrator"))`, so a non-admin is never sent either and `window.TestMode` does not exist for them.

### 🛠️ Fixed
- **Deleting a device returned a 500**: all-time records are unique per `(ChannelName, DeviceId)` on an unfiltered index — SQL Server treats NULLs as equal, which is what keeps exactly one station-wide row per channel — while the record FK is `ON DELETE SET NULL`. A device that shared a channel with a station-wide row (any channel a pull source also reports) had its record nulled straight into that row, so the delete violated the unique index. Records are now folded into the station-wide row explicitly, keeping the wider pair of extremes with their own timestamps and sources, and the whole delete runs in one transaction. Aggregates that the FK turns station-wide are collapsed where they now duplicate a period, the same way a channel re-key does, so the History chart cannot draw one period twice.
- **History drew two devices as one line**: selecting `temperature.indoor` charted the indoor and outdoor sensors as a single series. The readings were always stored per device, but nothing downstream used it — the history API never resolved the device id, and the page bucketed points by channel name alone. History series are now keyed `channel@device`, matching how the dashboard already addresses readings, and the API returns a device lookup for the ids present in the result rather than stamping a key onto every one of tens of thousands of rows. Station-wide channels from pull sources keep their bare names.
- **The History page remembers what you left it on**: hidden channels, per-series colors, the period and date, and the active tab all persist in `localStorage`, the same store the dashboard uses for layouts. Previously every reload re-ticked every channel and reset the colors. A hidden series is hidden as its dataset is built rather than after the first draw, so it no longer flashes in and disappears, and stored keys that no longer exist are ignored.
- **Deleting a data source silently did nothing**: readings and aggregates hold a non-nullable FK with `DeleteBehavior.Restrict`, so any source that had ever recorded a reading could not be removed — SQL Server rejected the delete and the 500 was thrown away by a client that reloaded regardless, making failure and success look identical. The endpoint now counts its dependents first and answers **409** with the real numbers; confirming re-sends with `force=true`, which deletes the source's readings and aggregates in 50,000-row batches and the source itself in one transaction.
- **Admin actions that failed said nothing**: seven actions across five pages were `await fetch(…); location.reload();` with no check on the response, so a rejected delete or a failed toggle reloaded the page and showed the unchanged row. All of them now go through one shared `adminFetch` helper that surfaces the server's message and reloads only when the action actually worked.

## [0.5.0] - 2026-07-26

### ➕ Added
- **Multi-device MQTT ingestion**: a single MQTT data source can now serve any number of sensor devices. A new `topicPattern` config key (e.g. `frcastr/{device}/state`) extracts a device id from the topic, and the subscribe filter is derived from it automatically when `topic` is omitted, so the subscription and the matcher cannot drift apart. Previously `channelMapping` was an exact-topic dictionary lookup, so wildcard subscriptions connected fine but every message was silently discarded unless its full literal topic was a key in the map — meaning each device needed its own data source row and hand-enumerated topics.
- **`Device` entity**: devices auto-register on their first message (disable with `"autoRegisterDevices": false`) and carry a friendly name, location, model, firmware version, last-seen timestamp and per-device offline threshold. `WeatherReading`, `WeatherReadingAggregate` and `WeatherChannelRecord` gained a nullable `DeviceId`, so readings from non-device sources (NWS, OpenWeatherMap, Open-Meteo) are unaffected.
- **Per-device channel keys**: readings are addressed as `temperature.indoor@greenhouse-01`, with channel names themselves staying canonical so sanity bounds and calculated channels (dewpoint, feels-like, wind chill, heat index) apply per device. `GetCurrentReadingsAsync` now groups by `(ChannelName, DeviceId)`; grouping by channel alone meant two devices reporting the same channel overwrote each other on the dashboard and shared one all-time record row.
- **Primary device flag**: the primary device's readings are also published under the bare canonical channel name, so widgets bound to `temperature.outdoor` keep working when the station's own sensor becomes a device.
- **JSON MQTT payloads**: a message may now carry several measurements (`{"temperature":21.4,"humidity":55.2}`) mapped to channels via a new `fieldMapping` config key. Bare-decimal payloads and the legacy `channelMapping`/`channelUnits` keys still work unchanged. Optional `deviceId` and `firmware` payload fields are consumed as device metadata.
- **Admin → Devices page**: lists every registered device with last-seen status, and supports renaming, setting location/model, per-device offline thresholds, enable/disable, choosing the primary device, and deletion. Reachable from the admin dashboard cards and quick links.
- **Device-level offline alerts**: `SensorOfflineBackgroundService` now also emails when a whole device stops reporting or publishes an `offline` last will. This check reads `Device.LastSeenAt` from the database, so unlike the in-memory per-channel check it still fires after an app restart.
- **ESP32-S3 reference firmware** under `esp32/frcastr-sensor/`: a PlatformIO sketch (WiFi + MQTT with last will + SHT3x or DHT22) that implements the device contract. Flash the same sketch to every board, changing only `DEVICE_ID`.
- **`esp32-mqtt` data source preset** that pre-fills the multi-device MQTT config template.
- **Per-device channel overrides**: a device can redirect its readings to different channels than the ones its data source's `fieldMapping` names — `temperature` → `temperature.outdoor` for an outdoor sensor sharing a source with an indoor one. `fieldMapping` is per source, so identical boards flashed from one sketch all published the same field names and landed on the same channels; renaming the device changed only its display name, leaving an outdoor sensor reporting `temperature.indoor@outdoor-01` with indoor sanity bounds and feeding `dewpoint.indoor`. Overrides are applied before validation, so bounds, calibration offsets and calculated channels all follow the channel the reading ends up on. Edited under **Admin → Devices → Edit**; the key matches either the payload field name or the channel the source resolved it to.
- **Re-keying a device's stored history**: the device dialog lists the channels a device already has rows under, with counts, and can move them onto the new channel names so a corrected override does not leave the history stranded. Readings and aggregates are renamed in place; where the target already has rows, all-time records merge by extreme and overlapping aggregate periods collapse with sample-count-weighted averages, so nothing is discarded.
- **Prefix sanity bounds**: channels outside the canonical set now fall back to family bounds (`temperature.*`, `humidity.*`, `dewpoint.*`, `pressure.*`, `battery.*`) instead of being completely unvalidated, plus a `battery.voltage` default.

### ⚙️ Changed
- **Indoor Temperature widget no longer shows a dew point**: it renders temperature with humidity and today's high/low in one tile, matching the outdoor widget. Indoor dew point tracks room temperature closely enough that it added nothing the humidity reading did not already convey. `renderTempHumidity` now takes a null dew point channel to omit it, and honors the same `showDewpoint` config flag the standalone humidity widgets already used.

### 🛠️ Fixed
- **"Feels like" was never calculated without a wind sensor**: `feelslike.outdoor` was computed inside an `if (wind is not null)` block, so any station lacking a `wind.speed` channel — an ESP32 reporting only temperature and humidity, for instance — never got the channel at all and the Feels Like widget stayed empty. Feels-like is now published whenever there is an outdoor temperature, with humidity and wind refining it when present. `heatindex.outdoor` was gated on wind for the same reason despite depending only on temperature and humidity, and is now published without it; `windchill.outdoor` genuinely needs wind and remains gated.
- **"Feels like" mirrored the thermometer in mild weather**: outside the wind-chill (≤ 10 °C with wind ≥ 4.8 km/h) and heat-index (≥ 27 °C with RH ≥ 40 %) domains, the calculation returned the raw air temperature, so for most of the year feels-like was identical to the measured temperature and humidity and wind had no effect. That middle band now uses the Bureau of Meteorology apparent temperature (`AT = Ta + 0.33e − 0.70ws − 4.00`), which varies continuously with temperature, humidity and wind. Wind chill and heat index still apply inside their published domains.
- **Heat index ignored the two published NWS adjustments**: the Rothfusz regression is least accurate in very dry and very humid corners, where the NWS specifies correction terms. Both are now applied, which notably affects warm, very humid conditions (RH > 85 % between 27–31 °C).
- **Device-scoped tiles showed a live value but no high/low**: `GET /api/weather/daily-extremes` keyed its response by bare channel name only, so a widget bound to `temperature.indoor@indoor-01` looked itself up by that key and found nothing. Device-scoped keys are now emitted alongside the bare ones.
- **Today's high/low pooled every device under the bare channel name**: with two sensors on the same channel, a tile took its live reading from the primary device but its high/low from whichever device happened to be warmest — an attic sensor set the day's high for the living-room widget. Bare keys now cover only sourceless readings plus the primary device's, exactly the set `GetCurrentReadingsAsync` publishes under those keys.
- **Widget companion channels ignored the bound device**: a temperature or humidity widget pointed at one device's channel paired it with the station-wide humidity and dew point, mixing two rooms in one tile. Companion channels now follow the device of the channel they accompany, falling back to the station-wide reading for devices that report only some of a widget's channels.
- **Stale badge never appeared on widgets bound to the primary device's channels**: `staleChannels` reported the device-scoped key only, so a widget still bound to `temperature.indoor` kept displaying a last-known value with no warning after the sensor stopped reporting. The primary device's stale channels are now reported under both keys, matching how its readings are published.
- **Feels Like widget ignored its channel picker**: the widget editor offers a channel selector for it and saved the choice, but the renderer had `feelslike.outdoor` hardcoded. It now honors `config.channel`, which matters since feels-like is published per device as well as station-wide.
- **New and edited MQTT sources needed an app restart**: `MqttBackgroundService` only re-scanned for sources when it held zero clients (`if (_clients.Count == 0)`), and failed clients were never removed from the list, so once any one source connected no source added afterwards was ever picked up. The service now reconciles its live clients against the database every 30 seconds — connecting new sources, dropping removed or disabled ones, and reconnecting those whose config changed.
- **MQTT config edits were ignored until restart**: the channel mapping was captured in the message-handler closure at connect time, so changes saved in Admin had no effect on a running connection. Config is now read from the reconciled source entry on each message.
- **MQTT readings misparsed on comma-decimal servers**: `decimal.TryParse` used the current culture, so a sensor publishing `21.4` was read as `214` where the server locale uses a comma decimal separator. Parsing is now invariant.
- **MQTT clients were never disconnected on shutdown**: the cleanup loop sat after a `while (await timer.WaitForNextTickAsync(stoppingToken))` that throws on stop rather than returning false, so it was unreachable. It now runs in a `finally`.
- **MQTT readings could sit up to 15 s stale on the dashboard**: the ingestion path never evicted the `weather-current` output cache tag, unlike the HTTP ingest endpoint. It now does, via a new `IWeatherCacheInvalidator` abstraction that keeps the Infrastructure project free of an ASP.NET Core dependency.
- **MQTT sources had no client id**, so broker logs showed only random GUIDs. Each connection now uses `frcastr-<sourceId>-<random>`.
- **Admin Test button understated MQTT config problems**: it used its own copy of the config model that ignored `channelMapping` and `channelUnits`. Both paths now share one `MqttSourceConfig`, and the test result reports the filter it subscribed to, whether each message matched `topicPattern`, the device ids seen, and the channels each payload resolved to.

## [0.4.2] - 2026-07-07

### 🛠️ Fixed
- **Alerts refresh crashed every tick, silently blocking severe-alert emails**: `AlertsRefreshBackgroundService` hardcoded `AlertCache.SourceId = 0` with a comment claiming "0 = NWS system source," but no `DataSources` row with `Id = 0` was ever seeded (`Id` is an identity column starting at 1), so every save threw `FK_AlertCaches_DataSources_SourceId` and aborted before the severe/extreme alert email step ever ran. The service now finds or creates a real "NWS Alerts" `DataSource` row (`Type=Alerts`, matching the existing admin-configurable source type used by `DataSourceTestService`) and uses its actual `Id`, so the source is also visible/manageable from Admin → Data Sources.

## [0.4.1] - 2026-07-02

### 🛠️ Fixed
- **Weather animation widget shows the moon during daytime**: `SunriseSunsetService` anchored its CoordinateSharp calculation on the UTC calendar date instead of the station's local calendar date. CoordinateSharp binds each sunrise/sunset/dawn/dusk/moonrise/moonset event to the UTC calendar day of the date it's given, so for stations far from UTC a single local day's morning and evening events can straddle two different UTC days — pairing "today's" sunrise with yesterday's or tomorrow's sunset. This made `isNightNow()` think it was night for several hours before sunset (west of UTC) or after sunrise (east of UTC). The service now anchors on the station's local date and scans the neighboring UTC days, keeping whichever result actually converts back to that local date.

## [0.4.0] - 2026-06-30

### ➕ Added
- **Moon-phase night animation for Weather Animation widget**: the `wa-sun` and `wa-partly-cloudy` animations now show the current moon-phase emoji (from `/api/weather/moon`) instead of the sun disc whenever the current time is before sunrise or after sunset (per `/api/weather/sun`), and switch back to the sun automatically at sunrise. Cloud/rain/snow/lightning animations are unchanged since they never rendered a sun/moon disc.

### ⚙️ Changed
- **Weather animation cloud thresholds adjusted**: `wa-cloud` now triggers above 65 % cloud coverage (was ≥ 50 %); `wa-partly-cloudy` now covers 20–64 % (was 20–49 %).

## [0.3.0] - 2026-06-27

### ➕ Added
- **Open-Meteo current conditions pull**: `OpenMeteoAdapter` now implements `IDataPullAdapter` in addition to the existing forecast adapters. A new "Open-Meteo (current conditions)" preset (type=Pull) is available in the data source dialog. It fetches the `current=` endpoint and emits `temperature.outdoor`, `humidity.outdoor`, `pressure`, `cloud.coverage`, `wind.speed`, `wind.direction`, and `wind.gust`. Coordinates fall back to global station settings if not in the source config.
- **Partly cloudy weather animation** (`wa-partly-cloudy`): new animation showing a sun peeking behind a drifting cloud; triggers automatically when `cloud.coverage` is between 20–49 %. The `manualCondition` config option also accepts `"partly-cloudy"` for manual override.

### 🛠️ Fixed
- **Open-Meteo data source presets used wrong provider string**: the "Open-Meteo (forecast)" preset was writing `{"provider":"open-meteo"}` (with hyphen) to the config, but `OpenMeteoAdapter.Provider` is `"openmeteo"` (no hyphen), causing adapter lookup to fail in both the test service and the poll background service. Both presets now write `{"provider":"openmeteo"}`.
- **Open-Meteo current conditions source never polled**: the only Open-Meteo preset set `type=Forecast`, which `DataPullBackgroundService` ignores. The new current-conditions preset sets `type=Pull` so the background service includes it in the poll cycle.
- **Open-Meteo adapter not detected by URL in pull and test services**: `DataPullBackgroundService` and `DataSourceTestService` now detect `api.open-meteo.com` in the source URL and route to the openmeteo adapter, matching the existing behavior in `ForecastRefreshBackgroundService`.

### 🛠️ Fixed
- **Weather animation widget always shows sun**: the `animClass` function only returned `wa-cloud` when wind speed exceeded 50 km/h, so cloudy or overcast conditions always rendered the sun animation. The NWS data-pull adapter now parses `cloudLayers` from the observation response and emits a `cloud.coverage` channel (0–100 %). The animation logic now shows the cloud animation when `cloud.coverage` is ≥ 50 % (scattered or heavier), falling back to the wind-speed check when no cloud data is available.
- **Outside temp widget H/L uses wrong day boundary**: the `/api/weather/daily-extremes` endpoint was using `DateTime.Today` (server local midnight) to bound the calendar day. It now reads `Station.TimeZone` and converts UTC now to station local time, so the high/low resets at local midnight regardless of where the server is hosted.
- **Anonymous users can only see the Default dashboard**: `GetNames`, `GetWidgets`, and `GetLayout` filtered by `OwnerId == null`, so dashboards created by a logged-in admin (stored with their `OwnerId`) were invisible to logged-out users. All three endpoints now skip the owner filter when the request is anonymous, making all dashboards publicly visible.

### ⚙️ Changed
- **Outside temp H/L moved to bottom-left of widget**: the daily high/low temperatures in the Outdoor (and Indoor) Temperature widgets now appear left-aligned at the bottom of the widget card, below the timestamp row, instead of centered in the middle of the card alongside humidity.
- **Hourly and daily forecast widget text and icon scaling**: icons and labels now use container-query units (`cqmin`) so they grow proportionally with widget size; cell minimum widths increased (daily: 56 → 72 px, hourly: 50 → 64 px) for better readability on tablets and larger displays.

## [0.2.0] - 2026-06-23

### ➕ Added
- **N/S/E/W labels on wind compass**: the wind widget compass now shows all four cardinal direction labels (N, S, E, W) inside the circle, not just N.
- **Year period on History page**: the period selector now includes "Year" in addition to Day/Week/Month, with the x-axis using monthly granularity. Export also gains the Year option.

### 🛠️ Fixed
- **History chart shows data 4 hours early / cuts off recent readings**: `WeatherReading.Timestamp` is stored as UTC but SQLite returns it with `Kind=Unspecified`. System.Text.Json serialized these without 'Z', so JavaScript's `Date` constructor parsed them as local time, shifting all points by the UTC offset. Fixed by calling `DateTime.SpecifyKind(..., DateTimeKind.Utc)` on all timestamps returned from `GetHistoryAsync`, so the JSON serializer emits 'Z' and browsers interpret them as UTC. The history API endpoint also now treats the parsed date parameter as UTC midnight and clamps `end` to `DateTime.UtcNow`, ensuring today's readings are never excluded by a timezone-shifted midnight boundary.
- **Pressure widget clips "inHg" unit**: the metric row now wraps when value + unit exceed the widget width, so long unit labels like "inHg" drop to the next line instead of being hidden.
- **Wind direction label cut off**: the direction label (N, NNE, NE, etc.) is now shown to the right of the speed value on the same line instead of below it, preventing it from being cut off in shorter widgets.

### ⚙️ Changed
- **History scatter chart is now a single combined chart**: all sensor channels are plotted on one chart instead of one chart per channel. A sidebar on the left lists each channel with a checkbox to show/hide it and a color picker to customize its color. The x-axis time unit adapts to the selected period (hour/day/month). Values are converted to the global unit settings (temperature °C/°F, pressure hPa/inHg/mmHg, wind speed km/h/mph/kn/m/s, rainfall mm/in) and the tooltip shows the unit alongside the value. Timestamps are displayed in the browser's local time zone.

### ➕ Added
- **24-hour time format toggle for DateTime widget**: the Add/Edit Widget dialog Simple mode now shows a "Time Format" dropdown (12-hour / 24-hour) for the Date/Time widget type. Previously only configurable via raw JSON (`{"format":"24h"}`).
- **Dew point in Temperature widgets**: the Outdoor and Indoor Temperature widgets now show dew point alongside the humidity secondary line (`dp 12.3°`), in muted text. Dew point is read from the pre-calculated `dewpoint.outdoor` / `dewpoint.indoor` channels.
- **AQI value colored by national standard**: the Air Quality widget's primary AQI number is now colored using the official US AQI color bands — green (0–50), yellow (51–100), orange (101–150), red (151–200), purple (201–300), maroon (301–500).
- **Station lat/lon exposed to front-end**: `window.frcastrConfig` now includes `stationLat` and `stationLon` from `Station.Latitude`/`Station.Longitude` settings. The Radar widget defaults to the station location when no per-widget lat/lon is saved.

### 🛠️ Fixed
- **Rainfall unit label ignores global setting**: `R[14]` only updated the display unit label (`mm`/`in`) when a reading value was present. The unit label is now set from `cfg.rainUnit` unconditionally, so it reflects the global setting even before the first reading arrives.
- **Wind speed unit label ignores global setting**: same pattern as rainfall — `R[6]` now sets the unit label (`km/h`, `mph`, `kn`, `m/s`) from the global setting independent of whether a value is available.
- **Feels Like widget doesn't fill container**: `R[13]` was using fixed Bootstrap font classes (`display-5`, `fs-4`) that don't respond to container queries. It now uses `buildMetric()`, matching all other metric widgets.
- **AirNow preset returns 0 results**: the preset populates `"apiKey": ""` in the data-source config JSON. `??=` null-coalescing doesn't replace empty strings, so the `AirNow.ApiKey` global setting was never read. The adapter now uses `string.IsNullOrWhiteSpace` checks for `apiKey`, `lat`, and `lon` before falling back to global settings.
- **Sunrise/Sunset widget shows no data**: `SunriseSunsetService` and `WeatherController` were calling `double.TryParse` without `CultureInfo.InvariantCulture`. On systems with a non-English locale, `"44.05"` fails to parse (expecting `"44,05"`), causing the service to return null and the widget to show "No sun data". Both now use `NumberStyles.Float, CultureInfo.InvariantCulture`.
- **Pressure trend arrow based on full day instead of 3 hours**: the rising/falling/steady direction was computed from all history points (up to 24 h). It now filters to the last 3 hours before calling `trendDirection`, reflecting recent pressure movement.
- **Pressure/temperature trend arrows were vertical (↑↓)**: changed to diagonal (↗↘) which better conveys gradual rise/fall.

### ⚙️ Changed
- **History page uses scatter plot instead of bar graph**: each raw reading is now plotted as a point at its actual timestamp (x-axis = time, y-axis = value), giving a true picture of reading distribution. Previously readings were aggregated to daily min/avg/max bars.
- **Wind widget layout**: compass now stacks vertically — compass disc on top, speed value and direction label below — for better use of square/wide widget layouts.
- **Metric value font size increased**: `metric-value` scaled from `min(44cqh, 26cqw)` to `min(55cqh, 45cqw)`, filling more horizontal space in wide widgets. Unit and sub-text sizes adjusted proportionally.
- **Last-updated timestamp styling**: widget timestamps are now barely visible (30% opacity) under normal conditions and switch to dark red (`text-danger`) only when data has not updated for 10+ minutes. The intermediate yellow warning state is removed.
- **Radar map hides zoom buttons on mobile**: Leaflet's `+`/`−` zoom controls are hidden on viewports narrower than 768 px; pinch-to-zoom remains available.

### ➕ Added
- **Per-widget text color**: the Add/Edit Widget dialogs now have a "Custom text color" toggle with a color picker. The chosen color is stored in the widget's config (`config.color`, saved globally on the `WidgetDefinition`) and drives a `--widget-color` CSS variable on the widget container, coloring both the **title-bar text** and the primary value/number text. Muted units and timestamps are left at their default color for legibility. Leave the toggle off to use the theme default.
- **Combined temperature + humidity widgets**: the Outdoor and Indoor Temperature widgets now show humidity beneath the temperature (humidity rendered at a smaller size). Controlled by `config.showHumidity` (default on) with an optional `config.humidityChannel` override. The standalone Humidity widgets remain available.
- **NWS Current Conditions data-source preset**: Admin → Data Sources now has a "Provider preset" dropdown that fills the Config JSON and sets the source Type for common providers (NWS current/forecast, OpenWeatherMap, WeatherAPI, Open-Meteo, AirNow), so configuring NWS current conditions no longer requires hand-typing `{"provider":"nws-current"}`.
- **Open-Meteo forecast adapter** (`provider: openmeteo`): new `IForecastAdapter` + `IHourlyForecastAdapter` fetches 14-day daily and hourly forecasts from [Open-Meteo](https://open-meteo.com/) (no API key required). Create a Forecast data source with URL `https://api.open-meteo.com/v1/forecast`; lat/lon fall back to `Station.Latitude`/`Station.Longitude`. WMO weather codes are mapped to human-readable condition strings. Supplement or replace NWS for locations with poor NWS coverage.
- **CoordinateSharp for sun and moon times (no API required)**: `SunriseSunsetService` now uses [CoordinateSharp](https://coordinatesharp.com/) (v3.4.1.1) for all celestial calculations — sunrise, sunset, solar noon, civil dawn/dusk, moonrise, moonset, moon illumination, and moon phase — without any external HTTP call. The `sunrisesunset.io` HTTP client registration has been removed. The math-based `SolarCalculator` and `MoonPhaseCalculator` are retained as fallbacks in `WeatherController` when lat/lon are not configured.

### 🛠️ Fixed
- **Golden PM missing; Golden AM showing civil dawn**: the CoordinateSharp migration left `SunriseSunsetService` with `GoldenHourEvening` hardcoded to `null`, and `WeatherController.Sun` mapped Golden AM to civil dawn (sun −6°) rather than golden hour. The service now derives both golden-hour times from the NOAA `SolarCalculator` (sun 6° above the horizon) for the station's coordinates, and the controller maps `GoldenHourMorningEnd`/`GoldenHourEveningStart` to them. `SunriseSunsetResult` gained a `GoldenHourMorning` field.
- **Wind compass doesn't fill the widget**: the compass was sized from `el.clientHeight` measured before layout (often falling back to 44 px) with fixed-size text. The compass disc and needle now scale with the widget via container-query units (`min(72cqh, 45cqw)`), and the speed/direction readout scales to the space beside it, so the widget fills properly at any size.
- **Date/time, temperature, humidity, pressure, rainfall, and AQI widgets didn't scale to fill**: these used fixed Bootstrap font classes (`display-5`, `fs-*`). Values now scale with the widget using container-query units (matching the moon widget), via shared `.metric-value`/`.metric-sub` classes on the `container-type: size` widget body.
- **Pressure trend used an ephemeral client buffer**: the Pressure Trend widget's sparkline and trend were built from an in-memory poll buffer (max 60 points, lost on reload). It now fetches the channel's persisted readings from `/api/weather/history` (cached 60 s per widget) and computes the rising/falling/steady arrow from that logged window, so the trend survives reloads and reflects actual logged data.
- **Moon phase widget doesn't fill widget**: the widget was switching to a compact table layout (tiny 1.8 rem icon) whenever moonrise/moonset data was present, hiding the large phase emoji. The widget now always renders the phase emoji at `clamp(1.5rem, min(55cqh, 70cqw), 12rem)` filling the flex-grow area, with phase name, illumination, and moonrise/moonset times shown compactly below.
- **Hourly forecast stuck at old data**: `ForecastRefreshBackgroundService` was using `ValidUntil` (set 48 hours ahead) to decide whether to re-fetch, so hourly data fetched at 9 PM would not refresh until 9 PM two days later. Refresh decisions now use `FetchedAt` age: daily re-fetches every 3 hours, hourly every 30 minutes. `ValidUntil` is still set to 48 hours as a display-staleness guard and is not used for refresh scheduling.
- **Minimum widget height too tall / mobile squishes widgets more than desktop**: `computeCellHeight` now divides the available viewport height by `maxRows × 2`, halving the per-cell pixel height and the minimum resizable widget height. Mobile now uses the same viewport-height formula instead of the previous column-width ratio: `updateCellHeight` passes the desktop layout's row count as the reference on mobile so both platforms produce the same cell height relative to screen height — widgets look proportionally identical at any resolution. Initial cell height before layout loads reduced from 40 → 20 px and minimum floor from 10 → 5 px.
- **Mobile cell height 1/3 of desktop (landscape tablet)**: `updateCellHeight` on mobile was using `maxRowFromDefs(allDefs)` — the default row span from widget DB definitions — as the reference row count. The actual saved desktop layout is typically much more compact, making the mobile reference row count 3× larger and cell height 3× smaller. `desktopRefRow` is now computed at init from the saved desktop layout (falling back to `maxRowFromDefs` when no layout is saved) and used as the mobile reference, so landscape tablets and desktops produce proportionally identical layouts.
- **Open-Meteo forecast source auto-routed**: `ForecastRefreshBackgroundService` now recognises `api.open-meteo.com` in a source URL and routes to the `openmeteo` adapter automatically, consistent with the existing `api.weather.gov` → `nws` detection.

### ➕ Added
- **Moon phase widget shows moonrise and moonset**: when Station latitude/longitude are configured the `/api/weather/moon` endpoint now computes moonrise and moonset times using a simplified Jean Meeus algorithm (moon's mean ecliptic longitude/latitude → equatorial coordinates → hour-angle). Times are displayed in a table below the phase icon/name, matching the layout of the Sunrise/Sunset widget. Use `config.showMoonrise: false` to opt out; `config.format: "24h"` switches to 24-hour clock.

### 🛠️ Fixed
- **Daily (and hourly) forecast not populating after a failed fetch**: `ForecastRefreshBackgroundService` was caching empty `[]` results with the full 48-hour `ValidUntil`, preventing any retry until the cache expired. Empty fetch results are now skipped (not stored), so the next 15-minute tick re-attempts the fetch.
- **Minimum widget height too tall**: `computeCellHeight` fallback reduced from 80 → 40 px and minimum floor from 20 → 10 px, allowing widgets to be resized to a smaller minimum size.
- **Radar map panning still dragging the widget**: replaced the unreliable capture-phase `stopPropagation` approach with `pointerenter`/`pointerleave` listeners that call `frcastrGrid.update(gsItem, { noMove: true/false })` directly on the grid item — GridStack drag is disabled while the pointer is inside the Leaflet container and restored when it leaves.

### ➕ Added
- **AirNow AQI adapter**: new `IDataPullAdapter` with `provider: "airnow"` fetches current AQI from the [AirNow API](https://docs.airnowapi.org/). Create a Data Source with Type = AirQuality and Config `{"provider":"airnow","apiKey":"YOUR_KEY"}`. Reports the highest AQI value across all reported parameters as the `aqi.outdoor` channel. API key falls back to the global `AirNow.ApiKey` setting; lat/lon fall back to `Station.Latitude`/`Station.Longitude`.
- **Test button on every data source row**: each row in Admin → Data Sources now has a Test button that opens a result modal without requiring the edit modal first. Test support extended to Pull and AirQuality sources (runs the configured adapter and returns up to 5 sample readings) and Alerts sources (queries the NWS active alerts endpoint for the configured or station coordinates).

### 🛠️ Fixed
- **Logo disappears on publish/deploy**: `deploy.ps1` used `robocopy /MIR` which deleted the `uploads/` directory on the server (and with it the logo file) on every deploy. Added `/XD uploads` to the robocopy exclusion list so the uploads directory is preserved across deployments.
- **Daily forecast widget not showing data**: widget now filters NWS forecast periods to daytime entries only, avoiding nighttime-first periods that have no high-temperature value and render as `–`.
- **Forecast widgets overflow or scroll horizontally**: daily and hourly forecast widgets now measure their container width at render time, fit only as many periods as the available space allows, and distribute them evenly using `flex: 1 1 0` — no wrap, no scrollbar.
- **Moon phase emoji too small**: moon phase widget emoji now scales up to 55% of the container height (capped at 10 rem) instead of a fixed 5 rem maximum, filling the widget properly.
- **Radar widget: map drag moves the widget**: added a capture-phase `pointerdown` listener on the Leaflet container so drag gestures inside the map are never seen by GridStack.
- **Radar widget: zoom/pan not saved**: map `moveend`/`zoomend` events now debounce-write `lat`, `lon`, and `zoom` back to the widget config via `PATCH /api/dashboard/widgets/{id}/config` so position is restored on page reload.
- **Radar widget: ignores light/dark mode**: base tile layer now uses CartoDB Dark Matter in dark mode and OpenStreetMap in light mode; a `MutationObserver` on `#htmlRoot[data-bs-theme]` swaps the layer live when the theme toggles.
- **Radar widget: switched to RainViewer**: replaced NOAA MapServer tiles with [RainViewer](https://www.rainviewer.com/api/weather-maps-api.html). On render the widget fetches the latest available frame from the RainViewer public API and adds it as the radar overlay. A custom `tileUrl` in the widget config overrides this behaviour.
- **Widget minimum height too tall**: GridStack now initialises with `minH: 1` and each widget is added with `minH: 1`, allowing resize down to a single cell. Default height for widgets with no saved value reduced from 3 cells to 2.
- **NWS forecast source with URL returns 0 periods**: when a Forecast source had its URL field set to `https://api.weather.gov/points/{lat},{lon}` and no explicit `provider` in Config, the adapter router defaulted to `generic-json` instead of `nws`, causing the NWS GeoJSON points response to be deserialized as an empty `ForecastPeriod[]`. The router now detects `api.weather.gov` in the URL and routes to the `nws` adapter. The NWS adapter also now extracts lat/lon directly from a `/points/{lat},{lon}` URL as a final fallback when neither Config nor station settings supply coordinates.
- **NWS current conditions data pull adapter** (`provider: nws-current`): create a Pull data source with `{"latitude": "XX.XX", "longitude": "XX.XX"}` in Config to pull live outdoor conditions from the nearest NWS observation station. Writes channels: `temperature.outdoor`, `humidity.outdoor`, `dewpoint.outdoor`, `pressure` (hPa), `wind.speed` (km/h), `wind.direction` (°), `wind.gust` (km/h), `rainfall` (mm). Useful when no local sensors are installed.

### 🛠️ Fixed
- **Sources modal buttons unclickable**: `testResultRow` was placed outside `<div class="modal-body">` and a stray `</div>` pushed `<div class="modal-footer">` outside `<div class="modal-content">`. Bootstrap sets `pointer-events: none` on `.modal-dialog` and restores it only on `.modal-content`, so the Cancel, Test, and Save buttons were never receiving click events. Moved `testResultRow` inside the `row g-3` and removed the extra closing tag.
- **Copy/delete dashboard buttons did nothing**: `JSON.stringify(name)` produces double-quoted strings (e.g. `"Default"`) which were embedded inside double-quoted HTML `onclick="..."` attributes, breaking the attribute at the first inner quote so the handler was never registered. Attributes now use single quotes (`onclick='...'`) so the JSON value is valid inside them.
- **Logo disappears after app pool restart / deployment**: logo files were written to `wwwroot/uploads/` which is overwritten when `dotnet publish` deploys new binaries. Files are now stored in `uploads/` under `ContentRootPath` (outside the published `wwwroot`) and served by a dedicated `UseStaticFiles` call with a `PhysicalFileProvider`. Existing stored paths (`/uploads/logo.ext`) continue to work without any DB change.
- **Dashboard grid causes scrollbar instead of filling viewport**: `computeCellHeight` subtracted only the navbar height from `window.innerHeight` but did not account for the `pt-2` top padding on `#dashboardWrapper`. Now uses `wrapper.getBoundingClientRect().top` as the offset, which captures all spacing regardless of CSS changes.
- **Wind widget content overflows its horizontal borders**: the flex row containing the compass and text had no shrink constraint on the text side, so long speed values could push the row past the widget boundary. The text column now has `min-width:0; overflow:hidden` so it collapses rather than overflows.
- **Radar widget zoom level not applied after first render**: subsequent re-renders called `map.invalidateSize()` only (to handle container resize) and never re-applied the configured `lat`/`lon`/`zoom`. Now calls `map.setView([lat, lon], zoom)` after `invalidateSize()` on every render so config changes take effect immediately.
- **Dragging inside the radar map drags the widget**: GridStack had no `handle` option, making the entire widget item — including the embedded Leaflet map — a drag target. Added `handle: '.widget-titlebar'` so only the title bar initiates widget drag; Leaflet pan gestures now work independently.
- **Navbar logo upload**: upload a PNG/JPG/GIF/SVG/WebP logo in Settings → Branding; the logo replaces the app name text in the navbar. Endpoint: `POST /api/admin/branding/logo`, `DELETE /api/admin/branding/logo`.
- **Full screen button**: ⛶ button in the navbar (dashboard pages only) toggles browser full screen mode.
- **Remember last dashboard**: the last viewed dashboard is stored in `localStorage` so revisiting `/` restores it automatically.
- **Delete dashboard button**: non-default dashboards now show a × delete button in the dashboard dropdown menu.
- **Widget edit button (✏)**: muted pencil button in every widget title bar (admin only) opens a JSON config editor; saves via `PATCH /api/dashboard/widgets/{id}/config`.
- **Widget delete button (✕)**: muted × button in every widget title bar (admin only) replaces the old edit-mode overlay remove button; always visible, un-mutes on hover.
- `Auth.SessionTimeoutHours` setting (0 = 30-day sliding default): configurable in Settings → Auth. Requires app restart to take effect.
- `Branding.Logo` setting seeded automatically.
- **Copy dashboard**: duplicate any dashboard via the dashboard dropdown menu (copy icon button); the new dashboard clones all widget definitions and both desktop/mobile layouts. Endpoint: `POST /api/dashboard/copy?from=Name&to=NewName`.
- **Hourly Forecast widget (type 18)**: new widget type showing hourly forecast periods in a horizontal scrollable strip; hours, condition icon, temperature, and precipitation chance; respects global temperature unit; configurable period count (default 12).
- **NWS hourly forecast**: NwsAdapter now implements `IHourlyForecastAdapter` and fetches the hourly forecast URL from the NWS `/points` response (`properties.forecastHourly`). Daily and hourly results are cached separately (`IsHourly` column added to `ForecastCache`).
- **Radar MapServer data source type** (`DataSourceType.RadarMapServer`): configure a NOAA ArcGIS MapServer URL (e.g. `https://mapservices.weather.noaa.gov/eventdriven/rest/services/radar/radar_base_reflectivity/MapServer`) as a data source; no polling required — tiles are fetched live by the widget.
- **Data source test button**: Test button in the Admin → Data Sources edit modal for Forecast, MQTT, and Radar MapServer sources. Forecast: runs the adapter and returns the first three periods. MQTT: connects, subscribes, and collects up to five messages within 10 seconds. Radar MapServer: requests `{url}?f=json` and validates the ArcGIS service descriptor. Endpoint: `POST /api/admin/datasources/{id}/test`.
- **Widget channel picker (Simple mode)**: Add and Edit Widget modals now have a Simple/JSON toggle. Simple mode shows type-specific form fields — channel dropdown (populated from live readings via `GET /api/admin/channels`) for sensor widgets, speed/direction/gust channel dropdowns for the Wind widget, period count for forecast widgets, and tile URL / lat / lon / zoom / opacity fields for the Radar widget. JSON mode preserves the raw config textarea for advanced users.

### 🛠️ Fixed
- Suppressed false-positive `PendingModelChangesWarning` thrown by EF Core 10.0.9 on startup when the model and migrations are in sync; app was crashing before serving any requests.

### ⚙️ Changed
- **Dashboard layout is now global**: layout changes (drag/resize) apply to all viewers of a dashboard, not just the user who made the change. Anonymous users immediately see the same layout.
- **Dashboard fills the browser window**: cell height is computed dynamically from viewport height minus navbar height so all widgets fill the screen without a scrollbar; recalculates on window resize.
- **Mobile widget ratio**: mobile cell height is computed proportional to column width to preserve the same widget aspect ratio as on desktop.
- **Widget units now follow global settings**: Wind, Pressure, Pressure Trend, Rainfall, and Dew Point widgets default to the global `Display.WindUnit`, `Display.PressureUnit`, and `Display.RainUnit` settings; per-widget `config.unit` / `config.speedUnit` still override the global value.
- **Weather animation scales with widget size**: sun disc, cloud shapes, rain drops, and snowflakes use `cqmin`-based sizing so they grow with larger widgets; rain/snow animation fall distance scales to widget height.
- **Wind compass scales with widget height**: compass diameter adjusts proportionally to available widget space (80 px cap removed).
- **Moon phase scales with widget height**: moon glyph uses `clamp(1.5rem, 15cqh, 5rem)` instead of a fixed `3rem`.
- **"Forecast" widget renamed to "Daily Forecast"**: label updated throughout (widget type dropdown, Widgets admin page, type names map).
- **Daily Forecast period count**: widget edit modal now exposes a "Number of periods" input (1–14) for Daily Forecast and Hourly Forecast widgets; stored as `config.periods`.
- **Radar widget (type 17) uses Leaflet**: replaced static image renderer with a Leaflet.js map; adds an OpenStreetMap base layer and a NOAA radar tile overlay at configurable opacity, latitude, longitude, and zoom. Config keys: `tileUrl`, `lat`, `lon`, `zoom`, `opacity`.
- **Leaflet.js 1.9.4** added to global layout (`_Layout.cshtml`) for the Radar widget.
- **Navbar logo is always displayed beside the app name**: previously only one or the other was shown; both are now rendered together when a logo is configured.

### 🛠️ Fixed
- **Forecast widgets showed no data** after the `AddForecastCacheIsHourly` migration was added: `Program.cs` now calls `Database.Migrate()` at startup so pending migrations are applied automatically when the app pool restarts, without requiring a separate `dotnet ef database update` step.
- Creating or editing a data source returned a 400 error (`dto field is required` / `$.type cannot be converted`) because the ASP.NET Core controller JSON pipeline lacked `JsonStringEnumConverter`. String enum values (e.g. `"Forecast"`) are now accepted for all `[FromBody]` parameters.
- Edit modals on Admin → Data Sources, Widgets, and Webhooks pages showed the wrong Type/Operator value because the Razor-embedded `data-*` JSON serialized enums as integers. All three pages now use `JsonStringEnumConverter` when embedding entity JSON.
- Dew point in Humidity Outdoor and Humidity Indoor widgets was always displayed in °C regardless of the global temperature unit setting.

### 🔒 Security
- **Login sessions now persist app restarts**: data protection keys are persisted to `data-protection-keys/` on disk (via `PersistKeysToFileSystem`). Previously, keys were in-memory and all auth cookies were invalidated on every restart.

- Multiple named dashboards: widgets belong to a named dashboard; navigate between dashboards with the `?dash=<name>` query parameter. Layouts are persisted per (user, dashboard name) pair. The admin Widgets page exposes a Dashboard field on every widget.
- Data sources now have a dedicated **URL** field. Enter the endpoint URL directly in the admin UI instead of embedding it in the Config JSON blob.
- Forecast sources with a URL automatically route to the `generic-json` adapter (returns a `ForecastPeriod[]` array) without requiring `"provider": "generic-json"` in Config.
- Pull sources with a URL automatically route to the `generic` HTTP adapter; channel mapping can still be supplied via Config JSON.
- DataSink (generic HTTP sink) sources use `DataSource.Url` over any `url` key in Config JSON.
- All generic HTTP adapters (`GenericHttpAdapter`, `GenericJsonForecastAdapter`, `GenericHttpSinkAdapter`) prefer `DataSource.Url` and fall back to the config `url` property for backwards compatibility with existing sources.

## [0.1.1] — 2026-06-21

### 🛠️ Fixed
- Dashboard widgets displayed raw HTML text instead of rendered content: `grid.addWidget` no longer relies on GridStack's `content` option (which was treating the string as text); the shell HTML is now injected directly into `.grid-stack-item-content` after the item is created.
- `GET /api/dashboard/widgets` now returns an explicit projection with `type` cast to `int`, ensuring the JSON value is always a number regardless of the JSON serializer's enum-handling configuration.
- Added `.config/dotnet-tools.json` manifest so `dotnet tool restore` in `deploy.ps1` succeeds instead of failing with "Cannot find a manifest file".

## [0.1.0] — 2026-06-21

### ➕ Added
- Initial release: complete weather station web application
- Three-project layered architecture: `frcastr.Core`, `frcastr.Infrastructure`, `frcastr.Web`
- ASP.NET Core 10 + EF Core 10 + MSSQL with automated migrations
- ASP.NET Core Identity with custom RBAC (`Permission` entity, resource/action matrix)
- Six-step setup wizard (Database, Admin, Station, Email, Branding, Review)
- Push ingest API (`POST /api/ingest`, `POST /api/ingest/batch`) with SHA-256 API key auth and rate limiting
- Tiered data storage: raw readings → hourly aggregates → daily aggregates → all-time channel records
- Automatic aggregation background services (hourly + daily) with configurable retention
- GridStack v12 dashboard (12-column desktop, 2-column mobile) with 18 widget types
- Live data poll loop (default 30 s) with stale-channel detection and `⚠ stale` badges
- Calculated virtual channels: feels-like, wind chill, heat index, dew point
- Weather animations (CSS-only): sun, cloud, rain, lightning, snow
- Chart.js sparklines for pressure trend widget with gap detection
- Dark/light/auto theme with `prefers-color-scheme` and localStorage persistence
- Dashboard layout persistence (server for authenticated users, localStorage for anonymous)
- Kiosk mode: hides nav, disables drag/resize, auto-refreshes every hour
- Forecast data: NWS (free), OpenWeatherMap (API key), weatherapi.com (API key), generic JSON proxy
- NWS severe weather alerts with severity color-coding and email notification
- Sunrise/sunset and moon phase calculators (pure math, no API)
- Air quality via OpenWeatherMap Air Pollution API or push ingest
- MQTT data source support (MQTTnet, configurable topic→channel mapping, calibration offsets)
- Outbound data upload to Weather Underground, PWSWeather, or custom HTTP endpoint
- Generic HTTP pull adapter (JSON path mapping) and generic JSON forecast proxy adapter
- Webhook threshold alerts with cooldown and optional email notification
- Email alerts: sensor offline, severe weather, digest, webhook trigger
- Admin panel: data sources (with API key rotation), widgets, users, roles, webhooks, audit log
- Settings page with nine accordion sections
- History page: period summary, all-time records, CSV export
- OpenAPI + Scalar UI (admin-only in production)
- Health check endpoint (`/health`)
- PWA manifest with SVG icons
- IIS deploy script (`deploy.ps1`) with migration, robocopy, and app pool management
