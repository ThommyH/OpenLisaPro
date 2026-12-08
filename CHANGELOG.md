# Changelog

Notable changes to OpenLisaPro are recorded here. Dates use the release day.

## [1.0.1] - 2026-12-08

### Added

- Add dashboard controls to jog the LED panel motor by a selected distance and display its current position.

## [1.0.0] - 2026-12-08

### Changed

- Add compatibility with Lisa Pro firmware 1.3.5 phase settings, including flat stage targets and the required global `profi_mode` and `fan_circ` fields on writes.
- Seed local fan, VPD, and LED controls from the new firmware fields.
- Start the 1.0 major release series.

## [0.1.77] - 2026-12-07

### Changed

- Increase the soft temperature fan boost every 30 seconds by up to 10 points and ramp faster while the soft temperature limit is active.

## [0.1.76] - 2026-11-19

### Changed

- Tighten the outside-dew-point VPD reachability tolerance from 0.10 to 0.05 kPa.

## [0.1.75] - 2026-11-18

### Changed

- Expand the VPD stage guide with additional research and industry references, including the narrower reported vegetative band and a clear distinction between air VPD and leaf VPD.

## [0.1.74] - 2026-11-18

### Added

- Add a clickable inside VPD guide with stage-based recommended ranges, a scaled chart, and a table that highlights the current grow stage.

## [0.1.73] - 2026-11-18

### Fixed

- Use outdoor dew point at indoor temperature to decide whether ventilation can move VPD toward target, instead of a fixed mixed-air step that understated the drying effect observed in live data.

## [0.1.72] - 2026-11-18

### Fixed

- Update the soft temperature control explanation to match its five-minute fan adjustment cadence.

## [0.1.71] - 2026-11-18

### Fixed

- Scale soft temperature exhaust boost with temperature excess and adjust it in 5-point steps every five minutes.

## [0.1.70] - 2026-11-18

### Added

- Add per stage and per mode circulation fan minimum and maximum controls.

## [0.1.69] - 2026-11-18

### Fixed

- Derive the dashboard day/night period from the active phase schedule when the local controller is stopped, instead of using its stale mode snapshot.

## [0.1.68] - 2026-11-18

### Fixed

- Avoid labeling near-boundary VPD targets outside-air limited when they are within 0.10 kPa of the estimated ventilation limit.
- Let beneficial VPD control use the configured stage fan range instead of stopping at a 10-point boost above the minimum.

## [0.1.67] - 2026-11-18

### Fixed

- Continue increasing exhaust when the outside-dew-point-limited VPD target can still be approached with more ventilation, instead of backing off solely because the configured target is unreachable.

## [0.1.66] - 2026-11-17

### Changed

- Add hysteresis to soft temperature fan control and ignore small temperature changes so the fan does not hunt around the threshold.

## [0.1.65] - 2026-11-17

### Fixed

- Keep PID fan control active during silent mode by writing the live exhaust min/max command through the silent settings API.

## [0.1.64] - 2026-11-17

### Fixed

- Preserve the growbox's configured exhaust fan bounds when enabling silent mode so the device applies its silent limits directly.

## [0.1.63] - 2026-11-17

### Fixed

- Apply the configured Day silent LED level on Lisa Pro firmware without a separate Day silent phase setting, then restore the regular Day level when silent mode ends.

## [0.1.62] - 2026-11-16

### Changed

- Estimate DLI below 200 mm by fitting a power curve to the established PPFD measurements at 200, 300, and 400 mm.

## [0.1.61] - 2026-10-29

### Changed

- Group Day with Day silent and Night with Night silent in stage controls. Default silent fan limits to 10–25% and set Day silent LED to half the Day level.

## [0.1.60] - 2026-10-29

### Changed

- Give each soft-temperature exhaust setting five minutes to affect temperature before adjusting the boost, and continue toward the configured boost cap when temperature stays flat or rises.

## [0.1.59] - 2026-10-27

### Added

- Add the OLP logo to the dashboard, browser icon, and English and German project pages.

## [0.1.58] - 2026-10-27

### Changed

- Clarify in English and German that Maximum fan boost adds percentage points to the current fan request, with examples.

## [0.1.57] - 2026-10-27

### Changed

- Treat the per-stage maximum soft-temperature fan boost as an absolute percentage-point cap, with the global temperature weight controlling its growth rate.

## [0.1.56] - 2026-10-27

### Changed

- Estimate the VPD effect of outdoor air exchange using mixed-air temperature and moisture, and limit VPD-driven fan increases to a quiet 10 percentage points above the configured minimum.

## [0.1.55] - 2026-10-27

### Changed

- Make the DLI reading's click-through to the recommendations guide more obvious.

## [0.1.54] - 2026-10-27

### Added

- Add an accessible DLI recommendations guide with weekly stage targets, approximate plant-age ranges, a chart, and a highlighted recommendation for the active stage and grow day.

## [0.1.53] - 2026-10-27

### Changed

- Move the VPD target into the compact controller status row.

## [0.1.52] - 2026-10-27

### Changed

- Render the DLI unit in white for better contrast in the dashboard readings.

## [0.1.51] - 2026-10-27

### Changed

- Add an approximate DLI dashboard reading based on ToF distance, LED output, and the active stage's light schedule; size its unit to fit beside the value.
- Use smaller type for the DLI unit so it fits beside the reading.

## [0.1.50] - 2026-10-27

### Added

- Estimate daily light integral from FluxShield Habibi 150 Enhanced PPFD data, ToF distance, LED setting, and the active phase's light schedule.

## [0.1.49] - 2026-10-27

### Fixed

- Sync replica history before sending its heartbeat to the primary.

## [0.1.48] - 2026-10-27

### Added

- Show the device's ToF distance metric on the dashboard, with a German translation.

## [0.1.47] - 2026-10-26

### Changed

- Compress telemetry JSON values when compression makes them smaller, and omit the unused measurement settings index in new databases.

## [0.1.46] - 2026-10-26

### Changed

- Explain that preparing large compressed exports can take a moment.

### Fixed

- Set ZIP entry timestamps to the time the export is generated instead of the ZIP format's default date.

## [0.1.45] - 2026-10-26

### Changed

- Package JSON Lines and CSV data exports in ZIP archives, spooling large archives to disk to limit memory use.

## [0.1.44] - 2026-10-26

### Fixed

- Prevent export failures by negotiating gzip only when requested and using an incremental gzip stream.

## [0.1.43] - 2026-10-26

### Fixed

- Keep gzip compression on export transfers while saving normal JSON Lines and CSV files that open without manual decompression.

## [0.1.42] - 2026-10-26

### Changed

- Download measurement exports as gzip-compressed JSON Lines and CSV files.
- Mark legacy chart-only measurements in exports and preserve that marker during replication.
- Fall back to available controller or chart values when device metrics are null.

## [0.1.41] - 2026-10-26

### Changed

- Translate the day/night indicator caption and values into German.

## [0.1.40] - 2026-10-26

### Fixed

- Use the controller's stable Day/Night mode for the dashboard indicator, avoiding flicker when LED output is 0%.

## [0.1.39] - 2026-10-26

### Changed

- Show the active day/night period in a larger, separate dashboard field.

### Fixed

- Keep the schedule-based day/night indicator stable when the device briefly reports its LED as off at 0% output.

## [0.1.38] - 2026-10-24

### Fixed

- Keep a reachable primary in replica mode when a history backfill or heartbeat request times out.

## [0.1.37] - 2026-10-24

### Changed

- Keep event history replication compatible with 0.1.35 primaries by backfilling their paginated SQLite measurement and flow-event APIs.

## [0.1.36] - 2026-10-24

### Added

- Replicate measurements, flow events, and their settings snapshots from the primary into the replica's SQLite database.
- Resume event history synchronization from persisted cursors and avoid duplicate records when a batch is retried.

## [0.1.35] - 2026-10-24

### Added

- Store controller measurements, full device status, controller state, settings snapshots, and flow events in SQLite without automatic expiry.
- Expose full-history JSON Lines and CSV exports.

### Changed

- Keep the interactive chart focused on the latest 48 hours while retaining the full dataset in the SQLite database.

## [0.1.34] - 2026-10-24

### Added

- Add an English/German UI language switch with persistent selection and localized dashboard text, charts, and dates.

## [0.1.33] - 2026-10-24

### Changed

- Make LED, fan limit, and VPD target values directly editable from their displayed values.

## [0.1.32] - 2026-10-24

### Changed

- Show each HA node's IP in the status banner and link to the other node's UI.
- Keep the primary's config authoritative on every replica sync and reapply it to the growbox after failback.
- Add failback regression coverage for replica setting changes and subsequent config drift.

## [0.1.31] - 2026-10-24

### Changed

- Reduce the master/replica status banner and place it beside the version check in the header.

## [0.1.30] - 2026-10-24

### Added

- Add primary and replica high availability with five-second configuration sync, health checks, and controller failover.
- Show master and replica status and make replica settings read-only.
- Add tests for HA config sync, read-only enforcement, and promotion and demotion.

## [0.1.29] - 2026-10-11

### Added

- Add a complete manual mode with direct fan and LED percentages that bypass PID, VPD, and temperature controls.
- Show one decimal place for fractional temperature and humidity readings.
- Refresh desktop and mobile dashboard screenshots.

## [0.1.28] - 2026-10-11

### Changed

- Compare the running package release version with GitHub version tags instead of comparing an embedded source commit with the latest `main` commit.
- Embed the package release version in Docker images as `APP_VERSION`.

## [0.1.27] - 2026-10-11

### Changed

- Start soft-temperature fan boosts at 5 percentage points and add 10 points each minute while temperature is flat or rising; back off only after a measurable temperature decrease.
- Explain the soft-temperature boost behavior on hover in the stage controls.
- Expand controller tests for rising, flat, falling, and capped temperature responses.

## [0.1.26] - 2026-10-11

### Fixed

- Keep a small soft-temperature fan correction while still above the configured soft maximum, retry the initial boost when the maximum or boost cap changes, and keep the flowchart branch in sync with the active threshold.
- Add integration coverage for saved settings reaching the device and changes propagating through fan calculations when settings are changed and restored.
- Persist per-stage light schedules so periodic device reconciliation can restore them after external changes.

## [0.1.25] - 2026-10-11

### Changed

- Default the per-stage maximum soft temperature fan boost to 20 percentage points.

## [0.1.24] - 2026-10-11

### Changed

- Reconcile saved OpenLisaPro phase settings to Lisa Pro once per minute, restoring configured values if they change on the device while preserving the active PID fan command.

## [0.1.23] - 2026-10-11

### Changed

- Scale the fan and VPD chart height with the available window space.

## [0.1.22] - 2026-10-11

### Changed

- Reapply saved fan limits, VPD targets, LED levels, and light schedules to matching Lisa Pro phase settings at startup and when saved.
- Record soft temperature boost increases and backoffs, including the adjustment before and after each change.

## [0.1.21] - 2026-10-11

### Added

- Configure a maximum soft-temperature fan boost for each stage.

## [0.1.20] - 2026-10-11

### Changed

- Ramp soft temperature fan boost from a small initial correction, increasing only while temperature rises and backing off when it is flat or falling.

## [0.1.19] - 2026-10-11

### Fixed

- Reapply saved LED percentages to the growbox at controller startup, preventing device defaults from overriding lower configured limits after a restart.

## [0.1.18] - 2026-10-11

### Added

- Persist controller flow changes and browse them 20 entries per page.
- Show the fan target before and after a change, the percentage-point difference, the temperature boost, and the current command when available.

### Changed

- Move README documentation links near the top and split setup, control, development, and Python client guidance into dedicated docs.
- Restore the configured LED percentage on startup when it changed while a temporary temperature override was active.

## [0.1.17] - 2026-10-11

### Changed

- Show the weekday and date with each controller flow change.
- Open the fan and VPD chart to a compact 48-hour view with smaller labels and controls.
