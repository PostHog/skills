# Alerts

## AlertConfiguration (`system.alerts`)

Alerts monitor insight values and notify subscribed users when thresholds are breached.

### Columns

Column | Type | Nullable | Description
--- | --- | --- | ---
`id` | String | NOT NULL | Alert UUID: the insight alert's id, or the platform alert's id for an alert created on the platform.
`name` | String | NOT NULL | User-given name of the alert.
`insight_id` | Integer | NOT NULL | Insight the alert watches; joins to insights.id.
`enabled` | Boolean | NOT NULL | Whether the alert is active.
`state` | String | NOT NULL | Current alert state: 'Firing', 'Not firing', 'Errored', or 'Snoozed'.
`calculation_interval` | String | NOT NULL | How often the alert is evaluated, e.g. 'daily'.
`condition` | JSON | NOT NULL | JSON definition of the threshold/condition to check.
`config` | JSON | NOT NULL | JSON alert configuration (series, comparison settings, etc.).
`created_at` | DateTime | NOT NULL | When the alert was created. For an alert moved to the alerts platform, when it moved.
`last_notified_at` | DateTime | NOT NULL | When a notification was last sent.
`last_checked_at` | DateTime | NULL | When the alert was last evaluated. NULL for an alert the alerts platform evaluates, because the platform keeps its check times in its check history rather than on the alert.
`next_check_at` | DateTime | NOT NULL | When the alert is next scheduled to be evaluated.
`snoozed_until` | DateTime | NOT NULL | Alert is snoozed (no notifications) until this time.
`skip_weekend` | Boolean | NOT NULL | Whether evaluation is skipped on weekends.
`schedule_restriction` | JSON | NOT NULL | JSON restricting which days/hours the alert may fire.
`firing_started_at` | DateTime | NULL | When the current firing began; for a grouped alert, the earliest start among its firing groups. Unlike last_notified_at, it stays the same for every repeat notification of one firing. NULL when the alert is not firing, and for an alert the alerts platform does not evaluate.
`check_status` | String | NULL | Whether the alert's checks succeed: 'ok', 'errored' or 'broken'. NULL for an alert the alerts platform does not evaluate.
`consecutive_failures` | Integer | NULL | How many checks in a row have failed; 0 once a check succeeds. NULL for an alert the alerts platform does not evaluate.
`detector_type` | String | NOT NULL | How the alert decides to fire: 'threshold' for a fixed bound, otherwise the anomaly detector's type, e.g. 'zscore', 'ensemble', or 'llm' for the AI detector. Never NULL.
`investigation_agent_enabled` | Boolean | NOT NULL | Whether each firing is sent to the investigation agent, which writes its findings to a notebook.

### Key Relationships

- Each alert monitors exactly one **Insight** (`insight_id` → `system.insights.id`)
- Alerts belong to a **Team** (`team_id`)
- Subscribers are managed via `AlertSubscription` (not exposed as a system table)

### Important Notes

- The `condition.type` determines evaluation mode:
  - `absolute_value` — fires when the value crosses the threshold bounds
  - `relative_increase` — fires when the value increases beyond the threshold
  - `relative_decrease` — fires when the value decreases beyond the threshold
- The `config.series_index` selects which series in a multi-series insight to monitor
- `real_time` requires a Scale or Enterprise plan
- `every_15_minutes` requires a Boost, Scale, or Enterprise add-on
- Creating or updating alerts through MCP requires the `alert:write` scope. Reconnect the MCP connection if these tools are unavailable
- Alerts have a per-team limit (2 on the free tier, higher on paid plans)

## Check history (`system.alert_checks`)

One row per check of an insight alert that the alerts platform evaluates.
Use it to find state changes between two reads, instead of reading each alert one at a time.

### Columns

Column | Type | Nullable | Description
--- | --- | --- | ---
`alert_id` | String | NOT NULL | Alert the check belongs to; joins to alerts.id.
`group_id` | String | NULL | Id of the breakdown group this row is for, in an alert that groups by breakdown; NULL for a row about the whole alert.
`checked_at` | DateTime | NOT NULL | When the check ran.
`previous_state` | String | NOT NULL | State before the check: 'not_firing', 'firing', 'errored', 'snoozed' or 'broken'.
`state` | String | NOT NULL | State after the check, with the same values as previous_state. The check changed the state when the two differ.
`episode_started_at` | DateTime | NULL | Start of the firing this check concerns; on the check that resolved it, the firing it ended. NULL for a check that concerns no firing.
`value` | Float | NULL | Value the check compared against the condition.
`error_message` | String | NOT NULL | Why the check failed; empty for a check that succeeded.
`consecutive_failures` | Integer | NOT NULL | Failed checks in a row up to and including this one.
`muted_notification` | String | NOT NULL | Notification that a snooze or cooldown held back on this check; empty when none was held back.
`query_duration_ms` | Integer | NULL | How long the insight query took, in milliseconds.

### Key Relationships

- `alert_id` joins to `system.alerts.id`

### Important Notes

- An alert that its own stack still evaluates has no rows in this table
- Checks are kept for 90 days. Always bound `checked_at` with a constant range in the top-level `WHERE`, such as `checked_at > now() - INTERVAL 1 DAY`. Without that bound, or with the bound inside an `OR`, the query reads every check from the last 90 days
- `state` and `previous_state` use the platform's values (`firing`, `not_firing`, `errored`, `snoozed`, `broken`), not the labels in `system.alerts.state`
- A check changed the alert's state when `previous_state != state`
- An alert that groups by breakdown writes one row per group on each check. `group_id` tells the groups apart, and is NULL on a row about the whole alert
- You only see the checks of alerts whose insight you can view

```sql
-- Alerts that started firing in the last day
SELECT c.alert_id, a.name, c.checked_at, c.value
FROM system.alert_checks AS c
INNER JOIN system.alerts AS a ON a.id = c.alert_id
WHERE c.checked_at > now() - INTERVAL 1 DAY
  AND c.state = 'firing'
  AND c.previous_state != 'firing'
ORDER BY c.checked_at DESC
```
