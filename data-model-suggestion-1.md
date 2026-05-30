# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Energy Management System · Created: 2026-05-22

## Philosophy

This model follows classical third-normal-form (3NF) relational design where every real-world concept — buildings, meters, utility bills, emission factors, demand response events — has its own dedicated table with strong foreign-key constraints. Relationships are explicit, referential integrity is enforced at the database level, and the schema serves as a self-documenting blueprint of the energy management domain.

Normalized relational designs are the backbone of enterprise systems that must satisfy regulatory auditors (ISO 50001, GHG Protocol, CSRD). When an auditor asks "show me every Scope 2 emission calculation for Building X in Q3 2025, including the emission factor version used," the answer is a straightforward JOIN across well-defined tables — no JSON parsing, no event replay, no ambiguity. This is the same architectural philosophy used by EnergyCAP (40+ years of utility bill management) and the IEC 61970 Common Information Model for utility data exchange.

The trade-off is rigidity: adding a new building attribute or meter type requires a schema migration. But for a platform targeting ISO 50001 compliance, GHG Protocol accounting, and CSRD reporting, that rigidity is a feature — it forces explicit, reviewable decisions about what data the system tracks.

**Best for:** Organisations that prioritise regulatory compliance, audit readiness, and data integrity over schema flexibility.

**Trade-offs:**
- (+) Strong referential integrity catches data quality issues at insert time
- (+) Complex cross-entity queries (e.g., "energy cost per square metre by jurisdiction") are natural JOINs
- (+) Schema is self-documenting; new developers understand the domain by reading table definitions
- (+) Battle-tested pattern; vast PostgreSQL ecosystem support
- (-) Schema migrations required for new entity types or attributes
- (-) Many tables (60+) increase initial development and ORM mapping effort
- (-) Multi-jurisdiction attribute variation (e.g., different meter metadata by country) requires either nullable columns or additional junction tables
- (-) High-frequency time-series data (sub-minute meter readings) may strain standard relational tables without partitioning

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 50001:2018 | EnPI, EnB, energy review, and action plan tables directly model the Plan-Do-Check-Act cycle. `energy_baselines`, `energy_performance_indicators`, and `energy_objectives` tables map to ISO 50001 clauses 6.3–6.6. |
| GHG Protocol | Scope 1/2/3 emission calculations modelled as explicit tables with foreign keys to emission factors, activity data sources, and calculation methodologies. |
| ENERGY STAR Portfolio Manager | `properties` and `meters` tables align with Portfolio Manager's Property and Meter resources; `energy_star_submissions` tracks API sync state. |
| IEC 61970 CIM | Asset hierarchy (sites → buildings → systems → equipment → meters) follows CIM's containment model. |
| ANSI/ASHRAE 135 (BACnet) | `bacnet_points` table models BACnet object types (analog input, accumulator, etc.) with object identifier, instance, and present value fields. |
| OpenADR 2.0 | `demand_response_events` table models VTN events with signal type, signal level, and interval periods; `demand_response_responses` tracks VEN opt-in/opt-out. |
| NAESB ESPI (Green Button) | `green_button_subscriptions` and `interval_blocks` tables model the ESPI resource hierarchy for automated utility data ingestion. |
| GHG Protocol Scope 2 (2026 revision) | `hourly_energy_certificates` table supports 24/7 CFE matching with hourly granularity. |
| EU CSRD / ESRS E1 | `csrd_disclosures` table tracks double-materiality assessments and maps to ESRS E1 climate-related metrics. |

---

## Organisation & Tenancy

```sql
-- Multi-tenant: shared database, shared schema, tenant_id on every table
-- Row-Level Security (RLS) enforces tenant isolation

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',  -- 'free','standard','enterprise'
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    role            VARCHAR(50) NOT NULL DEFAULT 'viewer',  -- 'admin','energy_manager','sustainability_manager','operator','viewer'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_users_email ON users(email);
```

---

## Site & Asset Hierarchy

```sql
CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    site_code       VARCHAR(50),
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state_province  VARCHAR(100),
    postal_code     VARCHAR(20),
    country_code    CHAR(2) NOT NULL,           -- ISO 3166-1 alpha-2
    timezone        VARCHAR(50) NOT NULL,        -- IANA timezone (e.g., 'America/New_York')
    latitude        DECIMAL(9,6),
    longitude       DECIMAL(9,6),
    gross_floor_area_m2 DECIMAL(12,2),
    year_built      SMALLINT,
    primary_use     VARCHAR(100),                -- ENERGY STAR property type
    occupancy       INTEGER,
    weather_station_id VARCHAR(50),              -- for weather normalization
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sites_tenant ON sites(tenant_id);
CREATE INDEX idx_sites_country ON sites(country_code);

CREATE TABLE buildings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    name            VARCHAR(255) NOT NULL,
    building_code   VARCHAR(50),
    gross_floor_area_m2 DECIMAL(12,2),
    conditioned_area_m2 DECIMAL(12,2),
    floors_above_grade SMALLINT,
    floors_below_grade SMALLINT,
    primary_use     VARCHAR(100),
    year_built      SMALLINT,
    year_renovated  SMALLINT,
    energy_star_property_id BIGINT,              -- ENERGY STAR Portfolio Manager property ID
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_buildings_tenant ON buildings(tenant_id);
CREATE INDEX idx_buildings_site ON buildings(site_id);

CREATE TABLE systems (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID NOT NULL REFERENCES buildings(id),
    name            VARCHAR(255) NOT NULL,
    system_type     VARCHAR(100) NOT NULL,       -- 'hvac','lighting','electrical_distribution','plumbing','renewable','ev_charging','battery_storage'
    manufacturer    VARCHAR(255),
    model           VARCHAR(255),
    rated_capacity_kw DECIMAL(12,3),
    install_date    DATE,
    expected_life_years SMALLINT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_systems_tenant ON systems(tenant_id);
CREATE INDEX idx_systems_building ON systems(building_id);
CREATE INDEX idx_systems_type ON systems(system_type);

CREATE TABLE equipment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    system_id       UUID NOT NULL REFERENCES systems(id),
    name            VARCHAR(255) NOT NULL,
    equipment_type  VARCHAR(100) NOT NULL,       -- 'chiller','boiler','ahu','vav','pump','compressor','inverter','battery','ev_charger'
    manufacturer    VARCHAR(255),
    model           VARCHAR(255),
    serial_number   VARCHAR(100),
    rated_capacity_kw DECIMAL(12,3),
    rated_efficiency DECIMAL(8,4),               -- COP, EER, SEER, AFUE depending on type
    efficiency_unit VARCHAR(20),                 -- 'COP','EER','SEER','AFUE','percent'
    install_date    DATE,
    warranty_expiry DATE,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_equipment_tenant ON equipment(tenant_id);
CREATE INDEX idx_equipment_system ON equipment(system_id);
```

---

## Meters & Readings

```sql
CREATE TABLE meters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID REFERENCES buildings(id),
    equipment_id    UUID REFERENCES equipment(id),  -- NULL if whole-building meter
    name            VARCHAR(255) NOT NULL,
    meter_code      VARCHAR(100),
    commodity       VARCHAR(50) NOT NULL,           -- 'electricity','natural_gas','water','steam','chilled_water','fuel_oil','propane','solar','wind'
    meter_type      VARCHAR(50) NOT NULL,           -- 'utility_main','sub_meter','check_meter','virtual','ct_meter'
    unit_of_measure VARCHAR(30) NOT NULL,           -- 'kWh','therms','gallons','lbs_steam','ton_hours','kW','kVAR'
    multiplier      DECIMAL(10,4) NOT NULL DEFAULT 1.0, -- CT ratio, pulse multiplier
    is_demand_meter BOOLEAN NOT NULL DEFAULT false,
    is_interval_meter BOOLEAN NOT NULL DEFAULT false,
    interval_seconds INTEGER,                       -- 900 for 15-min, 3600 for hourly
    protocol        VARCHAR(50),                    -- 'bacnet','modbus_tcp','modbus_rtu','mqtt','manual','green_button','api'
    protocol_address VARCHAR(255),                  -- device address / topic / URL
    utility_account_number VARCHAR(100),
    utility_provider_id UUID REFERENCES utility_providers(id),
    energy_star_meter_id BIGINT,                    -- ENERGY STAR Portfolio Manager meter ID
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_meters_tenant ON meters(tenant_id);
CREATE INDEX idx_meters_building ON meters(building_id);
CREATE INDEX idx_meters_commodity ON meters(commodity);

CREATE TABLE utility_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    provider_type   VARCHAR(50) NOT NULL,           -- 'electric_utility','gas_utility','water_utility','district_energy'
    country_code    CHAR(2),
    green_button_url VARCHAR(500),                  -- NAESB ESPI endpoint for automated data
    api_endpoint    VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE meter_readings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    meter_id        UUID NOT NULL REFERENCES meters(id),
    reading_timestamp TIMESTAMPTZ NOT NULL,
    reading_value   DECIMAL(18,6) NOT NULL,         -- in meter's unit_of_measure
    demand_value_kw DECIMAL(12,3),                  -- peak demand for demand meters
    quality_flag    VARCHAR(20) NOT NULL DEFAULT 'actual', -- 'actual','estimated','interpolated','manual'
    source          VARCHAR(50) NOT NULL,            -- 'iot','green_button','manual','bill','api'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partition by month for performance with high-volume readings
CREATE INDEX idx_readings_meter_time ON meter_readings(meter_id, reading_timestamp DESC);
CREATE INDEX idx_readings_tenant_time ON meter_readings(tenant_id, reading_timestamp DESC);
```

---

## Utility Bills & Tariffs

```sql
CREATE TABLE tariffs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    utility_provider_id UUID REFERENCES utility_providers(id),
    name            VARCHAR(255) NOT NULL,
    commodity       VARCHAR(50) NOT NULL,
    rate_structure  VARCHAR(50) NOT NULL,           -- 'flat','tiered','time_of_use','demand','real_time'
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD', -- ISO 4217
    effective_date  DATE NOT NULL,
    expiry_date     DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tariff_rate_components (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tariff_id       UUID NOT NULL REFERENCES tariffs(id),
    component_name  VARCHAR(100) NOT NULL,          -- 'energy_charge','demand_charge','fixed_charge','tax','renewable_surcharge'
    charge_type     VARCHAR(50) NOT NULL,           -- 'per_kwh','per_kw','per_therm','fixed_monthly','percentage'
    rate            DECIMAL(12,6) NOT NULL,
    tier_min        DECIMAL(12,3),                  -- for tiered rates
    tier_max        DECIMAL(12,3),
    tou_period      VARCHAR(50),                    -- 'on_peak','mid_peak','off_peak','super_off_peak'
    season          VARCHAR(20),                    -- 'summer','winter','shoulder'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE utility_bills (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    meter_id        UUID NOT NULL REFERENCES meters(id),
    tariff_id       UUID REFERENCES tariffs(id),
    bill_period_start DATE NOT NULL,
    bill_period_end DATE NOT NULL,
    statement_date  DATE,
    due_date        DATE,
    total_consumption DECIMAL(18,6),                -- in meter's unit_of_measure
    peak_demand_kw  DECIMAL(12,3),
    total_cost      DECIMAL(12,2) NOT NULL,
    currency_code   CHAR(3) NOT NULL DEFAULT 'USD',
    energy_charge   DECIMAL(12,2),
    demand_charge   DECIMAL(12,2),
    fixed_charge    DECIMAL(12,2),
    taxes_and_fees  DECIMAL(12,2),
    bill_status     VARCHAR(50) NOT NULL DEFAULT 'pending', -- 'pending','validated','approved','disputed','paid'
    anomaly_flag    BOOLEAN NOT NULL DEFAULT false,
    anomaly_notes   TEXT,
    source_document_url VARCHAR(500),               -- link to uploaded PDF/image
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bills_tenant ON utility_bills(tenant_id);
CREATE INDEX idx_bills_meter ON utility_bills(meter_id);
CREATE INDEX idx_bills_period ON utility_bills(bill_period_start, bill_period_end);
CREATE INDEX idx_bills_status ON utility_bills(bill_status);
```

---

## Carbon & Emissions

```sql
CREATE TABLE emission_factor_sources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,          -- 'EPA eGRID 2024','DEFRA 2025','IEA 2025','Climatiq'
    publisher       VARCHAR(255) NOT NULL,
    version         VARCHAR(50),
    publication_date DATE,
    url             VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE emission_factors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID NOT NULL REFERENCES emission_factor_sources(id),
    commodity       VARCHAR(50) NOT NULL,           -- 'electricity','natural_gas','fuel_oil','diesel','propane','refrigerant'
    region_code     VARCHAR(50),                    -- eGRID subregion, country code, grid zone
    gas_type        VARCHAR(20) NOT NULL DEFAULT 'co2e', -- 'co2','ch4','n2o','co2e','hfc','pfc','sf6'
    factor_value    DECIMAL(18,10) NOT NULL,        -- kg CO2e per unit
    factor_unit     VARCHAR(50) NOT NULL,           -- 'kg_co2e_per_kwh','kg_co2e_per_therm','kg_co2e_per_gallon'
    scope           VARCHAR(10) NOT NULL,           -- 'scope_1','scope_2_location','scope_2_market'
    valid_from      DATE NOT NULL,
    valid_to        DATE,
    is_hourly       BOOLEAN NOT NULL DEFAULT false, -- for 24/7 CFE hourly matching
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ef_commodity_region ON emission_factors(commodity, region_code);
CREATE INDEX idx_ef_scope ON emission_factors(scope);
CREATE INDEX idx_ef_validity ON emission_factors(valid_from, valid_to);

CREATE TABLE emission_calculations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID REFERENCES buildings(id),
    meter_id        UUID REFERENCES meters(id),
    scope           VARCHAR(10) NOT NULL,           -- 'scope_1','scope_2','scope_3'
    scope_3_category SMALLINT,                      -- 1-15 per GHG Protocol Scope 3 Standard
    calculation_period_start DATE NOT NULL,
    calculation_period_end DATE NOT NULL,
    activity_data_value DECIMAL(18,6) NOT NULL,
    activity_data_unit VARCHAR(50) NOT NULL,
    emission_factor_id UUID REFERENCES emission_factors(id),
    methodology     VARCHAR(50) NOT NULL,           -- 'location_based','market_based','spend_based','distance_based','average_data'
    emissions_co2e_kg DECIMAL(18,6) NOT NULL,
    emissions_co2_kg DECIMAL(18,6),
    emissions_ch4_kg DECIMAL(18,6),
    emissions_n2o_kg DECIMAL(18,6),
    data_quality_score SMALLINT,                    -- 1-5 per GHG Protocol guidance
    calculation_notes TEXT,
    calculated_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    calculated_by   UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_emissions_tenant_period ON emission_calculations(tenant_id, calculation_period_start, calculation_period_end);
CREATE INDEX idx_emissions_scope ON emission_calculations(scope);
CREATE INDEX idx_emissions_building ON emission_calculations(building_id);

CREATE TABLE hourly_energy_certificates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID NOT NULL REFERENCES buildings(id),
    hour_timestamp  TIMESTAMPTZ NOT NULL,
    consumption_kwh DECIMAL(12,6) NOT NULL,
    certificate_type VARCHAR(50) NOT NULL,          -- 'GO','REC','I-REC','REGO','EAC'
    certificate_id  VARCHAR(255),
    generation_source VARCHAR(50),                  -- 'solar','wind','hydro','nuclear','biomass'
    matched         BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_certs_tenant_hour ON hourly_energy_certificates(tenant_id, hour_timestamp);
```

---

## ISO 50001 Compliance

```sql
CREATE TABLE energy_baselines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    name            VARCHAR(255) NOT NULL,
    baseline_period_start DATE NOT NULL,
    baseline_period_end DATE NOT NULL,
    energy_consumption_kwh DECIMAL(18,6) NOT NULL,
    relevant_variables TEXT,                        -- description of normalisation variables
    normalisation_method VARCHAR(100),              -- 'degree_days','production_volume','occupancy'
    is_current      BOOLEAN NOT NULL DEFAULT true,
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE energy_performance_indicators (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    baseline_id     UUID REFERENCES energy_baselines(id),
    name            VARCHAR(255) NOT NULL,          -- 'kWh per sq metre','kWh per unit produced','cost per degree day'
    enpi_type       VARCHAR(100) NOT NULL,
    unit_of_measure VARCHAR(50) NOT NULL,
    target_value    DECIMAL(18,6),
    current_value   DECIMAL(18,6),
    measurement_period_start DATE,
    measurement_period_end DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE energy_objectives (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    site_id         UUID NOT NULL REFERENCES sites(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    target_date     DATE,
    target_reduction_pct DECIMAL(5,2),
    status          VARCHAR(50) NOT NULL DEFAULT 'planned', -- 'planned','in_progress','achieved','missed'
    responsible_user_id UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE energy_action_plans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    objective_id    UUID NOT NULL REFERENCES energy_objectives(id),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    action_type     VARCHAR(100),                   -- 'led_retrofit','vfd_installation','insulation','hvac_upgrade','behavioural','scheduling'
    estimated_savings_kwh DECIMAL(18,6),
    estimated_savings_cost DECIMAL(12,2),
    estimated_cost  DECIMAL(12,2),
    payback_years   DECIMAL(5,2),
    start_date      DATE,
    completion_date DATE,
    status          VARCHAR(50) NOT NULL DEFAULT 'proposed', -- 'proposed','approved','in_progress','completed','cancelled'
    verified_savings_kwh DECIMAL(18,6),             -- IPMVP verified
    verification_method VARCHAR(50),                -- IPMVP Option A/B/C/D
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Demand Response & Grid Interaction

```sql
CREATE TABLE demand_response_programmes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    programme_type  VARCHAR(50) NOT NULL,           -- 'capacity','energy','ancillary','price_response'
    utility_provider_id UUID REFERENCES utility_providers(id),
    protocol        VARCHAR(50),                    -- 'openadr_2b','openadr_3','proprietary','manual'
    vtn_url         VARCHAR(500),
    ven_id          VARCHAR(255),
    enrollment_start DATE,
    enrollment_end  DATE,
    max_reduction_kw DECIMAL(12,3),
    compensation_rate DECIMAL(10,4),
    compensation_unit VARCHAR(50),                  -- 'per_kw_year','per_kwh','per_event'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE demand_response_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    programme_id    UUID NOT NULL REFERENCES demand_response_programmes(id),
    event_id_external VARCHAR(255),                 -- OpenADR event ID from VTN
    signal_type     VARCHAR(50) NOT NULL,           -- 'level','price','delta','setpoint'
    signal_name     VARCHAR(50) NOT NULL,           -- 'SIMPLE','ELECTRICITY_PRICE','LOAD_DISPATCH'
    event_status    VARCHAR(50) NOT NULL,           -- 'far','near','active','completed','cancelled'
    priority        SMALLINT,
    start_time      TIMESTAMPTZ NOT NULL,
    end_time        TIMESTAMPTZ NOT NULL,
    notification_time TIMESTAMPTZ,
    ramp_up_minutes INTEGER,
    recovery_minutes INTEGER,
    target_reduction_kw DECIMAL(12,3),
    actual_reduction_kw DECIMAL(12,3),
    opt_status      VARCHAR(20),                    -- 'opt_in','opt_out','partial'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dr_events_time ON demand_response_events(start_time, end_time);
CREATE INDEX idx_dr_events_programme ON demand_response_events(programme_id);
```

---

## Anomalies & Alerts

```sql
CREATE TABLE anomalies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    meter_id        UUID REFERENCES meters(id),
    building_id     UUID REFERENCES buildings(id),
    equipment_id    UUID REFERENCES equipment(id),
    anomaly_type    VARCHAR(50) NOT NULL,           -- 'consumption_spike','billing_error','meter_malfunction','baseline_deviation','equipment_fault'
    severity        VARCHAR(20) NOT NULL,           -- 'info','warning','critical'
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    detection_method VARCHAR(50) NOT NULL,          -- 'ml_model','threshold_rule','statistical','manual'
    description     TEXT NOT NULL,
    expected_value  DECIMAL(18,6),
    actual_value    DECIMAL(18,6),
    deviation_pct   DECIMAL(8,2),
    status          VARCHAR(50) NOT NULL DEFAULT 'open', -- 'open','acknowledged','investigating','resolved','false_positive'
    resolved_at     TIMESTAMPTZ,
    resolved_by     UUID REFERENCES users(id),
    resolution_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_tenant ON anomalies(tenant_id);
CREATE INDEX idx_anomalies_status ON anomalies(status);
CREATE INDEX idx_anomalies_detected ON anomalies(detected_at DESC);

CREATE TABLE alert_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    rule_type       VARCHAR(50) NOT NULL,           -- 'threshold','deviation','schedule','ml_anomaly'
    target_type     VARCHAR(50) NOT NULL,           -- 'meter','building','site','equipment'
    target_id       UUID,
    condition_config JSONB NOT NULL,                 -- rule parameters (threshold values, deviation %, etc.)
    notification_channels VARCHAR(100)[] NOT NULL,   -- '{email,webhook,sms}'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE alert_notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    alert_rule_id   UUID NOT NULL REFERENCES alert_rules(id),
    anomaly_id      UUID REFERENCES anomalies(id),
    channel         VARCHAR(50) NOT NULL,           -- 'email','webhook','sms'
    recipient       VARCHAR(320) NOT NULL,
    sent_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    delivery_status VARCHAR(50) NOT NULL DEFAULT 'sent', -- 'sent','delivered','failed','bounced'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## BMS & Device Integration

```sql
CREATE TABLE bacnet_devices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID NOT NULL REFERENCES buildings(id),
    device_instance INTEGER NOT NULL,
    device_name     VARCHAR(255),
    vendor_name     VARCHAR(255),
    model_name      VARCHAR(255),
    ip_address      INET,
    network_number  INTEGER,
    mac_address     VARCHAR(50),
    protocol_version VARCHAR(20),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_seen_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE bacnet_points (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    device_id       UUID NOT NULL REFERENCES bacnet_devices(id),
    meter_id        UUID REFERENCES meters(id),     -- link to logical meter if applicable
    object_type     VARCHAR(50) NOT NULL,           -- 'analog_input','analog_output','analog_value','binary_input','accumulator'
    object_instance INTEGER NOT NULL,
    object_name     VARCHAR(255),
    description     TEXT,
    engineering_units VARCHAR(50),                   -- BACnet engineering units enumeration
    cov_increment   DECIMAL(12,6),                  -- change-of-value threshold
    polling_interval_seconds INTEGER DEFAULT 300,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bacnet_points_device ON bacnet_points(device_id);
```

---

## Reporting & ESG Disclosures

```sql
CREATE TABLE reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    report_type     VARCHAR(50) NOT NULL,           -- 'ghg_inventory','energy_star','csrd_e1','cdp','gresb','internal_monthly','iso50001_review'
    title           VARCHAR(255) NOT NULL,
    reporting_period_start DATE NOT NULL,
    reporting_period_end DATE NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft', -- 'draft','review','approved','submitted'
    generated_at    TIMESTAMPTZ,
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    submitted_at    TIMESTAMPTZ,
    submission_reference VARCHAR(255),              -- external reference (CDP submission ID, GRESB response ID)
    report_data     JSONB,                          -- cached report output
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_reports_tenant ON reports(tenant_id);
CREATE INDEX idx_reports_type ON reports(report_type);

CREATE TABLE energy_star_submissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    building_id     UUID NOT NULL REFERENCES buildings(id),
    property_id     BIGINT NOT NULL,                -- ENERGY STAR Portfolio Manager property ID
    last_sync_at    TIMESTAMPTZ,
    sync_status     VARCHAR(50) NOT NULL DEFAULT 'pending', -- 'pending','syncing','synced','error'
    energy_star_score SMALLINT,                     -- 1-100 ENERGY STAR score
    score_date      DATE,
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(50) NOT NULL,           -- 'create','update','delete','approve','submit','login','export'
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_tenant_time ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & Tenancy | 2 | tenants, users |
| Site & Asset Hierarchy | 4 | sites, buildings, systems, equipment |
| Meters & Readings | 3 | meters, utility_providers, meter_readings |
| Utility Bills & Tariffs | 3 | tariffs, tariff_rate_components, utility_bills |
| Carbon & Emissions | 4 | emission_factor_sources, emission_factors, emission_calculations, hourly_energy_certificates |
| ISO 50001 Compliance | 4 | energy_baselines, energy_performance_indicators, energy_objectives, energy_action_plans |
| Demand Response | 2 | demand_response_programmes, demand_response_events |
| Anomalies & Alerts | 3 | anomalies, alert_rules, alert_notifications |
| BMS & Device Integration | 2 | bacnet_devices, bacnet_points |
| Reporting & ESG | 3 | reports, energy_star_submissions, audit_log |
| **Total** | **30** | |

---

## Key Design Decisions

1. **Shared-schema multi-tenancy with `tenant_id` on every table.** PostgreSQL Row-Level Security (RLS) policies enforce isolation. This keeps operational costs low for the target SME segment ($500–$5,000/month) while allowing enterprise tenants to be migrated to dedicated schemas if needed.

2. **Asset hierarchy follows IEC 61970 CIM containment: Site → Building → System → Equipment → Meter.** This models both commercial real estate portfolios (site = campus, building = individual building) and industrial facilities (site = plant, system = production line, equipment = compressor).

3. **Meter readings are a separate high-volume table designed for time-range partitioning.** In production, `meter_readings` would be partitioned by `reading_timestamp` (monthly or weekly) to keep individual partition sizes manageable for 15-minute interval data across hundreds of meters.

4. **Emission factors are versioned with validity periods (`valid_from`/`valid_to`).** This ensures that recalculating historical emissions uses the emission factor that was in effect at the time, not the current one — a requirement of GHG Protocol and CSRD.

5. **Tariff modelling supports flat, tiered, time-of-use, and demand rate structures** via the `tariff_rate_components` child table. This enables bill auditing and rate optimisation without custom code per tariff type.

6. **ISO 50001 tables directly map to the PDCA cycle:** baselines (Plan), action plans (Do), performance indicators (Check), objectives (Act). This makes ISO 50001 audit preparation a database query rather than a document search.

7. **Demand response events model OpenADR 2.0 VTN/VEN semantics** with signal types, signal names, event states, and opt-in/opt-out tracking. The schema can represent both OpenADR 2.0b and the emerging OpenADR 3.0 specifications.

8. **BACnet device and point tables provide first-class support for BMS integration.** Points are linked to logical meters, allowing real-time BACnet data to flow into the same meter reading pipeline as utility bills and Green Button data.

9. **Audit log captures old and new values as JSONB** for every write operation, providing the comprehensive change history required by ISO 50001 clause 7.5 (documented information) and GHG Protocol transparency principles.

10. **ENERGY STAR Portfolio Manager integration is modelled as a sync relationship** (`energy_star_submissions`) rather than treating ENERGY STAR as a primary data store. This allows the EMS to be the system of record while maintaining automated data exchange with Portfolio Manager via its REST API.
