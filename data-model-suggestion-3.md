# Data Model Suggestion 3: Event-Sourced / Audit-First (CQRS)

> Project: Energy Management System · Created: 2026-05-22

## Philosophy

This model treats every change in the energy management system as an immutable event in a sequential log. The event store is the single source of truth. Current state is derived by replaying events into materialised read models (projections) optimised for specific query patterns. This is the Command Query Responsibility Segregation (CQRS) pattern: writes go to the event store, reads come from projections.

For an energy management platform, event sourcing is not just an architectural novelty — it directly solves three hard problems. First, regulatory audit trails: ISO 50001 clause 7.5, GHG Protocol transparency principle, and CSRD assurance requirements all demand complete, tamper-evident records of every data change. With event sourcing, the audit trail is not a bolt-on table — it IS the primary data store. Second, temporal queries: "What was the emission factor we used for Building X in Q3 2024?" requires reconstructing past state. Event replay provides this for free. Third, AI training: the full event history is a rich dataset for training anomaly detection models, demand forecasting, and consumption prediction — every meter reading change, every bill correction, every baseline adjustment is captured with context.

The trade-off is complexity. Event sourcing requires careful event schema design, projection management, and eventually consistency between the event store and read models. But for a platform where auditability, traceability, and temporal analysis are first-class requirements, this investment pays compound returns.

**Best for:** Organisations with stringent audit and compliance requirements (ISO 50001 certification, CSRD assurance, SEC climate disclosure), platforms that need temporal querying ("what was true on date X"), and AI-native architectures that benefit from rich change history.

**Trade-offs:**
- (+) Complete, immutable audit trail — every change to every entity is permanently recorded with who, when, and why
- (+) Temporal queries ("state at point in time") are trivial — just replay events to the target timestamp
- (+) AI/ML training data: the event stream is a rich dataset for anomaly detection, demand forecasting, and pattern recognition
- (+) Projections can be rebuilt from events — if a read model has a bug, fix the projection logic and replay
- (+) Natural fit for CQRS: write path (event capture) and read path (projections) scale independently
- (-) Higher initial development complexity — every state change must be expressed as an event
- (-) Eventual consistency between event store and projections requires careful handling
- (-) Projections must be maintained and rebuilt — adds operational overhead
- (-) Simple CRUD operations (updating a building name) become multi-step: emit event → update projection
- (-) Event schema evolution (adding fields to event types) requires versioning strategy
- (-) Storage grows faster than mutable-state models (events are never deleted)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 50001:2018 | Every baseline adjustment, EnPI recalculation, and objective status change is an immutable event. ISO 50001 management reviews can query the event stream for all energy-related changes in the review period. |
| GHG Protocol | Emission calculations are events that reference the exact emission factor version, methodology, and activity data used. Recalculations emit new events — the original calculation is never overwritten, satisfying GHG Protocol's transparency principle. |
| ENERGY STAR Portfolio Manager | Property and meter data sync events capture bi-directional exchanges with the Portfolio Manager API, providing a complete integration audit trail. |
| IEC 61970 CIM | Asset lifecycle events (installation, decommissioning, modification) model the temporal dimension of the CIM containment hierarchy — "this meter was connected to Building A until 2025-06-01, then moved to Building B." |
| OpenADR 2.0 | Demand response events are naturally event-sourced: VTN signals, VEN responses, and actual load reductions are each distinct events in the stream, preserving the full negotiation history. |
| NAESB ESPI (Green Button) | Each Green Button data fetch is an event with the fetched interval blocks attached. If a utility later corrects historical data, the correction is a new event — both versions are preserved. |
| EU CSRD / ESRS | CSRD double-materiality assessments and their revisions are events, providing the "audit trail of judgements" that CSRD assurance providers require. |
| OCSF | Alert and anomaly detection events align with the Open Cybersecurity Schema Framework event taxonomy, enabling integration with SIEM systems for critical infrastructure monitoring. |

---

## Event Store

```sql
-- The event store is the single source of truth.
-- Events are immutable: INSERT only, never UPDATE or DELETE.
-- Each event captures what happened, when, who did it, and why.

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_type     VARCHAR(100) NOT NULL,      -- aggregate type: 'site','building','meter','bill','emission_calc','baseline','dr_event','anomaly'
    stream_id       UUID NOT NULL,              -- aggregate instance ID
    event_type      VARCHAR(200) NOT NULL,      -- e.g., 'MeterReadingRecorded','BillValidated','EmissionCalculated'
    event_version   INTEGER NOT NULL,           -- monotonically increasing per stream
    occurred_at     TIMESTAMPTZ NOT NULL,       -- when the event actually happened in the real world
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(), -- when the event was stored
    actor_id        UUID,                       -- user or system that caused the event
    actor_type      VARCHAR(50) NOT NULL DEFAULT 'user', -- 'user','system','api','scheduler'
    correlation_id  UUID,                       -- links related events across streams
    causation_id    UUID,                       -- the event that caused this event
    event_data      JSONB NOT NULL,             -- the event payload (see examples below)
    metadata        JSONB NOT NULL DEFAULT '{}', -- non-domain context (IP address, API version, etc.)
    schema_version  SMALLINT NOT NULL DEFAULT 1, -- for event schema evolution
    UNIQUE (stream_type, stream_id, event_version)
);

-- Primary read pattern: fetch all events for a specific aggregate
CREATE INDEX idx_events_stream ON event_store(stream_type, stream_id, event_version);

-- Chronological read pattern: process all events in order
CREATE INDEX idx_events_recorded ON event_store(recorded_at);

-- Tenant-scoped queries
CREATE INDEX idx_events_tenant ON event_store(tenant_id, recorded_at);

-- Event type queries: "find all BillValidated events"
CREATE INDEX idx_events_type ON event_store(event_type, recorded_at);

-- Correlation queries: "find all events related to this workflow"
CREATE INDEX idx_events_correlation ON event_store(correlation_id);

-- Partition by month for storage management
-- In production, use range partitioning on recorded_at
```

---

## Event Type Catalogue

```sql
-- ====================================================================
-- SITE & BUILDING EVENTS
-- ====================================================================

-- SiteRegistered
-- {
--   "name": "Boston Campus",
--   "site_code": "BOS-001",
--   "country_code": "US",
--   "timezone": "America/New_York",
--   "location": {"latitude": 42.3601, "longitude": -71.0589, "address": "100 Main St, Boston, MA 02101"},
--   "attributes": {"gross_floor_area_m2": 15000, "primary_use": "Office", "year_built": 2005}
-- }

-- SiteAttributesUpdated
-- {
--   "changed_fields": {"occupancy": {"old": 500, "new": 450}, "weekly_operating_hours": {"old": 60, "new": 55}},
--   "reason": "Post-COVID hybrid work policy"
-- }

-- BuildingRegistered
-- {
--   "site_id": "uuid-of-site",
--   "name": "Tower A",
--   "building_code": "BOS-001-A",
--   "primary_use": "Office",
--   "attributes": {"gross_floor_area_m2": 5000, "floors_above_grade": 4}
-- }

-- ====================================================================
-- METER EVENTS
-- ====================================================================

-- MeterInstalled
-- {
--   "building_id": "uuid-of-building",
--   "name": "Main Electric Meter",
--   "commodity": "electricity",
--   "meter_type": "utility_main",
--   "unit_of_measure": "kWh",
--   "protocol": "bacnet",
--   "protocol_config": {"device_instance": 1001, "object_type": "accumulator", "object_instance": 1}
-- }

-- MeterRelocated
-- {
--   "from_building_id": "uuid-old-building",
--   "to_building_id": "uuid-new-building",
--   "reason": "Building reorganisation",
--   "effective_date": "2025-06-01"
-- }

-- MeterReadingRecorded
-- {
--   "value": 15234.56,
--   "demand_kw": 145.2,
--   "quality": "actual",
--   "source": "iot",
--   "power_factor": 0.92
-- }

-- MeterReadingCorrected
-- {
--   "original_event_id": "uuid-of-original-reading-event",
--   "original_value": 15234.56,
--   "corrected_value": 15238.92,
--   "correction_reason": "CT ratio misconfiguration discovered",
--   "corrected_by": "uuid-of-user"
-- }

-- ====================================================================
-- UTILITY BILL EVENTS
-- ====================================================================

-- BillReceived
-- {
--   "meter_id": "uuid-of-meter",
--   "bill_period_start": "2025-06-01",
--   "bill_period_end": "2025-06-30",
--   "total_consumption": 20500,
--   "peak_demand_kw": 150,
--   "total_cost": 4162.50,
--   "currency_code": "USD",
--   "line_items": [
--     {"name": "Energy Charge", "quantity": 20500, "unit": "kWh", "rate": 0.15, "amount": 3075.00},
--     {"name": "Demand Charge", "quantity": 150, "unit": "kW", "rate": 6.50, "amount": 975.00},
--     {"name": "Taxes", "amount": 112.50}
--   ],
--   "source_document_url": "/uploads/bills/2025-06-electric.pdf"
-- }

-- BillValidated
-- {
--   "validation_result": "passed",
--   "checks_performed": ["consumption_range", "rate_consistency", "duplicate_detection", "demand_correlation"],
--   "anomalies_detected": []
-- }

-- BillAnomalyDetected
-- {
--   "anomaly_type": "consumption_spike",
--   "expected_consumption": 15000,
--   "actual_consumption": 20500,
--   "deviation_pct": 36.7,
--   "detection_method": "isolation_forest",
--   "confidence": 0.91
-- }

-- BillCorrected
-- {
--   "original_total_cost": 4162.50,
--   "corrected_total_cost": 4050.00,
--   "correction_reason": "Demand charge recalculated after meter multiplier fix",
--   "corrected_line_items": [
--     {"name": "Demand Charge", "quantity": 145, "unit": "kW", "rate": 6.50, "amount": 942.50}
--   ]
-- }

-- BillApproved
-- {
--   "approved_by": "uuid-of-user",
--   "approval_notes": "Verified against sub-meter totals"
-- }

-- ====================================================================
-- EMISSION EVENTS
-- ====================================================================

-- EmissionCalculated
-- {
--   "building_id": "uuid-of-building",
--   "meter_id": "uuid-of-meter",
--   "scope": "scope_2",
--   "methodology": "location_based",
--   "period_start": "2025-06-01",
--   "period_end": "2025-06-30",
--   "activity_data": {"value": 20500, "unit": "kWh"},
--   "emission_factor": {
--     "source": "EPA eGRID 2024",
--     "region": "NEWE",
--     "value": 0.000226,
--     "unit": "metric_tons_co2e_per_kwh",
--     "valid_from": "2024-01-01"
--   },
--   "result": {
--     "co2e_kg": 4633.00,
--     "co2_kg": 4500.00,
--     "ch4_kg": 8.20,
--     "n2o_kg": 1.64
--   },
--   "data_quality_score": 3
-- }

-- EmissionRecalculated
-- {
--   "original_event_id": "uuid-of-original-calculation",
--   "reason": "Updated emission factor from eGRID 2025 release",
--   "previous_result": {"co2e_kg": 4633.00},
--   "new_result": {"co2e_kg": 4210.50},
--   "new_emission_factor": {"source": "EPA eGRID 2025", "value": 0.000205}
-- }

-- HourlyCertificateMatched
-- {
--   "building_id": "uuid-of-building",
--   "hour_timestamp": "2025-06-15T14:00:00Z",
--   "consumption_kwh": 150.5,
--   "certificate_type": "REC",
--   "certificate_id": "REC-2025-NEWE-WIND-001",
--   "generation_source": "wind",
--   "matched_kwh": 150.5,
--   "cfe_score": 1.0
-- }

-- ====================================================================
-- ISO 50001 EVENTS
-- ====================================================================

-- BaselineEstablished
-- {
--   "site_id": "uuid-of-site",
--   "name": "2024 Energy Baseline",
--   "period_start": "2024-01-01",
--   "period_end": "2024-12-31",
--   "total_energy_kwh": 2500000,
--   "normalisation_variables": [
--     {"name": "heating_degree_days", "coefficient": 125.4},
--     {"name": "cooling_degree_days", "coefficient": 89.2}
--   ]
-- }

-- BaselineRevised
-- {
--   "original_event_id": "uuid-of-original-baseline",
--   "revision_reason": "New process line added; baseline no longer representative per ISO 50001 clause 4.4.4",
--   "previous_total_kwh": 2500000,
--   "revised_total_kwh": 2750000
-- }

-- EnPIMeasured
-- {
--   "site_id": "uuid-of-site",
--   "baseline_id": "uuid-of-baseline",
--   "enpi_name": "kWh per square metre",
--   "period_start": "2025-06-01",
--   "period_end": "2025-06-30",
--   "value": 14.2,
--   "target_value": 13.5,
--   "status": "above_target",
--   "improvement_vs_baseline_pct": -3.4
-- }

-- ActionPlanCreated
-- {
--   "objective_id": "uuid-of-objective",
--   "title": "LED retrofit — Building A floors 2-4",
--   "action_type": "led_retrofit",
--   "estimated_savings_kwh": 85000,
--   "estimated_cost": 125000,
--   "payback_years": 12.3
-- }

-- ActionPlanCompleted
-- {
--   "verified_savings_kwh": 78000,
--   "verification_method": "IPMVP_Option_C",
--   "verification_period": {"start": "2025-07-01", "end": "2026-06-30"},
--   "actual_cost": 118000
-- }

-- ====================================================================
-- DEMAND RESPONSE EVENTS
-- ====================================================================

-- DRSignalReceived
-- {
--   "programme_id": "uuid-of-programme",
--   "event_id_external": "evt-2025-dr-001",
--   "signal_name": "ELECTRICITY_PRICE",
--   "signal_type": "price",
--   "start_time": "2025-07-15T14:00:00Z",
--   "end_time": "2025-07-15T17:00:00Z",
--   "intervals": [
--     {"start": "2025-07-15T14:00:00Z", "duration_minutes": 60, "value": 0.85},
--     {"start": "2025-07-15T15:00:00Z", "duration_minutes": 60, "value": 1.20},
--     {"start": "2025-07-15T16:00:00Z", "duration_minutes": 60, "value": 0.65}
--   ]
-- }

-- DROptInConfirmed
-- {
--   "dr_signal_event_id": "uuid-of-signal-event",
--   "opt_status": "opt_in",
--   "committed_reduction_kw": 80,
--   "planned_actions": ["hvac_setpoint_raise", "ev_charging_pause"]
-- }

-- DRPerformanceMeasured
-- {
--   "dr_signal_event_id": "uuid-of-signal-event",
--   "target_reduction_kw": 80,
--   "actual_reduction_kw": 72,
--   "performance_pct": 90.0,
--   "measurement_method": "baseline_comparison"
-- }
```

---

## Materialised Read Models (Projections)

```sql
-- ====================================================================
-- PROJECTION: Current state of all sites
-- Rebuilt by replaying SiteRegistered + SiteAttributesUpdated events
-- ====================================================================

CREATE TABLE projection_sites (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    site_code       VARCHAR(50),
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) NOT NULL,
    location        JSONB NOT NULL DEFAULT '{}',
    attributes      JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_event_id   UUID NOT NULL,                  -- tracks projection currency
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_sites_tenant ON projection_sites(tenant_id);

-- ====================================================================
-- PROJECTION: Current state of all buildings
-- ====================================================================

CREATE TABLE projection_buildings (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    site_id         UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    building_code   VARCHAR(50),
    primary_use     VARCHAR(100),
    attributes      JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_buildings_tenant ON projection_buildings(tenant_id);
CREATE INDEX idx_proj_buildings_site ON projection_buildings(site_id);

-- ====================================================================
-- PROJECTION: Current state of all meters
-- ====================================================================

CREATE TABLE projection_meters (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    building_id     UUID,
    name            VARCHAR(255) NOT NULL,
    commodity       VARCHAR(50) NOT NULL,
    meter_type      VARCHAR(50) NOT NULL,
    unit_of_measure VARCHAR(30) NOT NULL,
    protocol        VARCHAR(50),
    protocol_config JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_reading_value DECIMAL(18,6),
    last_reading_at TIMESTAMPTZ,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_meters_tenant ON projection_meters(tenant_id);
CREATE INDEX idx_proj_meters_building ON projection_meters(building_id);

-- ====================================================================
-- PROJECTION: Latest meter readings (time-series)
-- Populated by MeterReadingRecorded events
-- ====================================================================

CREATE TABLE projection_meter_readings (
    tenant_id       UUID NOT NULL,
    meter_id        UUID NOT NULL,
    reading_timestamp TIMESTAMPTZ NOT NULL,
    value           DECIMAL(18,6) NOT NULL,
    demand_kw       DECIMAL(12,3),
    quality         VARCHAR(20) NOT NULL,
    source          VARCHAR(50) NOT NULL,
    source_event_id UUID NOT NULL,
    PRIMARY KEY (meter_id, reading_timestamp)
) PARTITION BY RANGE (reading_timestamp);

CREATE INDEX idx_proj_readings_tenant ON projection_meter_readings(tenant_id, reading_timestamp DESC);

-- ====================================================================
-- PROJECTION: Utility bill summary
-- ====================================================================

CREATE TABLE projection_utility_bills (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    meter_id        UUID NOT NULL,
    bill_period_start DATE NOT NULL,
    bill_period_end DATE NOT NULL,
    total_consumption DECIMAL(18,6),
    peak_demand_kw  DECIMAL(12,3),
    total_cost      DECIMAL(12,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    anomaly_count   INTEGER NOT NULL DEFAULT 0,
    line_items      JSONB NOT NULL DEFAULT '[]',
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_bills_tenant ON projection_utility_bills(tenant_id);
CREATE INDEX idx_proj_bills_meter ON projection_utility_bills(meter_id);
CREATE INDEX idx_proj_bills_period ON projection_utility_bills(bill_period_start, bill_period_end);

-- ====================================================================
-- PROJECTION: Emission totals by scope, building, and period
-- ====================================================================

CREATE TABLE projection_emissions_summary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    building_id     UUID,
    scope           VARCHAR(10) NOT NULL,
    scope_3_category SMALLINT,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    methodology     VARCHAR(50) NOT NULL,
    total_co2e_kg   DECIMAL(18,6) NOT NULL,
    calculation_count INTEGER NOT NULL,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_emissions_tenant ON projection_emissions_summary(tenant_id, period_start);
CREATE INDEX idx_proj_emissions_scope ON projection_emissions_summary(scope);

-- ====================================================================
-- PROJECTION: ISO 50001 compliance dashboard
-- ====================================================================

CREATE TABLE projection_iso50001_status (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    site_id         UUID NOT NULL,
    programme_status VARCHAR(50) NOT NULL,
    current_baseline_id UUID,
    current_baseline_kwh DECIMAL(18,6),
    active_enpis    JSONB NOT NULL DEFAULT '[]',
    -- active_enpis example:
    -- [
    --   {"name": "kWh per m2", "current": 14.2, "target": 13.5, "status": "above_target"},
    --   {"name": "kWh per unit produced", "current": 0.85, "target": 0.80, "status": "above_target"}
    -- ]
    active_objectives_count INTEGER NOT NULL DEFAULT 0,
    completed_actions_count INTEGER NOT NULL DEFAULT 0,
    next_review_date DATE,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_iso_tenant ON projection_iso50001_status(tenant_id);

-- ====================================================================
-- PROJECTION: Demand response performance
-- ====================================================================

CREATE TABLE projection_dr_performance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    programme_id    UUID NOT NULL,
    event_count     INTEGER NOT NULL DEFAULT 0,
    total_target_reduction_kwh DECIMAL(18,6) NOT NULL DEFAULT 0,
    total_actual_reduction_kwh DECIMAL(18,6) NOT NULL DEFAULT 0,
    avg_performance_pct DECIMAL(5,2),
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Snapshot Store (Performance Optimisation)

```sql
-- For aggregates with many events, periodic snapshots avoid replaying
-- the full event history. Snapshots are created every N events.

CREATE TABLE snapshots (
    stream_type     VARCHAR(100) NOT NULL,
    stream_id       UUID NOT NULL,
    snapshot_version INTEGER NOT NULL,          -- matches event_version
    state           JSONB NOT NULL,            -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_type, stream_id, snapshot_version)
);

-- To rebuild an aggregate: load latest snapshot, then replay events
-- with event_version > snapshot_version
```

---

## Subscription & Event Processing

```sql
-- Tracks the position of each event processor (projection, integration, AI pipeline)
-- so it knows where to resume after restart.

CREATE TABLE event_subscriptions (
    subscription_id VARCHAR(100) PRIMARY KEY,   -- 'projection_sites','projection_bills','ai_anomaly_detector'
    last_event_id   UUID,
    last_processed_at TIMESTAMPTZ,
    status          VARCHAR(50) NOT NULL DEFAULT 'active', -- 'active','paused','rebuilding'
    config          JSONB NOT NULL DEFAULT '{}',
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Reconstruct building state at a specific point in time
```sql
-- "What were Building X's attributes on 2025-01-01?"
SELECT event_data
FROM event_store
WHERE stream_type = 'building'
  AND stream_id = '550e8400-e29b-41d4-a716-446655440000'
  AND occurred_at <= '2025-01-01T00:00:00Z'
ORDER BY event_version ASC;
-- Application code replays these events to reconstruct the state
```

### Find all emission recalculations for a building
```sql
SELECT event_id, occurred_at, actor_id,
       event_data->'reason' AS reason,
       event_data->'previous_result'->>'co2e_kg' AS old_co2e,
       event_data->'new_result'->>'co2e_kg' AS new_co2e
FROM event_store
WHERE tenant_id = $1
  AND event_type = 'EmissionRecalculated'
  AND event_data->>'building_id' = $2
ORDER BY occurred_at DESC;
```

### Trace the full lifecycle of a utility bill
```sql
SELECT event_type, occurred_at, actor_id, event_data
FROM event_store
WHERE stream_type = 'bill'
  AND stream_id = $1
ORDER BY event_version ASC;
-- Returns: BillReceived → BillValidated → BillAnomalyDetected → BillCorrected → BillApproved
```

### Count all events by type for AI training pipeline
```sql
SELECT event_type, COUNT(*) as event_count,
       MIN(occurred_at) AS first_occurrence,
       MAX(occurred_at) AS last_occurrence
FROM event_store
WHERE tenant_id = $1
GROUP BY event_type
ORDER BY event_count DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | event_store — the single source of truth |
| Snapshots | 1 | snapshots — performance optimisation for long-lived aggregates |
| Event Processing | 1 | event_subscriptions — tracks processor positions |
| Projection: Sites & Buildings | 2 | projection_sites, projection_buildings |
| Projection: Meters & Readings | 2 | projection_meters, projection_meter_readings (partitioned) |
| Projection: Bills | 1 | projection_utility_bills |
| Projection: Emissions | 1 | projection_emissions_summary |
| Projection: ISO 50001 | 1 | projection_iso50001_status |
| Projection: Demand Response | 1 | projection_dr_performance |
| **Total** | **11** | 1 write table + 10 read-optimised tables |

---

## Key Design Decisions

1. **Single event store table with JSONB payloads.** All domain events — regardless of aggregate type — go into one table. This simplifies the write path, enables cross-aggregate correlation queries, and makes the event stream a single firehose for downstream consumers (AI pipelines, reporting, integrations). The `stream_type` + `stream_id` composite identifies the aggregate; `event_version` ensures ordering within a stream.

2. **Event schema versioning via `schema_version` field.** When an event type's structure changes (e.g., adding a new field to `MeterReadingRecorded`), the `schema_version` is incremented. Projection code handles both old and new versions. This avoids the need to migrate historical events.

3. **Projections are disposable and rebuildable.** Every projection table includes `last_event_id` and `projected_at` fields. If a projection becomes corrupted or a new projection is needed, it can be rebuilt from scratch by replaying the event store. The `event_subscriptions` table tracks replay progress.

4. **Temporal queries are first-class.** To determine "what was true on date X," the application loads the aggregate's event stream up to that date and replays. The snapshot store accelerates this for aggregates with thousands of events. This is critical for GHG Protocol transparency (recalculations must reference the emission factor version in effect at calculation time) and ISO 50001 management reviews.

5. **Immutability enforced at the application and database level.** The event store has no UPDATE or DELETE operations. PostgreSQL row-level policies or triggers can enforce this. Corrections are modelled as new events (e.g., `MeterReadingCorrected` references the original `MeterReadingRecorded` event).

6. **Correlation and causation IDs enable distributed tracing.** When a bill upload triggers anomaly detection, which triggers an alert notification, which triggers a maintenance work order — the `correlation_id` links all these events. The `causation_id` tracks the direct parent event. This is invaluable for debugging and for AI models that need to understand causal chains.

7. **Meter readings projection uses the same partitioned time-series structure as the other models.** Even in an event-sourced architecture, high-frequency time-series data benefits from a partitioned read model optimised for range queries. The event store captures the full context (source, quality, corrections); the projection provides fast analytical access.

8. **ISO 50001 compliance is a continuously updated projection** rather than a periodic report generation exercise. Every baseline revision, EnPI measurement, and action plan completion event updates the `projection_iso50001_status` table, providing a real-time compliance dashboard.

9. **AI/ML pipelines consume the event stream directly.** The `event_subscriptions` mechanism allows an anomaly detection model to process events in order, maintaining its own checkpoint. When the model is retrained, it can replay historical events as training data. This makes the event store a natural feature store for energy-domain ML.

10. **Storage growth is managed through partitioning and archival.** The event store is partitioned by `recorded_at` (monthly). Partitions older than the retention policy (e.g., 7 years for CSRD, 3 years for ISO 50001) can be moved to cold storage (S3, Azure Blob) while remaining queryable via foreign data wrappers. Events are never deleted — only archived.
