# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Energy Management System · Created: 2026-05-22

## Philosophy

This model uses a hybrid approach: core structural entities (sites, buildings, meters, bills) are relational tables with typed columns and foreign keys, while variable, jurisdiction-specific, and rapidly evolving attributes are stored in JSONB columns. The result is a schema with fewer tables than a fully normalized model, faster development velocity, and native support for the attribute variation that is endemic to multi-region energy management.

Energy management platforms face a fundamental tension: a meter in Germany has different regulatory metadata than a meter in Texas, buildings in the EU require CSRD-specific attributes that US buildings do not, and emission factor methodologies vary by reporting framework. A fully normalized model handles this with nullable columns (wasting space and clarity) or with entity-attribute-value tables (losing type safety). JSONB columns solve this elegantly: the structural skeleton is relational, but the flesh adapts per jurisdiction, per commodity, and per tenant configuration.

This is the pattern used by modern API-first platforms like Facilio and by SaaS products that serve diverse markets. PostgreSQL's GIN indexes on JSONB columns provide query performance comparable to regular columns for the most common access patterns, while `jsonb_path_query` and containment operators (`@>`) enable flexible filtering without schema migrations.

**Best for:** Rapid MVP development, multi-region deployments with jurisdiction-specific requirements, and teams that expect the data model to evolve frequently in the first 2-3 years.

**Trade-offs:**
- (+) Fewer tables (roughly half the normalized model) — faster to develop and maintain
- (+) Adding new attributes requires no schema migration — just document the JSONB key
- (+) Multi-region attribute variation handled naturally without nullable column sprawl
- (+) PostgreSQL GIN indexes on JSONB provide good query performance
- (+) API responses can include JSONB fields directly — less ORM mapping
- (-) JSONB fields are not self-documenting at the database level — requires application-layer validation and documentation
- (-) No referential integrity within JSONB — foreign key relationships in JSON are not enforced by the database
- (-) Complex JSONB queries can be slower than equivalent indexed column queries for analytical workloads
- (-) Schema drift risk: different tenants may store different JSONB structures without enforcement
- (-) Harder for auditors to verify data completeness when fields are in JSONB rather than explicit columns

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 50001:2018 | Core compliance entities (baselines, EnPIs, objectives) are relational tables. ISO 50001 clause-specific metadata stored in JSONB `compliance_data` fields, allowing different clause versions to coexist. |
| GHG Protocol | Emission calculations are relational with typed columns for Scope, methodology, and CO2e values. Methodology-specific parameters (e.g., market-based instrument details, Scope 3 category-specific inputs) stored in JSONB `calculation_params`. |
| ENERGY STAR Portfolio Manager | Property and meter sync modelled relationally. Portfolio Manager's variable property-use details (number of workers, weekly operating hours, percent heated) stored in JSONB `use_details` — matching the API's own flexible attribute structure. |
| IEC 61970 CIM | Asset containment hierarchy is relational. CIM-specific metadata (connectivity nodes, topological nodes) stored in JSONB for sites that integrate with utility SCADA. |
| BACnet / Modbus | Device configuration stored in JSONB `protocol_config` on the meter table — supports BACnet, Modbus, MQTT, OPC-UA, and future protocols without new columns. |
| OpenADR 2.0 | Demand response events are relational. OpenADR-specific signal intervals and report payloads stored in JSONB `signal_payload` to accommodate the full richness of the OpenADR XML schema. |
| NAESB ESPI (Green Button) | Green Button subscription metadata and interval block quality flags stored in JSONB, accommodating variations across utility implementations of the ESPI standard. |
| EU CSRD / ESRS | CSRD disclosure requirements vary by ESRS topic. Double-materiality assessment data stored in JSONB `materiality_data`, allowing the schema to accommodate ESRS E1-E5, S1-S4, and G1 without dedicated columns for each. |

---

## Core Entities

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "default_currency": "EUR",
    --   "default_timezone": "Europe/Berlin",
    --   "enabled_modules": ["carbon","demand_response","iso50001"],
    --   "custom_fields_schema": { ... JSON Schema for tenant-specific fields ... }
    -- }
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
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example:
    -- ["sites:read","sites:write","bills:approve","reports:export","carbon:calculate"]
    preferences     JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users(tenant_id);
```

---

## Sites & Buildings

```sql
CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    site_code       VARCHAR(50),
    country_code    CHAR(2) NOT NULL,               -- ISO 3166-1 alpha-2
    timezone        VARCHAR(50) NOT NULL,
    location        JSONB NOT NULL DEFAULT '{}',
    -- location example:
    -- {
    --   "address_line1": "100 Main St",
    --   "address_line2": "Suite 200",
    --   "city": "Boston",
    --   "state_province": "MA",
    --   "postal_code": "02101",
    --   "latitude": 42.3601,
    --   "longitude": -71.0589
    -- }
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example (varies by jurisdiction/use case):
    -- {
    --   "gross_floor_area_m2": 15000,
    --   "year_built": 2005,
    --   "primary_use": "Office",
    --   "occupancy": 500,
    --   "weather_station_id": "KBOS",
    --   "climate_zone": "5A",
    --   "eu_ets_installation_id": "EU-12345",    -- EU-specific
    --   "nabers_rating": 4.5,                     -- Australia-specific
    --   "energy_star_property_id": 123456         -- US-specific
    -- }
    tags            TEXT[] DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sites_tenant ON sites(tenant_id);
CREATE INDEX idx_sites_country ON sites(country_code);
CREATE INDEX idx_sites_attributes ON sites USING GIN (attributes);
CREATE INDEX idx_sites_tags ON sites USING GIN (tags);

CREATE TABLE buildings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    name            VARCHAR(255) NOT NULL,
    building_code   VARCHAR(50),
    primary_use     VARCHAR(100),
    attributes      JSONB NOT NULL DEFAULT '{}',
    -- attributes example:
    -- {
    --   "gross_floor_area_m2": 5000,
    --   "conditioned_area_m2": 4500,
    --   "floors_above_grade": 4,
    --   "floors_below_grade": 1,
    --   "year_built": 2010,
    --   "year_renovated": 2022,
    --   "weekly_operating_hours": 60,
    --   "number_of_workers": 200,
    --   "percent_heated": 90,
    --   "percent_cooled": 95,
    --   "leed_certification": "Gold",
    --   "breeam_rating": "Excellent"
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_buildings_tenant ON buildings(tenant_id);
CREATE INDEX idx_buildings_site ON buildings(site_id);
CREATE INDEX idx_buildings_attributes ON buildings USING GIN (attributes);
```

---

## Meters & Readings

```sql
CREATE TABLE meters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID REFERENCES buildings(id),
    parent_meter_id UUID REFERENCES meters(id),     -- for sub-metering hierarchy
    name            VARCHAR(255) NOT NULL,
    meter_code      VARCHAR(100),
    commodity       VARCHAR(50) NOT NULL,
    meter_type      VARCHAR(50) NOT NULL,
    unit_of_measure VARCHAR(30) NOT NULL,
    protocol_config JSONB NOT NULL DEFAULT '{}',
    -- protocol_config example (BACnet):
    -- {
    --   "protocol": "bacnet",
    --   "device_instance": 1001,
    --   "object_type": "analog_input",
    --   "object_instance": 1,
    --   "ip_address": "192.168.1.100",
    --   "polling_interval_seconds": 300,
    --   "cov_increment": 0.5
    -- }
    -- protocol_config example (Modbus):
    -- {
    --   "protocol": "modbus_tcp",
    --   "ip_address": "192.168.1.101",
    --   "port": 502,
    --   "slave_id": 1,
    --   "register_address": 40001,
    --   "register_count": 2,
    --   "data_type": "float32",
    --   "byte_order": "big_endian"
    -- }
    -- protocol_config example (Green Button):
    -- {
    --   "protocol": "green_button",
    --   "subscription_id": "sub-abc-123",
    --   "usage_point_id": "up-456",
    --   "service_category": "electricity"
    -- }
    utility_info    JSONB NOT NULL DEFAULT '{}',
    -- utility_info example:
    -- {
    --   "account_number": "ACCT-12345",
    --   "provider_name": "National Grid",
    --   "service_address": "100 Main St, Boston, MA",
    --   "rate_schedule": "SC-9 Rate II"
    -- }
    multiplier      DECIMAL(10,4) NOT NULL DEFAULT 1.0,
    is_demand_meter BOOLEAN NOT NULL DEFAULT false,
    interval_seconds INTEGER,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_meters_tenant ON meters(tenant_id);
CREATE INDEX idx_meters_building ON meters(building_id);
CREATE INDEX idx_meters_commodity ON meters(commodity);
CREATE INDEX idx_meters_protocol ON meters USING GIN (protocol_config);

-- Meter readings: high-volume table, partitioned by time
-- In production, convert to a hypertable (TimescaleDB) or use native PostgreSQL
-- range partitioning on reading_timestamp
CREATE TABLE meter_readings (
    id              UUID DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    meter_id        UUID NOT NULL,
    reading_timestamp TIMESTAMPTZ NOT NULL,
    value           DECIMAL(18,6) NOT NULL,
    demand_kw       DECIMAL(12,3),
    quality         VARCHAR(20) NOT NULL DEFAULT 'actual',
    source          VARCHAR(50) NOT NULL,
    metadata        JSONB DEFAULT '{}',
    -- metadata example:
    -- {
    --   "green_button_quality": "validated",
    --   "power_factor": 0.92,
    --   "voltage_l1": 120.1,
    --   "voltage_l2": 120.3,
    --   "current_a": 45.2,
    --   "frequency_hz": 60.01
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (id, reading_timestamp)
) PARTITION BY RANGE (reading_timestamp);

-- Create monthly partitions (example for 2026)
CREATE TABLE meter_readings_2026_01 PARTITION OF meter_readings
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE meter_readings_2026_02 PARTITION OF meter_readings
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... continue for each month

CREATE INDEX idx_readings_meter_time ON meter_readings(meter_id, reading_timestamp DESC);
CREATE INDEX idx_readings_tenant_time ON meter_readings(tenant_id, reading_timestamp DESC);
```

---

## Utility Bills & Tariffs

```sql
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
    -- line_items example:
    -- [
    --   {"name": "Energy Charge - On Peak", "quantity": 12500, "unit": "kWh", "rate": 0.12, "amount": 1500.00},
    --   {"name": "Energy Charge - Off Peak", "quantity": 8000, "unit": "kWh", "rate": 0.08, "amount": 640.00},
    --   {"name": "Demand Charge", "quantity": 150, "unit": "kW", "rate": 12.50, "amount": 1875.00},
    --   {"name": "Fixed Monthly Charge", "quantity": 1, "unit": "month", "rate": 45.00, "amount": 45.00},
    --   {"name": "Renewable Energy Surcharge", "quantity": 20500, "unit": "kWh", "rate": 0.005, "amount": 102.50},
    --   {"name": "State Tax", "quantity": null, "unit": "percent", "rate": 0.06, "amount": 249.75}
    -- ]
    tariff_info     JSONB NOT NULL DEFAULT '{}',
    -- tariff_info example:
    -- {
    --   "tariff_name": "SC-9 Rate II TOU",
    --   "rate_structure": "time_of_use",
    --   "tou_periods": {
    --     "on_peak": {"hours": "10:00-18:00", "days": "Mon-Fri", "rate_kwh": 0.12},
    --     "off_peak": {"hours": "18:00-10:00", "days": "all", "rate_kwh": 0.08}
    --   },
    --   "demand_rate_kw": 12.50,
    --   "season": "summer"
    -- }
    anomaly_flags   JSONB DEFAULT '{}',
    -- anomaly_flags example:
    -- {
    --   "consumption_spike": true,
    --   "spike_pct": 45.2,
    --   "expected_consumption": 14000,
    --   "rate_change_detected": false,
    --   "duplicate_bill_warning": false
    -- }
    source_document_url VARCHAR(500),
    statement_date  DATE,
    due_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bills_tenant ON utility_bills(tenant_id);
CREATE INDEX idx_bills_meter ON utility_bills(meter_id);
CREATE INDEX idx_bills_period ON utility_bills(bill_period_start, bill_period_end);
CREATE INDEX idx_bills_status ON utility_bills(status);
```

---

## Carbon & Emissions

```sql
CREATE TABLE emission_factors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_name     VARCHAR(255) NOT NULL,          -- 'EPA eGRID 2024','DEFRA 2025','Climatiq'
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
    -- source_metadata example:
    -- {
    --   "publisher": "US EPA",
    --   "version": "eGRID 2024",
    --   "publication_date": "2025-01-15",
    --   "url": "https://www.epa.gov/egrid",
    --   "subregion": "NEWE",
    --   "generation_mix": {"coal": 0.01, "gas": 0.48, "nuclear": 0.31, "renewable": 0.20}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ef_lookup ON emission_factors(commodity, region_code, scope, valid_from);

CREATE TABLE emission_calculations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID REFERENCES buildings(id),
    meter_id        UUID REFERENCES meters(id),
    scope           VARCHAR(10) NOT NULL,
    scope_3_category SMALLINT,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    emissions_co2e_kg DECIMAL(18,6) NOT NULL,
    methodology     VARCHAR(50) NOT NULL,
    emission_factor_id UUID REFERENCES emission_factors(id),
    calculation_params JSONB NOT NULL DEFAULT '{}',
    -- calculation_params example (Scope 2, market-based):
    -- {
    --   "activity_data_value": 20500,
    --   "activity_data_unit": "kWh",
    --   "emissions_co2_kg": 8200.00,
    --   "emissions_ch4_kg": 12.30,
    --   "emissions_n2o_kg": 2.05,
    --   "data_quality_score": 3,
    --   "instrument_type": "REC",
    --   "instrument_id": "REC-2025-MA-001",
    --   "residual_mix_applied": true,
    --   "hourly_matched": false
    -- }
    -- calculation_params example (Scope 3, category 6 - business travel):
    -- {
    --   "activity_data_value": 125000,
    --   "activity_data_unit": "passenger_km",
    --   "travel_mode": "air_short_haul",
    --   "emissions_co2_kg": 17500.00,
    --   "data_quality_score": 2,
    --   "source": "travel_booking_system",
    --   "calculation_method": "distance_based"
    -- }
    calculated_by   UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_emissions_tenant_period ON emission_calculations(tenant_id, period_start, period_end);
CREATE INDEX idx_emissions_scope ON emission_calculations(scope);
CREATE INDEX idx_emissions_building ON emission_calculations(building_id);

-- 24/7 CFE hourly matching (GHG Protocol Scope 2 revision)
CREATE TABLE hourly_carbon_matching (
    id              UUID DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    building_id     UUID NOT NULL,
    hour_timestamp  TIMESTAMPTZ NOT NULL,
    consumption_kwh DECIMAL(12,6) NOT NULL,
    grid_emission_factor DECIMAL(10,8),             -- kg CO2e/kWh for this hour
    certificate_data JSONB DEFAULT '{}',
    -- certificate_data example:
    -- {
    --   "matched": true,
    --   "certificate_type": "GO",
    --   "certificate_id": "GO-2025-DE-WIND-123456",
    --   "generation_source": "wind",
    --   "generation_facility": "North Sea Wind Farm Alpha",
    --   "matched_kwh": 150.5,
    --   "residual_kwh": 0,
    --   "cfe_score": 1.0
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (id, hour_timestamp)
) PARTITION BY RANGE (hour_timestamp);

CREATE INDEX idx_hourly_carbon_tenant ON hourly_carbon_matching(tenant_id, hour_timestamp);
```

---

## ISO 50001 & Energy Performance

```sql
CREATE TABLE energy_programmes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    programme_type  VARCHAR(50) NOT NULL,           -- 'iso50001','internal','regulatory'
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example (ISO 50001):
    -- {
    --   "energy_policy_url": "/docs/energy-policy-v3.pdf",
    --   "management_representative": "uuid-of-user",
    --   "certification_body": "TUV SUD",
    --   "certification_date": "2024-06-15",
    --   "next_audit_date": "2025-06-15",
    --   "scope_description": "All buildings within Boston campus"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE energy_baselines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    programme_id    UUID NOT NULL REFERENCES energy_programmes(id),
    name            VARCHAR(255) NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    total_energy_kwh DECIMAL(18,6) NOT NULL,
    normalisation   JSONB NOT NULL DEFAULT '{}',
    -- normalisation example:
    -- {
    --   "method": "regression",
    --   "variables": [
    --     {"name": "heating_degree_days", "coefficient": 125.4, "baseline_value": 4200},
    --     {"name": "cooling_degree_days", "coefficient": 89.2, "baseline_value": 1100},
    --     {"name": "production_units", "coefficient": 0.85, "baseline_value": 50000}
    --   ],
    --   "r_squared": 0.94,
    --   "adjusted_baseline_kwh": 2150000
    -- }
    is_current      BOOLEAN NOT NULL DEFAULT true,
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE energy_targets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    programme_id    UUID NOT NULL REFERENCES energy_programmes(id),
    baseline_id     UUID REFERENCES energy_baselines(id),
    name            VARCHAR(255) NOT NULL,
    target_type     VARCHAR(50) NOT NULL,           -- 'enpi','absolute_reduction','intensity_reduction'
    target_config   JSONB NOT NULL,
    -- target_config example:
    -- {
    --   "metric": "kWh_per_m2",
    --   "baseline_value": 180.5,
    --   "target_value": 162.5,
    --   "reduction_pct": 10.0,
    --   "target_year": 2027,
    --   "interim_milestones": [
    --     {"year": 2025, "target_value": 175.0},
    --     {"year": 2026, "target_value": 168.0}
    --   ]
    -- }
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    responsible_user_id UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE energy_actions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    target_id       UUID REFERENCES energy_targets(id),
    building_id     UUID REFERENCES buildings(id),
    title           VARCHAR(255) NOT NULL,
    action_type     VARCHAR(100) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'proposed',
    financials      JSONB NOT NULL DEFAULT '{}',
    -- financials example:
    -- {
    --   "estimated_cost": 125000,
    --   "estimated_annual_savings_kwh": 85000,
    --   "estimated_annual_savings_cost": 10200,
    --   "payback_years": 12.3,
    --   "irr_pct": 8.2,
    --   "npv": 15000,
    --   "discount_rate": 0.06,
    --   "incentives_available": 25000,
    --   "net_cost_after_incentives": 100000
    -- }
    verification    JSONB DEFAULT '{}',
    -- verification example:
    -- {
    --   "method": "IPMVP_Option_C",
    --   "verified_savings_kwh": 78000,
    --   "verification_period_start": "2025-07-01",
    --   "verification_period_end": "2026-06-30",
    --   "verified_by": "uuid-of-user",
    --   "m_and_v_report_url": "/docs/mv-led-retrofit-2026.pdf"
    -- }
    start_date      DATE,
    completion_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_actions_tenant ON energy_actions(tenant_id);
CREATE INDEX idx_actions_target ON energy_actions(target_id);
```

---

## Demand Response

```sql
CREATE TABLE demand_response_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID REFERENCES buildings(id),
    event_source    VARCHAR(50) NOT NULL,           -- 'openadr','utility_api','manual'
    event_status    VARCHAR(50) NOT NULL,
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    target_reduction_kw DECIMAL(12,3),
    actual_reduction_kw DECIMAL(12,3),
    opt_status      VARCHAR(20),
    signal_data     JSONB NOT NULL DEFAULT '{}',
    -- signal_data example (OpenADR 2.0b):
    -- {
    --   "event_id": "evt-2025-dr-001",
    --   "vtn_id": "vtn-utility-abc",
    --   "ven_id": "ven-building-123",
    --   "signal_name": "ELECTRICITY_PRICE",
    --   "signal_type": "price",
    --   "intervals": [
    --     {"start": "2025-07-15T14:00:00Z", "duration_minutes": 60, "value": 0.85, "unit": "USD/kWh"},
    --     {"start": "2025-07-15T15:00:00Z", "duration_minutes": 60, "value": 1.20, "unit": "USD/kWh"},
    --     {"start": "2025-07-15T16:00:00Z", "duration_minutes": 60, "value": 0.65, "unit": "USD/kWh"}
    --   ],
    --   "notification_time": "2025-07-15T12:00:00Z",
    --   "ramp_up_minutes": 30,
    --   "recovery_minutes": 15,
    --   "programme_name": "Summer Peak Shaving"
    -- }
    response_actions JSONB DEFAULT '[]',
    -- response_actions example:
    -- [
    --   {"action": "hvac_setpoint_raise", "equipment_id": "uuid", "from": 72, "to": 76, "unit": "F"},
    --   {"action": "ev_charging_pause", "equipment_id": "uuid", "duration_minutes": 120},
    --   {"action": "battery_discharge", "equipment_id": "uuid", "dispatch_kw": 50}
    -- ]
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dr_events_tenant ON demand_response_events(tenant_id);
CREATE INDEX idx_dr_events_time ON demand_response_events(start_time, end_time);
```

---

## Anomalies & Alerts

```sql
CREATE TABLE anomalies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    entity_type     VARCHAR(50) NOT NULL,           -- 'meter','building','equipment','bill'
    entity_id       UUID NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'open',
    description     TEXT NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "detection_method": "isolation_forest",
    --   "model_version": "v3.2",
    --   "expected_value": 14500,
    --   "actual_value": 21200,
    --   "deviation_pct": 46.2,
    --   "confidence": 0.94,
    --   "contributing_factors": [
    --     "weather_deviation",
    --     "occupancy_change"
    --   ],
    --   "similar_anomalies": ["uuid-1", "uuid-2"],
    --   "recommended_action": "Check AHU-3 economizer damper position"
    -- }
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ,
    resolved_by     UUID REFERENCES users(id),
    resolution_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_tenant ON anomalies(tenant_id);
CREATE INDEX idx_anomalies_entity ON anomalies(entity_type, entity_id);
CREATE INDEX idx_anomalies_status ON anomalies(status);
CREATE INDEX idx_anomalies_detected ON anomalies(detected_at DESC);
```

---

## Reports & Audit

```sql
CREATE TABLE reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    report_type     VARCHAR(50) NOT NULL,
    title           VARCHAR(255) NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "framework": "csrd_esrs_e1",
    --   "materiality_assessment": {
    --     "climate_change_mitigation": "material",
    --     "climate_change_adaptation": "material",
    --     "energy": "material"
    --   },
    --   "scope_buildings": ["uuid-1", "uuid-2"],
    --   "scope_3_categories_included": [1, 3, 5, 6, 7],
    --   "base_year": 2020,
    --   "target_year": 2030,
    --   "external_submission": {
    --     "platform": "cdp",
    --     "submission_id": "CDP-2025-ACME-001",
    --     "submitted_at": "2025-07-31T23:59:00Z"
    --   }
    -- }
    report_data     JSONB,
    generated_at    TIMESTAMPTZ,
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_reports_tenant ON reports(tenant_id);
CREATE INDEX idx_reports_type ON reports(report_type);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(50) NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID,
    changes         JSONB NOT NULL DEFAULT '{}',
    -- changes example:
    -- {
    --   "old": {"status": "pending", "total_cost": 4100.00},
    --   "new": {"status": "validated", "total_cost": 4162.50},
    --   "reason": "Corrected demand charge calculation"
    -- }
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_tenant_time ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Example Queries

### Find all sites with gross floor area > 10,000 m2 in Germany
```sql
SELECT id, name, attributes->>'gross_floor_area_m2' AS area_m2
FROM sites
WHERE tenant_id = $1
  AND country_code = 'DE'
  AND (attributes->>'gross_floor_area_m2')::numeric > 10000;
```

### Find all meters using BACnet protocol
```sql
SELECT m.id, m.name, m.protocol_config->>'device_instance' AS bacnet_device
FROM meters m
WHERE m.tenant_id = $1
  AND m.protocol_config->>'protocol' = 'bacnet';
```

### Aggregate bill line items to find total demand charges
```sql
SELECT m.name AS meter_name,
       SUM((item->>'amount')::numeric) AS total_demand_charges
FROM utility_bills b
JOIN meters m ON m.id = b.meter_id,
     jsonb_array_elements(b.line_items) AS item
WHERE b.tenant_id = $1
  AND b.bill_period_start >= '2025-01-01'
  AND item->>'name' ILIKE '%demand%'
GROUP BY m.name
ORDER BY total_demand_charges DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Tenancy | 2 | tenants, users |
| Sites & Buildings | 2 | sites, buildings — attributes in JSONB replace systems/equipment tables |
| Meters & Readings | 2 | meters (with protocol_config JSONB), meter_readings (partitioned) |
| Utility Bills & Tariffs | 1 | utility_bills — line items and tariff info in JSONB |
| Carbon & Emissions | 3 | emission_factors, emission_calculations, hourly_carbon_matching |
| ISO 50001 & Performance | 4 | energy_programmes, energy_baselines, energy_targets, energy_actions |
| Demand Response | 1 | demand_response_events — OpenADR signal data in JSONB |
| Anomalies & Alerts | 1 | anomalies — detection details in JSONB |
| Reports & Audit | 2 | reports, audit_log |
| **Total** | **18** | ~40% fewer tables than normalized model |

---

## Key Design Decisions

1. **JSONB for variable attributes, relational for structural relationships.** The dividing line is clear: if a field defines identity or a relationship (tenant_id, building_id, commodity, scope), it is a typed column. If a field varies by jurisdiction, protocol, methodology, or tenant configuration, it is JSONB.

2. **Protocol configuration as JSONB on the meter table** eliminates separate tables for BACnet devices, Modbus registers, MQTT topics, and Green Button subscriptions. A single `protocol_config` column accommodates any protocol with documented examples, and new protocols require zero schema changes.

3. **Utility bill line items stored as a JSONB array** instead of a separate `bill_line_items` table. This matches how bills are received (as a document with variable charges) and simplifies the bill ingestion pipeline. The trade-off is that cross-bill line-item queries use `jsonb_array_elements`, which is slightly slower than a dedicated table but acceptable for the query frequency.

4. **Tariff modelling embedded in bills rather than separate tariff tables.** The normalized model maintains a full tariff library; this model captures the tariff structure at bill time. This is simpler for MVP but means tariff-based forecasting requires additional logic to extract patterns from historical bill JSONB.

5. **GIN indexes on all JSONB columns** ensure that common query patterns (`protocol_config->>'protocol'`, `attributes->>'gross_floor_area_m2'`) perform well. For high-selectivity JSONB queries, expression indexes (e.g., `CREATE INDEX ON meters ((protocol_config->>'protocol'))`) can be added.

6. **Site `attributes` JSONB replaces the normalized model's `systems` and `equipment` tables for the MVP.** Equipment-level tracking can be added later as relational tables if maintenance/CMMS integration becomes a priority (per the Facilio pattern). For the initial deployment, building-level metering is sufficient.

7. **Application-layer JSON Schema validation** compensates for the loss of database-level type enforcement. The `tenants.config` column includes a `custom_fields_schema` key that defines the expected JSONB structure per tenant, validated at the API layer using JSON Schema (Draft 2020-12).

8. **Partitioned meter readings and hourly carbon matching tables** use native PostgreSQL range partitioning on timestamp columns. In a TimescaleDB deployment, these would be converted to hypertables for automatic partition management and compression.

9. **OpenADR signal data stored as structured JSONB** preserves the full richness of demand response events (interval-level pricing, signal types, signal payloads) without modelling every OpenADR XML element as a relational column. This accommodates both OpenADR 2.0b and the emerging 3.0 specification.

10. **~40% fewer tables than the normalized model** translates to faster MVP delivery, simpler ORM mappings, and a smaller cognitive load for developers. The trade-off is shifted complexity: data validation moves from the database to the application layer, and some analytical queries require JSONB operators instead of simple JOINs.
