# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.5.0] - 2026-12-23

### Added
- Heat-aware soak target (`sensor.amber_heat_aware_soak_target_soc`), shown beside the standard target. It uses Solcast's main forecast up to a daily cap, whole-house load adjusted for the forecast maximum temperature, and the load still to come overnight. The engine only uses it when `input_boolean.amber_soak_heat_aware_enabled` is on (off by default), and goes back to the standard target if an input is missing
- `input_number.amber_soak_heat_load_rate`, `input_number.amber_soak_heat_threshold` and `input_number.amber_soak_solar_cap` to tune it. They need setting once after installing (1.5 kWh/°C and 30°C suggested, and your best recent clear day for the cap)
- `sensor.amber_soak_load_history`: the last 14 days of whole-house day and night energy with the forecast maximum temperature
- `method` and `heat_aware_status` attributes on `sensor.amber_solar_soak_target_soc`
- New optional prerequisites: `weather.forecast_home` and `sensor.alphaess_total_house_load`
- `input_number.amber_soak_min_dwell`: minimum time (minutes) the solar soak pre-export window holds on or off before it may switch again
- Pre-export window diagnostics on `sensor.amber_negative_export_forecast_12h` (`clearing_price`, `needed_min`, `qualifying_min`, `selected_intervals`, `cutoff`, `time_pressure`, `eligible`, `dwell_remaining_s`), shown in the debug dashboard's Solar Soak Inspector and the solar soak card
- `soak_clearing_price` and `neg_feed_in_block` in the engine event and `sensor.amber_engine_decision` inputs
- `amber_dispatch_reset_check` automation: 30 seconds after a dispatch ends it reads `sensor.alphaess_dispatch_start` and sends a second reset only if the inverter is still dispatching. New prerequisite entity: `sensor.alphaess_dispatch_start`
- Overview: Amber's forecast on the price chart (last 8 hours, next 16 hours), a warning when Amber prices are unavailable, a note while exports are blocked by a negative feed-in price, and the time of the last engine run
- Debug dashboard: dispatch state read back from the inverter, export limit and PV switch changes in the activity log, and all rule settings beside the simulator recipes
- `input_number.amber_negative_feed_in_min_soc`: exports are only blocked for a negative feed-in price at or above this battery SOC, released below it by the SOC hysteresis. It starts at 0 (any SOC); set it to 85 after installing
- `daylight` in the engine event and `sensor.amber_engine_decision` inputs, and a sunrise/sunset trigger on the engine
- `icon` on each rule in `sensor.amber_engine_decision`, so the dashboards no longer keep their own copies of the markers

### Changed
- Solar soak sells in the highest-priced intervals before the cutoff instead of one contiguous best-average window, which could run past an evening tariff step (e.g. a 21:00 drop below the minimum price) and stop well short of the target. It enters at the clearing price, exits below clearing − price hysteresis, and holds each state for the minimum dwell. The sensor is now trigger-based (same entity ID)
- Negative import only starts while the battery is below 98% SOC and ends once it is full, so it no longer alternates with curtailment (and toggles PV) when the battery is already full
- The grid export limit is also set to 0 during negative import and in daylight while feed-in is negative and SOC is at or above the new minimum (held until feed-in reaches the price hysteresis), not only while curtailed
- Curtailment only runs in daylight. It no longer starts after dark, and it ends at sunset
- Notifications are only sent when the inverter's mode, PV switch or curtailment changes (plus inverter offline/reconnect and the master switch), not for transitions such as Export Tier 1 → Solar Soak
- Fewer Modbus writes: returning to Normal sends one reset instead of two identical ones, and the export limit is no longer changed for a negative feed-in price after sunset
- Fewer engine runs: the 12-hour forecast sensors only trigger the engine while a predictive hold is on. They now update when Amber does (and every 15 minutes) instead of every minute, and are unavailable rather than 0c when there is no forecast
- The pre-export window sensor's once-a-minute update is skipped while solar soak is off or done for the day
- Engine rewritten with one lookup table each for status texts and inverter modes and one loop for the tiers. Thresholds, priorities and hysteresis are unchanged. The event payload now groups rule results under `active` and `entry`, and the `*_raw` variables are now `*_entry`
- The daily solar soak reset runs at 16:05:05 instead of 16:00, after the new target is calculated, so a new cycle never starts on the previous day's target
- The engine keeps its last 20 traces instead of 5
- Overview prices use orange for import and blue for feed-in, which stay distinct for colour-blind readers. Rule tiles use the same colours, with export rules on the left and import rules on the right
- The dashboard power flow card uses the card's current option names (`base_decimals`, `kilo_decimals`)
- The debug activity log no longer lists every engine run, only what changed
- The package uses current automation syntax and needs Home Assistant 2024.12 or later

### Fixed
- A missing Amber price was read as 0c, which could start grid charging or stop curtailment. Rules that need a missing price now don't run, and an export block that is already on is kept
- The export limit could stay at 0 after the master switch was turned off
- Prices are rounded to 0.01c, so a price of exactly 7c now meets a 7c threshold
- False ⚠️ on Negative Import in the priority walk-through while the inverter was offline
- Simulator recipes named settings that had been renamed, and the curtailment recipe asked for a value above the setting's maximum
- Dashboard power flow card read battery charging as discharging (`invert_state: true` on `sensor.alphaess_power_battery`, which is already negative when charging), so the home figure showed grid import plus charge power instead of the real house load

## [1.4.0] - 2026-10-22

### Added
- `sensor.amber_engine_decision`: the engine fires an `amber_engine_evaluated` event on every run, and this trigger-based sensor stores the decision, its inputs, the inverter targets and a per-rule classification (🟢 active, 🟡 held only by exit hysteresis, 🔵 met but outranked, 🟠 blocked by a hold or guard, ⚪ not met, ⚫ off). Each rule includes the conditions it checked with actual, entry and exit values, a plain-English summary, and a `sync` self-check against the engine's booleans
- Entry-only `neg_import_raw` and `curtailment_raw` engine variables (diagnostic only), so hysteresis-held negative import and curtailment can be identified
- `sensor.amber_solar_soak_target_soc` attributes recording the Solcast, weight, load, capacity and headroom values at the time the target was calculated
- Debug dashboard health checks: stale decision, inputs changed without a re-evaluation, status helper mismatch, and an inverter helper table comparing the engine's targets with actual helper states
- Added LocalOnly/ to .gitignore to exclude site-specific deployment files
- Added inverter connectivity failsafe (`binary_sensor.alphaess_inverter_connected`) and dashboard offline alerts
- Standardised automation IDs and aliases (`amber_energy_dispatch_optimization_tiered`, `amber_solar_soak_daily_cycle_manager`, `amber_house_load_tariff_switch`)
- Added missing automation triggers for `sensor.amber_min_import_forecast_12h` and `input_number.amber_inverter_power`
- Added comprehensive prerequisite entities to documentation and `USER CONFIGURATION` header
- Added Home Assistant startup triggers to `amber_house_load_tariff_switch` and `amber_solar_soak_daily_cycle_manager` with connectivity-guarded state reconciliation
- Added PV switch helper, grid feed-in limit, battery full flag, and daytime load sensors to debug dashboard telemetry and manual overrides

### Changed
- Debug dashboard rebuilt as a sections view that reads `sensor.amber_engine_decision`: decision and reason, priority walk-through table, and an expandable per-rule condition breakdown. The roughly 150 lines of duplicated decision Jinja are removed
- Solar soak inspector now shows the frozen calculation the engine uses, plus a note when a live recalculation would give a different target
- Main dashboard reorganised into Overview (status with reason, rule toggles as tiles, power flow, prices), Rules (each rule's live verdict next to its toggle and thresholds) and Tuning (soak model, hysteresis, safeguards, manual control) sections views; removed the controls that were duplicated across views and corrected rule wording to "at or above / at or below"
- Manual inverter controls warn when the master switch is on, and the debug reset buttons ask for confirmation
- Overview fits one desktop screen in four columns: status and rule toggles; power flow, prices and a 24-hour history of engine status against SOC and soak target; battery and forecast tiles with trend graphs; and key thresholds with +/- controls
- Scoped predictive export and import holds so they only activate when corresponding tier thresholds are met, preventing false hold statuses and unblocking opposite-direction dispatches
- Updated `sensor.amber_solcast_10_forecast` to prioritise full-day forecasts before 16:00 and converted 30-minute kW detailed forecasts to kWh (0.5 factor)
- Resiliently scaled `sensor.amber_average_daytime_house_load` divisor against overnight statistics coverage drops
- Synchronised debug dashboard decision tree and headroom mathematical inspector with backend package logic
- Aligned `active_action` decision priority to evaluate inverter connectivity ahead of automation enablement
- Synchronised debug dashboard Priority Evaluation Hierarchy numbering with engine decision tree
- Updated forecast sensor windows and dashboard labels from 1–12h to the next 12 hours
- Merged the negative import, export/solar soak and import dispatch branches into one forced-dispatch branch driven by a `target_mode` variable, and hoisted the PV switch and grid feed-in limit writes into a single shared step
- Dispatch rewrites now key off the required inverter mode rather than the status text, so transitions between states sharing a mode (e.g. Export Tier 1 → Solar Soak) no longer resend the dispatch
- Mode changes while a dispatch is active skip the duration toggle, since the AlphaESS integration already re-dispatches on mode change
- Keep-alive refresh threshold raised from 45 to 50 minutes; the under-5-minutes-remaining timer trigger still guarantees a refresh before expiry
- Curtailment now requires a full battery only to enter; once curtailed it holds until feed-in recovers past the price hysteresis, stopping curtail/idle cycling when the battery-full flag flickers
- Predictive export and import holds now also require the forecast extreme to beat the live price by more than the price hysteresis, so a spike or drop already in progress is no longer held back
- Pre-parsed the Amber feed-in forecast once in `sensor.amber_negative_export_forecast_12h`, replacing about 5,600 nested `as_datetime()` calls per render with timestamp comparisons
- Removed redundant `enabled`/`inverter_online` and SOC guard checks from per-rule variables and the export branch; `active_action` already enforces them
- Debug dashboard: added dispatch timer and automation last-triggered rows, and replaced the unused Solcast remaining-today row with the today/tomorrow sensors the engine reads

### Fixed
- Debug dashboard could show a decision the engine had not made: it re-ran its own copy of the decision logic on every render (with drift such as an extra SOC guard check on export tiers and extra gates on curtailment and holds), and recalculated the soak target from live forecasts instead of the frozen value
- Stopped the return-to-normal and curtailment branches from pressing the full dispatch reset (a Modbus block write) on every run: the dispatch mode helper is now set back to Normal Mode (5) after a reset, so the mode check no longer passes forever
- Stopped the engine cancelling itself mid-run when it turns off its own dispatch: the status is written before hardware steps, and the `dispatch_off` trigger only re-arms during an active dispatch state
- Fixed `sensor.amber_negative_export_forecast_12h` comparing against repeated `now()` calls, which never matched: the live price was ignored and the sensor flipped on/off at each 5-minute price boundary
- Fixed notification titles for `holding_import` ("Amber Import Initiated!") and `holding_soc_guard` ("Predictive Hold Active")
- Prevented erroneous grid force-charging and dispatches when inverter is offline or Modbus is disconnected
- Suppressed Modbus writes and spurious normalisation resets while inverter is unavailable
- Debounced price and forecast triggers to collapse rapid 5-minute Amber update bursts into a single execution
- Eliminated redundant Modbus writes and dispatch re-triggers during solar curtailment and steady-state operation
- Added inverter dispatch cancellation and reset to Normal Mode (5) upon entering solar curtailment
- Corrected manual trigger button entity IDs in debug dashboard to target active dispatch automation
- Replaced non-existent `switch.pv_switch` with `input_boolean.alphaess_helper_dispatch_pv_switch`
- Fixed solar soak off-by-one discharging past target SOC and decoupled completion latching from `choose: default:`
- Restricted solar soak dynamic negative price search to morning solar hours (06:00 to 10:30 AM) to prevent overnight misfires
- Fixed missed hardware resets in `default:` when recovering from inverter communication outages
- Fixed import tiers hanging in Mode 6 at 98% SOC by adding `soc < 98` directly to import tier variable definitions
- Corrected forecast sensor unit labels `($/kWh)` to `(c/kWh)` in debug dashboard live telemetry
- Fixed 60-minute forecast exclusion gap in `sensor.amber_max_export_forecast_12h` and `sensor.amber_min_import_forecast_12h`
- Fixed keep-alive rate limiter after 45 minutes by tracking combined dispatch boolean and duration helper timestamps
- Fixed two-tick bounce and state oscillation in predictive holds by using unbuffered entry checks and hold-blocking export/import flags
- Fixed candidate start window evaluation in `sensor.amber_negative_export_forecast_12h` by including live interval and lead time
- Fixed evening cycle manager rechecks and trigger timing race condition with target SOC sensor
- Fixed attempted Modbus writes when disabling automation while inverter is offline
- Fixed Solar Soak completion latch loss during brief inverter communication interruptions

## [1.3.2-pre.1] - 2026-10-12

### Added
- Feature: Added configurable negative import logic to automatically disable PV (`input_boolean.alphaess_helper_dispatch_pv_switch`) and command inverter to Mode 7 (Maximise Consumption) when import prices drop below a user-defined threshold

### Fixed
- Fixed case-sensitive battery-full check in curtailment logic to accept 'true', 'True', and 'on'
- Fixed race condition at 16:00:00 by moving Target SOC calculation trigger to 16:05:00, allowing Solcast template sensor to transition to tomorrow's forecast
- Hardened Solar Soak completion condition to require reaching target SOC without positive hysteresis buffer (`soc <= soak_target_soc` instead of `+ soc_hysteresis`)
- Added automatic recovery of `amber_solar_soak_completed_today` at midnight, 06:00, and on Target SOC changes when surplus battery capacity remains before 10:30 cutoff
- Added start deadband hysteresis (`soc >= soak_target_soc + soc_hysteresis`) to prevent micro-cycling on negligible battery surpluses
- Corrected automation entity ID for activity logbook in debug dashboard
- Fixed `amber_average_daytime_house_load` calculation dividing by a hardcoded 7 days by using `age_coverage_ratio` to properly scale the 7-day average when history is missing or truncated
- Removed redundant `- soc_hysteresis` logic in `soak_exp_active` that falsely implied pre-exporting could dip below `target_soc`

## [1.3.1-pre.1] - 2026-10-05

### Changed
- Converted all price values in dashboards and configuration from dollars to cents for improved readability
- Adjusted solar pre-export timing to allow pre-exporting prior to midnight by referencing tomorrow's Solcast forecast after 16:00

### Fixed
- Fixed predictive export hold falsely triggering by reverting the max export forecast horizon from 24h back to 12h
- Removed fundamentally flawed `tier_export_forecasted` logic which was falsely triggering "Spike Forecasted" holds when standard export tiers were forecasted
- Fixed rapid toggling of solar pre-export by adding price hysteresis to the latching logic
- Fixed negative price curtailment reliability by adding direct Modbus grid export limiting via `input_number.alphaess_helper_max_feed_to_grid` alongside the battery-full gate (`sensor.alphaess_battery_full`)

## [1.3.0] - 2026-09-09

### Added
- **Surplus-Driven Solar Soak**: Pre-export now triggers based directly on Solcast surplus forecast, ensuring battery headroom is prepared even before Amber explicitly predicts negative prices.
- **24-Hour Forecast Horizon**: Expanded forecast search horizon across solar soak and max export templates from 12h to 24h, making afternoon negative tariffs and price spikes visible overnight.
- **Session Latching (Anti-Flapping)**: Once pre-export begins, the window detector locks active until target SOC is achieved, guaranteeing discharge in a single continuous block.
- **High Future Price & Export Tier Protection**: Automatically inhibits solar soak pre-export if high prices or active export tiers are forecast later in the day, preserving battery capacity for peak revenue.
- **Historical Daytime House Load Integration**: Added `utility_meter.amber_house_load_split` and 7-day daytime load statistics sensor to deduct realistic household consumption from Solcast estimates.
- **Inverter Power Limit Helper (`input_number.amber_inverter_power`)**: Configurable discharge rate (kW) used to dynamically calculate required pre-export duration.
- **Daily Cycle Manager Cutoff**: Added a 10:30 AM daytime cutoff trigger to `amber_solar_soak_reset` to prevent unintended afternoon pre-exporting after solar recharge.
- **Sun-Based Tariff Switcher (`amber_house_load_tariff_switch`)**: Automatically switches house load utility meter tariffs at sunrise and sunset.
- **Dashboard Synchronization**: Exposed `input_boolean.amber_solar_soak_completed_today` on both production and debug dashboards.

### Fixed
- **Premature Solar Soak Lockout**: Resolved bug where any temporary transition out of Solar Soak marked `amber_solar_soak_completed_today` on; flag now only sets when target SOC is satisfied.
- **Negative Price Curtailment Gate**: Added battery-full check (`sensor.alphaess_battery_full`) and price hysteresis to curtailment logic, ensuring battery charges from solar before exports are halted.
- **Intraday Target SOC Jitter**: Stabilized target SOC calculation by triggering at midnight, 6:00 AM, and on helper adjustments.
- **Static Status Strings**: Replaced dynamic strings in status text with static strings to eliminate notification and Modbus spam on price fluctuations.

---

## [1.2.2] - 2026-08-27

### Fixed
- **60-Minute Timeout Reset Bug**: Fixed an issue where the 60-minute hardware dispatch timer failed to renew seamlessly. The keep-alive routine now actively monitors `timer.alphaess_helper_dispatch_timer` and oscillates `input_number.alphaess_helper_dispatch_duration` (between 60 and 59) to force Modbus state updates without dropping the active dispatch session.

## [1.2.1] - 2026-08-26

### Fixed
- **Continuous Dispatch Expiry Bug**: Fixed an issue where export/import operations running longer than 60 minutes stopped when the hardware duration timer expired because steady-state runs skipped re-dispatching.
- **Rate-Limited Keep-Alive Refresh**: Added a 45-minute keep-alive renewal and dispatch-off timeout trigger that refreshes active dispatch sessions seamlessly without sending redundant Modbus writes during regular price and SOC ticks.
- **Datetime Exception Risk**: Fixed a Jinja template vulnerability in the Keep-Alive block by replacing `default(0)` with `as_timestamp(0)` on `last_changed` attributes, preventing hard crashes during Home Assistant startup.
- **Missing State-Change Notifications**: Resolved a bug where rapid state shifts (e.g. going from 'Idle' directly to 'Solar Curtailed') failed to trigger mobile push notifications due to deeply nested logic traps.

### Changed
- **Unified Notification Manager**: Completely decoupled push notifications from Modbus dispatch blocks. The automation now evaluates state changes at the very beginning of the run and triggers a single, deduplicated, context-rich push notification mapping 1:1 with the active logic choice.
- **Dashboard Layout Polish**: Restructured the "Predictive Solar Soak & Curtailment" and "Predictive Battery Hold" cards in `dashboard.yaml` to match the clean, readable format of the "Export Tiers" card.

---

## [1.2.0] - 2026-08-21

### Added
- **Predictive Solar Soaking (`input_boolean.amber_solar_soak_enabled`)**: Automatically pre-discharges the battery during the morning positive feed-in price window down to a calculated target SOC when Solcast forecasts excess solar generation during an upcoming negative price dip.
- **Negative Price Curtailment (`input_boolean.amber_curtailment_enabled`)**: Automatically halts all export dispatch modes and resets the inverter to Normal Mode (Mode 5 / self-consumption) when feed-in prices drop below `input_number.amber_curtailment_price_threshold` (default: $0.00/kWh).
- **Solcast 10% Forecast Template Sensor (`sensor.amber_solcast_10_forecast`)**: Resiliently extracts conservative 10th percentile solar generation estimates (kWh) from Solcast via `estimate10`, `pv_estimate10`, or `detailedForecast` attributes.
- **Negative Export 12h Template Sensor (`sensor.amber_negative_export_forecast_12h`)**: Analyzes the upcoming 12 hours of Amber Express feed-in forecasts to detect upcoming negative price intervals.
- **Solar Soak Target SOC Sensor (`sensor.amber_solar_soak_target_soc`)**: Calculates the optimal battery headroom percentage required to absorb expected excess midday solar.
- **Dedicated Solar Soak Minimum SOC Floor (`input_number.amber_soak_min_soc`)**: Configurable floor to prevent solar soak pre-exporting from discharging the battery below a user-defined reserve (default: 20%), independent of the emergency export SOC guard.
- **Configurable Soak Parameters**:
  - `input_number.amber_battery_capacity`: Total battery capacity (kWh).
  - `input_number.amber_soak_max_target_soc`: Maximum SOC ceiling for solar charging (default: 95%).
  - `input_number.amber_soak_forecast_weight`: Multiplier to scale Solcast estimates up or down (range: 0.20–2.00, default: 1.00).
  - `input_number.amber_soak_min_pre_export_price`: Minimum positive feed-in price required before discharging for solar soak (default: $0.05/kWh).
  - `input_number.amber_curtailment_price_threshold`: Feed-in price below which curtailment engages (default: $0.00/kWh).
- **Dashboard Solar Soak & Curtailment Control Card**: New interactive card in `dashboard.yaml` displaying live Solcast 10% forecast, target soak SOC, negative pricing alerts, and full slider tuning controls.
- **Solar Soak & Curtailment Push Notifications**: Distinct mobile notifications when pre-exporting or negative-price curtailment triggers.

### Changed
- **Automation State Machine**: Updated priority sequence to evaluate curtailment, predictive holds, solar soak pre-exporting, and standard tiers in strict hierarchical order.
- **Export Trigger**: Updated to support both standard export tiers (checked against `amber_export_min_soc_guard`) and solar soak pre-exporting (checked against `amber_soak_min_soc`).
- **Trigger List**: Expanded to react dynamically to Solcast updates, negative price forecasts, and all new Solar Soak / Curtailment tuning helpers.

---

## [1.1.1] - 2026-08-14

### Fixed
- **Status evaluation bug**: resolved an issue where Jinja whitespace formatting caused the automation to silently fail and fall back to Normal Mode when attempting to activate export or import tiers.
- **Export SOC guard status**: the dashboard status now correctly shows when an export is blocked by the minimum SOC guard, instead of incorrectly displaying an active export state.

---

## [1.1.0] - 2026-08-12

### Added
- **Export Minimum SOC Guard** (`input_number.amber_export_min_soc_guard`): configurable hard floor on battery SOC below which exporting is always blocked, regardless of tier rules. Previously hardcoded to 10 %. Now adjustable from the Advanced Tuning dashboard tab.
- **Comprehensive automation triggers**: all tier enable/disable booleans and all price/SOC threshold `input_number` entities are now included in the trigger list, so rule changes take effect immediately without waiting for the next price tick.
- **`time_pattern` safety trigger** (every 30 minutes): ensures the automation re-evaluates even during price-quiet periods and that the dispatch duration failsafe never silently drifts.
- **`state_class: measurement`** on both template sensors (`amber_max_export_forecast_12h`, `amber_min_import_forecast_12h`): enables long-term statistics recording and Energy Dashboard compatibility.
- **Dispatch Duration** entity now visible in the Manual Controls dashboard card.
- **Export SOC Guard** section added to the Advanced Tuning dashboard tab.
- **Dispatch Duration and Failsafe** section added to README Usage Guide.
- **Corrected dashboard installation instructions** in README (Option A: new dashboard; Option B: append views to existing dashboard).

### Changed
- **`mode: restart`** (was `mode: single`): the automation now restarts on new triggers rather than silently dropping them, ensuring the most recent price data is always used.
- **Dispatch duration reduced from 180 → 60 minutes**: 60 minutes is a true failsafe; under normal operation the automation resets the inverter on the next price tick. The 30-minute `time_pattern` trigger provides an additional safety net.
- **`active_action` predictive hold logic corrected**: holds now activate unconditionally when a predictive condition is true. Previously a spurious secondary price-threshold check caused the status to show `Idle` while a hold was silently active.
- **`new_status_text` driven entirely from `active_action`**: eliminates any possible divergence between the displayed status and the action actually taken.
- **`pred_exp_active` / `pred_imp_active`** now call `states('sensor...')` directly instead of referencing same-block Jinja variables, making evaluation order explicit.
- **Forecast template sensors** now use an `as_datetime()` loop for time-window filtering instead of lexicographic ISO string comparison — correctly handles mixed timezone formats in the Amber Express forecast attribute.
- **`not_to: ['unknown', 'unavailable']`** added to price and SOC sensor triggers: prevents spurious dispatch commands on HA startup or sensor outages.
- **Dashboard CRLF line endings normalised** to LF throughout `dashboard.yaml`.
- **Dashboard predictive hold card**: all `|float` calls now include safe defaults to prevent template errors when sensors are unavailable.
- **Mode 2 description corrected** — no longer incorrectly described as used by the automation for cheap imports.
- **Mode 6 description corrected** — clarified as grid-first force-charge; marked as the mode used by the automation for cheap imports.
- **README**: removed incorrect "for 30 minutes" dispatch duration claim from export and import tier descriptions.

### Fixed
- Automation disabled early-exit comment cleaned up (previously referenced an internal "Issue 3 fix" note).
- "Up to 3 hours" wording in export/import trigger comments corrected to "up to 60 minutes".

---

## [1.0.0] - 2026-08-11

### Added
- Initial release.
- Multi-tier export and import rules with configurable SOC and price thresholds.
- Predictive 12-hour hold logic using Amber Express forecast attributes.
- Asymmetric hysteresis (immediate entry, buffered exit) for price and SOC.
- AlphaESS Modbus dispatch via hillviewlodge.ie integration helpers.
- Mobile push notifications on tier changes.
- Custom Lovelace dashboard (power flow, price trends, rule config, manual overrides).