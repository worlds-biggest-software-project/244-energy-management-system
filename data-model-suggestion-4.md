# Data Model Suggestion 4: Time-Series First (TimescaleDB)

> Project: Energy Management System · Created: 2026-05-22

## Philosophy

This model puts time-series data at the centre of the architecture. Energy management is fundamentally a time-series problem: meter readings arrive every 15 minutes, demand peaks are measured per billing period, emission factors change annually, weather normalisation requires hourly temperature data, and 24/7 CFE matching demands hourly consumption-to-certificate alignment. Rather than treating time-series as a secondary concern bolted onto a relational schema, this model uses TimescaleDB (a PostgreSQL extension) to make hypertables — automatically partitioned, compressed, and continuously aggregated time-series tables — the primary data layer.

The key insight is that an EMS platform spends 80% of its compute on time-series operations: ingesting meter readings, computing rolling averages, detecting consumption anomalies via statistical deviation, aggregating hourly data into daily/monthly/yearly summaries, and correlating energy consumption with weather, occupancy, and production data. TimescaleDB's hypertables, continuous aggregates, and columnar compression are purpose-built for these workloads. A 15-minute interval meter generating 96 readings per day across 500 meters produces 17.5 million rows per year. With TimescaleDB's compression (typically 10-20x), this is manageable on modest hardware.

The relational layer handles the slower-moving metadata: sites, buildings, meters, tariffs, users, and reports. But the join point between relational and time-series is clean: `meter_id` links a meter's metadata to its high-frequency readings. This is the same architectural pattern used by IoT energy platforms built on TimescaleDB and by industrial historians (OSIsoft PI, Honeywell PHD) that separate tag metadata from time-series values.

**Best for:** Platforms with high-volume real-time monitoring (IoT sensors, BMS integration, sub-metering), analytical workloads (consumption trending, anomaly detection, demand forecasting), and 24/7 CFE hourly matching requirements.

**Trade-offs:**
- (+) Purpose-built for high-volume time-series ingestion — handles millions of readings per day without custom partitioning logic
- (+) Continuous aggregates provide pre-computed hourly/daily/monthly summaries with automatic refresh
- (+) Columnar compression (10-20x) dramatically reduces storage costs for historical data
- (+) Full PostgreSQL SQL compatibility — JOINs between hypertables and regular tables work normally
- (+) Native support for time-bucket queries, gap filling, interpolation, and moving averages
- (+) TimescaleDB is open-source (Apache 2.0 for community edition) and runs as a PostgreSQL extension
- (-) Requires TimescaleDB extension — not available on all managed PostgreSQL providers (available on Timescale Cloud, AWS RDS, Azure, self-hosted)
- (-) Hypertables have constraints: no unique indexes across chunks without including the partition key, no foreign keys referencing hypertables
- (-) Continuous aggregates add operational complexity (refresh policies, invalidation handling)
- (-) Less natural for non-time-series entities — buildings, tariffs, and reports still use regular tables
- (-) Team must learn TimescaleDB-specific concepts (hypertables, chunks, continuous aggregates, compression policies)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 50001:2018 | Energy baselines and EnPIs computed via continuous aggregates over meter readings hypertable. Time-bucket queries align with ISO 50001 measurement periods. |
| GHG Protocol | Emission calculations JOIN emission factor tables with time-bucketed consumption aggregates. Hourly matching for GHG Protocol Scope 2 revision uses the `hourly_consumption` continuous aggregate. |
| ENERGY STAR Portfolio Manager | Monthly consumption aggregates are automatically computed by continuous aggregates and exported to Portfolio Manager via the REST API — no separate aggregation step needed. |
| NAESB ESPI (Green Button) | Green Button 15-minute interval data maps directly to the `meter_readings` hypertable's natural granularity. |
| BACnet / Modbus / MQTT | Real-time sensor data from building automation systems is ingested directly into hypertables via MQTT → TimescaleDB pipeline. BACnet COV (change-of-value) notifications and Modbus poll results are time-series writes. |
| OpenADR 2.0 | Demand response baseline calculations use time-bucketed historical consumption. DR event performance measurement uses the same continuous aggregates. |
| IEC 61970 CIM | Measurement objects in the CIM (analog measurements, accumulator measurements) map to rows in the `meter_readings` hypertable with `measurement_type` distinguishing CIM object types. |

---

## Relational Metadata Layer

```sql
-- Standard relational tables for slowly-changing metadata.
-- These are regular PostgreSQL tables, not hypertables.

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    site_code       VARCHAR(50),
    country_code    CHAR(2) NOT NULL,
    timezone        VARCHAR(50) NOT NULL,
    latitude        DECIMAL(9,6),
    longitude       DECIMAL(9,6),
    attributes      JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sites_tenant ON sites(tenant_id);

CREATE TABLE buildings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    name            VARCHAR(255) NOT NULL,
    building_code   VARCHAR(50),
    primary_use     VARCHAR(100),
    gross_floor_area_m2 DECIMAL(12,2),
    attributes      JSONB NOT NULL DEFAULT '{}',
    energy_star_property_id BIGINT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_buildings_tenant ON buildings(tenant_id);
CREATE INDEX idx_buildings_site ON buildings(site_id);

CREATE TABLE meters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID REFERENCES buildings(id),
    parent_meter_id UUID REFERENCES meters(id),
    name            VARCHAR(255) NOT NULL,
    meter_code      VARCHAR(100),
    commodity       VARCHAR(50) NOT NULL,
    meter_type      VARCHAR(50) NOT NULL,
    unit_of_measure VARCHAR(30) NOT NULL,
    multiplier      DECIMAL(10,4) NOT NULL DEFAULT 1.0,
    is_demand_meter BOOLEAN NOT NULL DEFAULT false,
    interval_seconds INTEGER DEFAULT 900,           -- default 15-minute intervals
    protocol        VARCHAR(50),
    protocol_config JSONB NOT NULL DEFAULT '{}',
    utility_account_number VARCHAR(100),
    energy_star_meter_id BIGINT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_meters_tenant ON meters(tenant_id);
CREATE INDEX idx_meters_building ON meters(building_id);
CREATE INDEX idx_meters_commodity ON meters(commodity);
```

---

## Time-Series Hypertables

```sql
-- ====================================================================
-- CORE HYPERTABLE: Meter Readings
-- This is the heart of the system. All consumption data flows here.
-- ====================================================================

CREATE TABLE meter_readings (
    time            TIMESTAMPTZ NOT NULL,
    tenant_id       UUID NOT NULL,
    meter_id        UUID NOT NULL,
    value           DECIMAL(18,6) NOT NULL,        -- consumption in meter's unit_of_measure
    demand_kw       DECIMAL(12,3),                 -- peak demand (for demand meters)
    quality         VARCHAR(20) NOT NULL DEFAULT 'actual',
    source          VARCHAR(50) NOT NULL,           -- 'iot','bacnet','modbus','mqtt','green_button','manual','bill'
    metadata        JSONB DEFAULT '{}'
);

-- Convert to hypertable, partitioned by time (1-week chunks for high-volume)
SELECT create_hypertable('meter_readings', 'time',
    chunk_time_interval => INTERVAL '1 week');

-- Composite index for the most common query: "readings for meter X in time range"
CREATE INDEX idx_readings_meter_time ON meter_readings(meter_id, time DESC);

-- Tenant-scoped index
CREATE INDEX idx_readings_tenant_time ON meter_readings(tenant_id, time DESC);

-- Enable compression for data older than 30 days
ALTER TABLE meter_readings SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'tenant_id, meter_id',
    timescaledb.compress_orderby = 'time DESC'
);

-- Automatically compress chunks older than 30 days
SELECT add_compression_policy('meter_readings', INTERVAL '30 days');

-- ====================================================================
-- HYPERTABLE: Weather Data
-- Hourly weather observations for energy normalisation
-- ====================================================================

CREATE TABLE weather_observations (
    time            TIMESTAMPTZ NOT NULL,
    station_id      VARCHAR(50) NOT NULL,
    temperature_c   DECIMAL(5,2),
    humidity_pct    DECIMAL(5,2),
    wind_speed_mps  DECIMAL(6,2),
    solar_irradiance_wm2 DECIMAL(8,2),
    cloud_cover_pct DECIMAL(5,2),
    heating_degree_hours DECIMAL(8,4),
    cooling_degree_hours DECIMAL(8,4)
);

SELECT create_hypertable('weather_observations', 'time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_weather_station ON weather_observations(station_id, time DESC);

ALTER TABLE weather_observations SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'station_id',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('weather_observations', INTERVAL '90 days');

-- ====================================================================
-- HYPERTABLE: Grid Carbon Intensity
-- Hourly grid emission factors for 24/7 CFE matching
-- ====================================================================

CREATE TABLE grid_carbon_intensity (
    time            TIMESTAMPTZ NOT NULL,
    region_code     VARCHAR(50) NOT NULL,           -- eGRID subregion, country grid zone
    emission_factor DECIMAL(10,8) NOT NULL,         -- kg CO2e per kWh
    generation_mix  JSONB DEFAULT '{}',
    -- generation_mix example:
    -- {"coal": 0.15, "gas": 0.35, "nuclear": 0.20, "wind": 0.18, "solar": 0.08, "hydro": 0.04}
    source          VARCHAR(100) NOT NULL            -- 'watttime','electricitymaps','epa_egrid','manual'
);

SELECT create_hypertable('grid_carbon_intensity', 'time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_grid_carbon_region ON grid_carbon_intensity(region_code, time DESC);

ALTER TABLE grid_carbon_intensity SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'region_code',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('grid_carbon_intensity', INTERVAL '90 days');

-- ====================================================================
-- HYPERTABLE: Demand Response Signals
-- Real-time DR signal tracking
-- ====================================================================

CREATE TABLE dr_signals (
    time            TIMESTAMPTZ NOT NULL,
    tenant_id       UUID NOT NULL,
    programme_id    UUID NOT NULL,
    building_id     UUID,
    signal_type     VARCHAR(50) NOT NULL,
    signal_name     VARCHAR(50) NOT NULL,
    signal_value    DECIMAL(12,6),                  -- price, level, kW target
    signal_unit     VARCHAR(30),
    event_id        VARCHAR(255),
    event_status    VARCHAR(50) NOT NULL
);

SELECT create_hypertable('dr_signals', 'time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_dr_signals_tenant ON dr_signals(tenant_id, time DESC);

-- ====================================================================
-- HYPERTABLE: Equipment Telemetry
-- BACnet/Modbus sensor data (temperature, pressure, status, etc.)
-- ====================================================================

CREATE TABLE equipment_telemetry (
    time            TIMESTAMPTZ NOT NULL,
    tenant_id       UUID NOT NULL,
    equipment_id    UUID NOT NULL,
    point_name      VARCHAR(255) NOT NULL,          -- BACnet object name or Modbus register label
    point_type      VARCHAR(50) NOT NULL,           -- 'analog','binary','multistate'
    numeric_value   DECIMAL(18,6),                  -- for analog points
    boolean_value   BOOLEAN,                        -- for binary points
    text_value      VARCHAR(255),                   -- for multistate or status points
    engineering_unit VARCHAR(50)                     -- 'degF','degC','psi','cfm','percent','kW'
);

SELECT create_hypertable('equipment_telemetry', 'time',
    chunk_time_interval => INTERVAL '1 week');

CREATE INDEX idx_telemetry_equipment ON equipment_telemetry(equipment_id, time DESC);
CREATE INDEX idx_telemetry_tenant ON equipment_telemetry(tenant_id, time DESC);

ALTER TABLE equipment_telemetry SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'tenant_id, equipment_id',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('equipment_telemetry', INTERVAL '14 days');

-- ====================================================================
-- HYPERTABLE: Anomaly Scores (ML output)
-- Continuous anomaly scoring from AI models
-- ====================================================================

CREATE TABLE anomaly_scores (
    time            TIMESTAMPTZ NOT NULL,
    tenant_id       UUID NOT NULL,
    meter_id        UUID NOT NULL,
    model_name      VARCHAR(100) NOT NULL,          -- 'isolation_forest_v3','lstm_forecaster_v2'
    anomaly_score   DECIMAL(6,4) NOT NULL,          -- 0.0 = normal, 1.0 = highly anomalous
    predicted_value DECIMAL(18,6),
    actual_value    DECIMAL(18,6),
    is_anomaly      BOOLEAN NOT NULL DEFAULT false,  -- score > threshold
    features        JSONB DEFAULT '{}'               -- model input features for explainability
);

SELECT create_hypertable('anomaly_scores', 'time',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_anomaly_meter ON anomaly_scores(meter_id, time DESC);
CREATE INDEX idx_anomaly_flagged ON anomaly_scores(tenant_id, time DESC) WHERE is_anomaly = true;

ALTER TABLE anomaly_scores SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'tenant_id, meter_id',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('anomaly_scores', INTERVAL '30 days');
```

---

## Continuous Aggregates

```sql
-- ====================================================================
-- CONTINUOUS AGGREGATE: Hourly consumption per meter
-- Auto-refreshes as new readings arrive. Used for dashboards, 24/7 CFE
-- matching, and hourly emission calculations.
-- ====================================================================

CREATE MATERIALIZED VIEW hourly_consumption
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS hour,
    tenant_id,
    meter_id,
    SUM(value) AS total_value,
    MAX(demand_kw) AS peak_demand_kw,
    COUNT(*) AS reading_count,
    AVG(value) AS avg_value,
    MIN(value) AS min_value,
    MAX(value) AS max_value
FROM meter_readings
GROUP BY hour, tenant_id, meter_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('hourly_consumption',
    start_offset => INTERVAL '3 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour');

-- ====================================================================
-- CONTINUOUS AGGREGATE: Daily consumption per meter
-- Used for daily dashboards, trend analysis, and bill validation.
-- ====================================================================

CREATE MATERIALIZED VIEW daily_consumption
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS day,
    tenant_id,
    meter_id,
    SUM(value) AS total_value,
    MAX(demand_kw) AS peak_demand_kw,
    COUNT(*) AS reading_count,
    AVG(value) AS avg_value,
    MIN(value) AS min_value,
    MAX(value) AS max_value
FROM meter_readings
GROUP BY day, tenant_id, meter_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('daily_consumption',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day');

-- ====================================================================
-- CONTINUOUS AGGREGATE: Monthly consumption per meter
-- Used for bill comparison, monthly reporting, and ENERGY STAR sync.
-- ====================================================================

CREATE MATERIALIZED VIEW monthly_consumption
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 month', time) AS month,
    tenant_id,
    meter_id,
    SUM(value) AS total_value,
    MAX(demand_kw) AS peak_demand_kw,
    COUNT(*) AS reading_count
FROM meter_readings
GROUP BY month, tenant_id, meter_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('monthly_consumption',
    start_offset => INTERVAL '3 months',
    end_offset => INTERVAL '1 month',
    schedule_interval => INTERVAL '1 day');

-- ====================================================================
-- CONTINUOUS AGGREGATE: Hourly carbon emissions
-- Joins hourly consumption with grid carbon intensity for Scope 2
-- hourly matching (24/7 CFE).
-- ====================================================================

-- Note: TimescaleDB continuous aggregates do not support JOINs directly.
-- This is implemented as a scheduled query that materialises into a regular table.

CREATE TABLE hourly_emissions (
    hour            TIMESTAMPTZ NOT NULL,
    tenant_id       UUID NOT NULL,
    meter_id        UUID NOT NULL,
    building_id     UUID,
    consumption_kwh DECIMAL(18,6) NOT NULL,
    grid_region     VARCHAR(50) NOT NULL,
    emission_factor DECIMAL(10,8) NOT NULL,
    emissions_co2e_kg DECIMAL(18,6) NOT NULL,
    generation_mix  JSONB DEFAULT '{}',
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

SELECT create_hypertable('hourly_emissions', 'hour',
    chunk_time_interval => INTERVAL '1 month');

CREATE INDEX idx_hourly_emissions_meter ON hourly_emissions(meter_id, hour DESC);
CREATE INDEX idx_hourly_emissions_tenant ON hourly_emissions(tenant_id, hour DESC);

-- Scheduled job to compute hourly emissions (runs every hour)
-- This joins hourly_consumption with grid_carbon_intensity
-- SELECT create_hypertable_job(... application-level scheduled task ...)
```

---

## Utility Bills (Relational)

```sql
-- Bills are not high-frequency time-series; they are monthly documents.
-- Regular relational tables are appropriate.

CREATE TABLE utility_bills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    meter_id        UUID NOT NULL REFERENCES meters(id),
    bill_period_start DATE NOT NULL,
    bill_period_end DATE NOT NULL,
    total_consumption DECIMAL(18,6),
    peak_demand_kw  DECIMAL(12,3),
    total_cost      DECIMAL(12,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    status          VARCHAR(50) NOT NULL DEFAULT 'pending',
    line_items      JSONB NOT NULL DEFAULT '[]',
    tariff_info     JSONB NOT NULL DEFAULT '{}',
    anomaly_flags   JSONB DEFAULT '{}',
    source_document_url VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bills_tenant ON utility_bills(tenant_id);
CREATE INDEX idx_bills_meter ON utility_bills(meter_id);
CREATE INDEX idx_bills_period ON utility_bills(bill_period_start, bill_period_end);

-- Bill validation: compare bill consumption against metered readings
-- This is where the time-series and relational layers intersect
-- Example: validate bill against continuous aggregate
--
-- SELECT b.total_consumption AS billed,
--        mc.total_value AS metered,
--        ABS(b.total_consumption - mc.total_value) / NULLIF(b.total_consumption, 0) * 100 AS deviation_pct
-- FROM utility_bills b
-- JOIN monthly_consumption mc ON mc.meter_id = b.meter_id
--   AND mc.month = date_trunc('month', b.bill_period_start)
-- WHERE b.id = $1;
```

---

## Carbon & Emissions (Relational + Time-Series)

```sql
CREATE TABLE emission_factors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_name     VARCHAR(255) NOT NULL,
    commodity       VARCHAR(50) NOT NULL,
    region_code     VARCHAR(50),
    scope           VARCHAR(20) NOT NULL,
    gas_type        VARCHAR(20) NOT NULL DEFAULT 'co2e',
    factor_value    DECIMAL(18,10) NOT NULL,
    factor_unit     VARCHAR(50) NOT NULL,
    valid_from      DATE NOT NULL,
    valid_to        DATE,
    is_hourly       BOOLEAN NOT NULL DEFAULT false,
    source_metadata JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ef_lookup ON emission_factors(commodity, region_code, scope, valid_from);

-- Period-level emission summaries (monthly/quarterly/annual)
-- Computed from hourly_emissions hypertable
CREATE TABLE emission_summaries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID REFERENCES buildings(id),
    scope           VARCHAR(10) NOT NULL,
    scope_3_category SMALLINT,
    methodology     VARCHAR(50) NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    total_co2e_kg   DECIMAL(18,6) NOT NULL,
    total_co2_kg    DECIMAL(18,6),
    total_ch4_kg    DECIMAL(18,6),
    total_n2o_kg    DECIMAL(18,6),
    activity_data   JSONB NOT NULL DEFAULT '{}',
    data_quality_score SMALLINT,
    calculated_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_emission_sum_tenant ON emission_summaries(tenant_id, period_start);
CREATE INDEX idx_emission_sum_scope ON emission_summaries(scope);

-- 24/7 CFE certificate matching (relational tracking)
CREATE TABLE energy_certificates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID NOT NULL REFERENCES buildings(id),
    certificate_type VARCHAR(50) NOT NULL,
    certificate_id  VARCHAR(255) NOT NULL,
    generation_source VARCHAR(50) NOT NULL,
    generation_facility VARCHAR(255),
    vintage_start   TIMESTAMPTZ NOT NULL,
    vintage_end     TIMESTAMPTZ NOT NULL,
    quantity_kwh    DECIMAL(12,6) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'available', -- 'available','matched','retired','expired'
    matched_to_hours JSONB DEFAULT '[]',
    -- matched_to_hours example:
    -- [
    --   {"hour": "2025-06-15T14:00:00Z", "matched_kwh": 150.5},
    --   {"hour": "2025-06-15T15:00:00Z", "matched_kwh": 145.2}
    -- ]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_certs_tenant ON energy_certificates(tenant_id);
CREATE INDEX idx_certs_building ON energy_certificates(building_id);
CREATE INDEX idx_certs_status ON energy_certificates(status);
```

---

## ISO 50001, Alerts & Reports (Relational)

```sql
CREATE TABLE energy_baselines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    name            VARCHAR(255) NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    total_energy_kwh DECIMAL(18,6) NOT NULL,
    normalisation   JSONB NOT NULL DEFAULT '{}',
    is_current      BOOLEAN NOT NULL DEFAULT true,
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE energy_targets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    baseline_id     UUID REFERENCES energy_baselines(id),
    name            VARCHAR(255) NOT NULL,
    target_type     VARCHAR(50) NOT NULL,
    metric          VARCHAR(100) NOT NULL,           -- 'kWh_per_m2','kWh_per_unit','total_kWh'
    target_value    DECIMAL(18,6) NOT NULL,
    target_date     DATE NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE anomaly_alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    meter_id        UUID NOT NULL REFERENCES meters(id),
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'open',
    description     TEXT NOT NULL,
    anomaly_score   DECIMAL(6,4),
    expected_value  DECIMAL(18,6),
    actual_value    DECIMAL(18,6),
    detected_at     TIMESTAMPTZ NOT NULL,
    source_anomaly_score_time TIMESTAMPTZ,           -- links to anomaly_scores hypertable
    resolved_at     TIMESTAMPTZ,
    resolved_by     UUID REFERENCES users(id),
    resolution_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_tenant ON anomaly_alerts(tenant_id);
CREATE INDEX idx_alerts_status ON anomaly_alerts(status);
CREATE INDEX idx_alerts_detected ON anomaly_alerts(detected_at DESC);

CREATE TABLE reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    report_type     VARCHAR(50) NOT NULL,
    title           VARCHAR(255) NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    config          JSONB NOT NULL DEFAULT '{}',
    report_data     JSONB,
    generated_at    TIMESTAMPTZ,
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID,
    changes         JSONB NOT NULL DEFAULT '{}',
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_tenant ON audit_log(tenant_id, created_at DESC);
```

---

## Example Queries

### Energy consumption for a building over the last 30 days (hourly)
```sql
SELECT hc.hour,
       m.name AS meter_name,
       m.commodity,
       hc.total_value,
       m.unit_of_measure
FROM hourly_consumption hc
JOIN meters m ON m.id = hc.meter_id
WHERE hc.tenant_id = $1
  AND m.building_id = $2
  AND hc.hour >= now() - INTERVAL '30 days'
ORDER BY hc.hour DESC;
```

### Peak demand analysis with time_bucket
```sql
SELECT time_bucket('1 day', time) AS day,
       MAX(demand_kw) AS peak_demand_kw,
       AVG(value) AS avg_consumption
FROM meter_readings
WHERE tenant_id = $1
  AND meter_id = $2
  AND time >= '2025-06-01'
  AND time < '2025-07-01'
GROUP BY day
ORDER BY day;
```

### Consumption vs. weather correlation
```sql
SELECT dc.day,
       dc.total_value AS consumption_kwh,
       AVG(wo.temperature_c) AS avg_temp_c,
       SUM(wo.heating_degree_hours) AS hdd,
       SUM(wo.cooling_degree_hours) AS cdd
FROM daily_consumption dc
JOIN meters m ON m.id = dc.meter_id
JOIN buildings b ON b.id = m.building_id
JOIN sites s ON s.id = b.site_id
JOIN weather_observations wo ON wo.station_id = s.attributes->>'weather_station_id'
  AND wo.time >= dc.day
  AND wo.time < dc.day + INTERVAL '1 day'
WHERE dc.tenant_id = $1
  AND m.building_id = $2
  AND dc.day >= '2025-01-01'
  AND dc.day < '2026-01-01'
GROUP BY dc.day, dc.total_value
ORDER BY dc.day;
```

### 24/7 CFE hourly matching score
```sql
SELECT hc.hour,
       hc.total_value AS consumption_kwh,
       gci.emission_factor AS grid_ef,
       COALESCE(ec.matched_kwh, 0) AS matched_kwh,
       CASE WHEN hc.total_value > 0
            THEN LEAST(COALESCE(ec.matched_kwh, 0) / hc.total_value, 1.0)
            ELSE 1.0
       END AS cfe_score
FROM hourly_consumption hc
LEFT JOIN grid_carbon_intensity gci ON gci.region_code = $3
  AND gci.time = hc.hour
LEFT JOIN LATERAL (
    SELECT SUM((match->>'matched_kwh')::numeric) AS matched_kwh
    FROM energy_certificates c,
         jsonb_array_elements(c.matched_to_hours) AS match
    WHERE c.building_id = $2
      AND c.tenant_id = $1
      AND (match->>'hour')::timestamptz = hc.hour
) ec ON true
WHERE hc.tenant_id = $1
  AND hc.meter_id = $4
  AND hc.hour >= '2025-06-01'
  AND hc.hour < '2025-07-01'
ORDER BY hc.hour;
```

### Detect consumption anomalies using moving average
```sql
-- Find readings that deviate more than 2 standard deviations from
-- the 7-day moving average for the same hour of day
WITH hourly_stats AS (
    SELECT time,
           value,
           AVG(value) OVER (
               PARTITION BY meter_id, EXTRACT(hour FROM time)
               ORDER BY time
               ROWS BETWEEN 168 PRECEDING AND 1 PRECEDING  -- 7 days * 24 hours
           ) AS moving_avg,
           STDDEV(value) OVER (
               PARTITION BY meter_id, EXTRACT(hour FROM time)
               ORDER BY time
               ROWS BETWEEN 168 PRECEDING AND 1 PRECEDING
           ) AS moving_stddev
    FROM meter_readings
    WHERE tenant_id = $1
      AND meter_id = $2
      AND time >= now() - INTERVAL '30 days'
)
SELECT time, value, moving_avg, moving_stddev,
       (value - moving_avg) / NULLIF(moving_stddev, 0) AS z_score
FROM hourly_stats
WHERE ABS(value - moving_avg) > 2 * NULLIF(moving_stddev, 0)
ORDER BY time DESC;
```

### Compression statistics
```sql
SELECT hypertable_name,
       pg_size_pretty(before_compression_total_bytes) AS before,
       pg_size_pretty(after_compression_total_bytes) AS after,
       ROUND((1 - after_compression_total_bytes::numeric / 
              NULLIF(before_compression_total_bytes, 0)) * 100, 1) AS compression_pct
FROM hypertable_compression_stats('meter_readings');
```

---

## Table Count Summary

| Category | Tables | Type | Notes |
|----------|--------|------|-------|
| Organisation & Tenancy | 2 | Regular | tenants, users |
| Sites & Buildings | 2 | Regular | sites, buildings |
| Meters | 1 | Regular | meters (metadata) |
| Meter Readings | 1 | Hypertable | meter_readings — primary time-series |
| Weather | 1 | Hypertable | weather_observations |
| Grid Carbon | 1 | Hypertable | grid_carbon_intensity |
| DR Signals | 1 | Hypertable | dr_signals |
| Equipment Telemetry | 1 | Hypertable | equipment_telemetry |
| Anomaly Scores | 1 | Hypertable | anomaly_scores (ML output) |
| Hourly Emissions | 1 | Hypertable | hourly_emissions (computed) |
| Continuous Aggregates | 3 | Mat. View | hourly, daily, monthly consumption |
| Utility Bills | 1 | Regular | utility_bills |
| Emission Factors & Summaries | 3 | Regular | emission_factors, emission_summaries, energy_certificates |
| ISO 50001 | 2 | Regular | energy_baselines, energy_targets |
| Alerts & Reports | 2 | Regular | anomaly_alerts, reports |
| Audit Log | 1 | Regular | audit_log |
| **Total** | **24** | | 7 hypertables + 3 continuous aggregates + 14 regular tables |

---

## Key Design Decisions

1. **TimescaleDB hypertables for all high-frequency data.** Meter readings, weather observations, grid carbon intensity, equipment telemetry, DR signals, and anomaly scores are all time-series data that benefit from automatic partitioning (chunks), columnar compression, and continuous aggregation. Regular PostgreSQL tables handle everything else.

2. **1-week chunk interval for meter readings, 1-month for lower-frequency data.** With 500 meters at 15-minute intervals, each week generates ~3.4 million rows. Weekly chunks keep individual partition sizes manageable for maintenance operations (compression, backup, archival) while being large enough to avoid excessive chunk count.

3. **Compression with `segmentby = 'tenant_id, meter_id'`** ensures that compressed chunks maintain fast filtering on the most common query dimensions. A query for "meter X, last 7 days" only decompresses the relevant segments within matching chunks. 30-day compression lag balances query performance for recent data against storage savings for older data.

4. **Three tiers of continuous aggregates (hourly, daily, monthly)** pre-compute the most common dashboard queries. The hourly aggregate is the workhorse: it feeds 24/7 CFE matching, hourly emission calculations, and real-time dashboards. Daily and monthly aggregates feed trend analysis, bill validation, and ENERGY STAR sync. Continuous aggregates refresh automatically as new data arrives.

5. **Weather observations as a first-class hypertable** rather than an external lookup. Energy normalisation (degree days, weather-adjusted consumption) is a core analytical operation. Co-locating weather data in the same TimescaleDB instance enables efficient JOINs with consumption data in time-bucket queries.

6. **Grid carbon intensity hypertable enables hourly Scope 2 calculations.** The emerging GHG Protocol Scope 2 revision requires hourly matching of consumption to generation. By storing hourly grid emission factors as a time-series, the platform can compute location-based Scope 2 emissions at hourly granularity and support 24/7 CFE score calculations.

7. **Equipment telemetry hypertable captures raw BACnet/Modbus sensor data** separately from meter readings. This distinction matters: meter readings are the energy consumption values used for billing and carbon calculations; equipment telemetry is the operational data (temperatures, pressures, status flags) used for fault detection and HVAC optimisation. Different retention policies apply (telemetry may compress more aggressively).

8. **Anomaly scores as a hypertable** makes the AI/ML output queryable alongside the source data. An anomaly detection model writes a score for every reading; the hypertable captures this continuously. The `is_anomaly` partial index (`WHERE is_anomaly = true`) provides fast access to flagged readings without scanning the full table.

9. **Utility bills remain regular relational tables** because they are low-volume (one per meter per month), document-like (line items, tariff details), and workflow-oriented (status transitions from pending to approved). Time-series storage adds no benefit for this data shape.

10. **The `hourly_emissions` table bridges time-series and carbon accounting.** It is populated by a scheduled job that JOINs `hourly_consumption` (continuous aggregate) with `grid_carbon_intensity` (hypertable) and `emission_factors` (relational). This pre-computed table makes emission dashboards, CFE score calculations, and CSRD reporting queries fast without requiring real-time JOINs across hypertables and regular tables.
