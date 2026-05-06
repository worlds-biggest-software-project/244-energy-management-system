# Energy Management System — Feature & Functionality Survey

> Candidate #244 · Researched: 2026-05-03

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Schneider Electric EcoStruxure (Foresight Operation) | SaaS + On-prem | Commercial — custom enterprise pricing | https://www.se.com/ww/en/work/campaign/innovation/platform/ |
| Siemens SIMATIC Energy Manager / Insights Hub | SaaS + Edge + On-prem | Commercial — custom enterprise pricing | https://www.siemens.com/en-us/products/simatic-energy-management/ |
| Honeywell Forge Sustainability+ | SaaS | Commercial — custom (per site / per sq ft) | https://buildings.honeywell.com/us/en/solutions/buildings/honeywell-forge-sustainability-plus-for-buildings-carbon-and-energy-management |
| Johnson Controls OpenBlue | SaaS | Commercial — custom enterprise pricing | https://www.johnsoncontrols.com/openblue |
| EnergyCAP | SaaS | Commercial — custom pricing | https://www.energycap.com/ |
| WatchWire (Tango) | SaaS | Commercial — custom pricing | https://watchwire.ai/ |
| EnergyElephant | SaaS | Commercial — from ~$500/month | https://energyelephant.com/ |
| Spacewell Energy (Daikin/Nemetschek) | SaaS | Commercial — custom pricing | https://spacewell.com/energy-management-software/ |
| Facilio | SaaS | Commercial — custom pricing | https://facilio.com/ |
| OpenEMS | Open source | Apache 2.0 | https://openems.io/ |

---

## Feature Analysis by Solution

### Schneider Electric EcoStruxure (Foresight Operation)

**Core features**
- Unified supervision of energy, power quality, and building systems in a single platform (EcoStruxure Foresight Operation, 2026 launch)
- Real-time metering and sub-metering across electricity, gas, water, and thermal loads
- AI-enabled diagnostics and predictive insights for demand optimisation
- ISO 50001-aligned energy performance indicators (EnPIs) and energy baselines (EnBs)
- Multi-site and global operations management with scalable cloud architecture
- Hardware-to-cloud vertical integration (sensors → gateways → cloud analytics)
- HVAC and building control integration via BACnet and Modbus
- Energy demand reduction capabilities demonstrated up to 48%

**Differentiating features**
- Deep hardware-software integration: proprietary meters, circuit breakers, and IoT gateways feed natively into the software layer
- Agentic manufacturing capabilities (2026, Microsoft Azure AI partnership): AI agents for autonomous energy decisions in industrial environments
- EcoStruxure Building Activate: simplified management interface for small and mid-size buildings
- Lifecycle integration from design through operations

**UX patterns**
- Configurable role-based dashboards for operations, sustainability, and C-suite audiences
- Progressive disclosure: summary KPIs on landing page, drill-down to asset level
- Mobile app for field personnel; web console for energy managers
- Step-by-step onboarding tied to hardware commissioning workflows

**Integration points**
- BACnet, Modbus RTU/TCP, OPC-UA for building and industrial systems
- REST APIs via Schneider Electric Exchange developer portal (exchange.se.com)
- Third-party CAFM, CMMS, and ERP connectors
- Microsoft Azure AI integration for agentic capabilities

**Known gaps**
- Complex, lengthy implementation for new customers; heavy reliance on Schneider hardware for full value
- High total cost of ownership discourages SME adoption
- Weaker out-of-the-box support for Scope 3 carbon tracking
- Cloud and SaaS features lag on-premises capabilities in some modules

**Licence / IP notes**
- Commercial proprietary. Hardware dependency creates effective lock-in. No open-source components identified in the core platform.

---

### Siemens SIMATIC Energy Manager / Insights Hub

**Core features**
- Energy and CO2 monitoring with pre-defined dashboards (Sankey diagrams, heat maps, KPI cards)
- Media analysis: tracks energy and CO2 cost per manufactured unit
- ISO 50001-certified reporting with audit-ready export
- Three deployment options: On-Premises, Industrial Edge (real-time), Cloud (Insights Hub / MindSphere)
- Forecasting, energy controlling, and reporting analytics
- Benchmarking of energy consumers to visualise optimisation potential
- GHG (CO2 equivalent) reporting integrated with consumption data

**Differentiating features**
- Industrial Edge deployment for machine-level real-time processing without cloud latency
- Energy-per-unit-produced metric linking energy data directly to production KPIs
- Deep integration with SIMATIC automation hardware and Siemens PLCs
- ISO 50001 certification support built into the product workflow

**UX patterns**
- Pre-defined dashboard templates requiring no additional configuration for standard views
- Configurable widgets for stakeholder-specific reporting
- Data export to environmental, sustainability, and financial reporting systems
- Guided audit workflow for ISO 50001 compliance activities

**Integration points**
- SIMATIC automation systems, PLCs, and industrial IoT hardware
- Insights Hub REST APIs (OpenAPI spec) at developer.siemens.com
- Node.js and TypeScript SDKs available via MindSphere GitHub (github.com/mindsphere)
- MindConnect library for secure device-to-cloud connectivity
- SCADA and ERP integration via standard industrial protocols (OPC-UA, Modbus)

**Known gaps**
- Primarily oriented toward manufacturing/industrial; weaker for commercial real estate portfolios
- Complexity of multi-deployment-mode setup can be high for smaller organisations
- Insights Hub cloud pricing can escalate at scale
- Limited native support for utility bill management and tariff rate analysis

**Licence / IP notes**
- Commercial proprietary. MindSphere/Insights Hub SDKs published on GitHub under open licences but the platform itself is licensed. Industrial Edge component requires Siemens hardware.

---

### Honeywell Forge Sustainability+

**Core features**
- Siloed energy data integration providing a unified visibility layer across building portfolios
- Real-time carbon emissions monitoring for Scope 1 and Scope 2
- Power and demand management with dynamic optimisation based on grid availability
- Bi-directional API Marketplace: export to ESG dashboards; ingest third-party data
- Self-serve developer console with sandbox environment and low-code ingestion workflows
- Integration with AutoGrid and Switch Automation for demand response
- Building digital twin foundation for scenario modelling

**Differentiating features**
- API-first Marketplace approach: standardised data layer for BMS, IoT, CAFM, digital twin, and enterprise applications
- OpenADR-compatible demand response participation
- Honeywell Forge Performance+ for Utilities: extends to grid-side demand response programme management
- AI-enabled software solution for utility grid asset modernisation (announced 2024)

**UX patterns**
- Unified dashboard aggregating data from diverse building systems
- Role-based views: facilities operator, sustainability manager, energy analyst
- Low-code workflow builder for data ingestion reduces IT dependency
- Partner ecosystem applications surfaced within the same console

**Integration points**
- Honeywell Forge API Marketplace (REST, bi-directional): buildings.honeywell.com/in/en/products/by-category/building-management/software/cloud-software/honeywell-forge-api-marketplace
- BMS, IoT sensors, CAFM, and ERP via standardised adapters
- OpenADR 2.0 demand response signals
- AutoGrid, Switch Automation, and other third-party applications

**Known gaps**
- Primarily focused on large commercial buildings and enterprise portfolios; limited SME packaging
- Hardware-agnostic in principle, but richer when using Honeywell building automation equipment
- Less mature carbon accounting depth compared to dedicated carbon platforms
- No publicly available open SDK; developer access requires commercial agreement

**Licence / IP notes**
- Commercial proprietary. API Marketplace access subject to Honeywell partner agreements. No open-source components in the core platform.

---

### Johnson Controls OpenBlue

**Core features**
- Unified building data platform aggregating 130+ data sources into a single normalised data layer
- AI-powered energy forecasting and autonomous building controls
- GenAI tools that proactively recommend energy-saving projects
- OpenBlue Net Zero Advisor: real-time AI-driven tracking and reporting of sustainability metrics
- Automatic conversion of energy consumption to carbon and GHG metrics
- Emissions project creation, goal tracking, and continuous data updates
- Up to 30% reduction in energy spend and 20% reduction in maintenance costs demonstrated
- Acquisition of Nantum AI (April 2026) to accelerate AI-driven energy optimisation and control

**Differentiating features**
- Generative AI applications integrated directly into the building management workflow
- Net Zero Buildings as a Service model: performance-based contracting with guaranteed outcomes
- Digital twin foundation enabling scenario modelling before physical changes are made
- Metasys REST API providing deep building automation system connectivity
- OpenBlue Companion API for third-party application integration

**UX patterns**
- Executive-level sustainability dashboards with drill-down to building and system level
- AI-generated recommendations surfaced in context within the operations console
- Guided project workflow: identify opportunity → model ROI → track implementation → verify savings
- Progressive disclosure: operators see control-focused views; managers see portfolio-level KPIs

**Integration points**
- OpenBlue Companion API (REST, docs.johnsoncontrols.com)
- Metasys REST Client SDK for .NET and COM
- OpenBlue Bridge Gateway for edge connectivity
- BACnet, Modbus, and OPC-UA for building systems
- 130+ pre-built data source connectors

**Known gaps**
- Complex enterprise implementation; multi-year contracts standard
- AI/GenAI features most mature for Johnson Controls' own building automation hardware (Metasys)
- Limited support for industrial/manufacturing energy use cases
- Nantum AI acquisition (2026) integration still in progress

**Licence / IP notes**
- Commercial proprietary. Metasys and OpenBlue are licensed platforms. Some API documentation publicly available but access requires commercial agreement.

---

### EnergyCAP

**Core features**
- Utility bill management: automated ingestion, validation, and auditing across all commodity types (electricity, gas, water, sewer, steam)
- Budgeting with historical utility data; fiscal year budget creation and tracking
- PowerViews: energy analytics snapshots of cost, unit cost, and consumption across meters, buildings, and divisions
- CarbonHub: Scope 1 and Scope 2 GHG tracking powered by audited utility data; Scope 3 management tools
- ENERGY STAR Portfolio Manager integration for benchmarking
- Watts AI engine: surfaces insights from four decades of utility data expertise
- Anomaly detection and bill error identification

**Differentiating features**
- 40+ year utility bill management heritage: deepest bill auditing and rate analysis capability in market
- CarbonHub directly linked to verified utility data (no duplicate entry, no spreadsheets)
- Scope 1 and 2 automatic conversion from utility data; Scope 3 management tooling
- AI engine (Watts) combining EnergyCAP data with operational context for deeper insight
- Webhooks and REST API for push-based integrations with IFTTT, Microsoft, Google services

**UX patterns**
- Workflow-oriented: bill receipt → validation → approval → payment → reporting
- Segment-level analytics: can slice by organisation, building, or meter
- Dashboard snapshots (PowerViews) auto-generated from live data without manual configuration
- Strong reporting templates aligned to internal finance and ESG reporting needs

**Integration points**
- REST API with JSON: developer.energycap.com
- SDKs: C#, Python, Angular/TypeScript
- Webhooks: push notifications to third-party systems
- ENERGY STAR Portfolio Manager integration
- Bill data ingestion from utility EDI and CSV feeds

**Known gaps**
- Weaker on real-time monitoring: primarily a billing and accounting tool, not a live sensor platform
- Limited building controls integration; no BMS connectivity
- No demand response or grid interaction capabilities
- Mobile experience less polished than newer competitors

**Licence / IP notes**
- Commercial proprietary SaaS. No open-source components. Established vendor with long track record.

---

### WatchWire (Tango)

**Core features**
- Sustainability and energy data management for commercial real estate, Fortune 500, retail, government, healthcare, and education
- Real-time energy tracking with customisable dashboards (asset manager, sustainability manager, finance, engineer views)
- Utility budgeting: forecast-based budget assessment using tariff rates and supply market projections
- Mandatory and voluntary sustainability reporting: ENERGY STAR Portfolio Manager, LEED Arc, GRESB, CDP
- GHG emissions management; waste/recycling and water data management
- Continuous ESG data accuracy monitoring

**Differentiating features**
- Direct integration with ENERGY STAR, GRESB, and CDP reporting frameworks (automated submissions)
- Rate analysis and tariff optimisation: identifies savings from tariff switching
- Comprehensive multi-commodity portfolio view: energy, water, waste, and emissions in one platform
- Acquired by Tango (2024), adding real estate operations context to sustainability data

**UX patterns**
- Multiple persona-specific dashboards: each stakeholder configures their own KPI view
- Automated reporting reduces manual effort for annual sustainability submissions
- Portfolio-level aggregation with drill-down to individual site and meter

**Integration points**
- ENERGY STAR Portfolio Manager API (automated data submission)
- GRESB and CDP reporting APIs
- Utility EDI data feeds and manual bill upload
- REST API available (specific documentation not publicly detailed; requires commercial engagement)

**Known gaps**
- Limited real-time sensor or BMS integration; primarily billing and reporting focused
- No building controls or demand response capabilities
- Less strong on carbon accounting depth compared to dedicated carbon platforms
- API documentation not fully public; onboarding requires vendor support

**Licence / IP notes**
- Commercial proprietary. No open-source components identified. Tango acquisition (2024) adds real estate management context.

---

### EnergyElephant

**Core features**
- All-in-one sustainability management: energy, waste, water, transport, carbon, and cost data
- Automated carbon data collection from utility bills, invoices, and spreadsheets
- Scope 1, 2, and Scope 3 GHG reporting using real-time grid emission factors
- GHG Protocol, Net Zero, CDP, GRESB, and TCFD methodology support
- Executive-level dashboards and fast analysis interface
- Target creation and tracking for significant energy users and smaller consumption points
- Multi-site, multi-country coverage with global utility data support

**Differentiating features**
- Automated utility bill data extraction (OCR and EDI) reduces manual data entry burden
- Real-time grid emission factors for market-based Scope 2 calculation (hourly matching)
- Support for numerous international reporting methodologies in a single platform
- Accessible entry pricing (~$500/month) relative to enterprise-tier competitors

**UX patterns**
- Clean, consumer-grade UI aimed at sustainability managers without deep technical background
- Automated onboarding: upload bills and reports are generated within minutes
- Action areas highlighted on dashboards to guide efficiency improvements
- Simplified target-setting for non-technical users

**Integration points**
- Utility bill data import (CSV, PDF upload, EDI)
- API for larger enterprise integrations (details not publicly documented)
- CDP, GRESB, and TCFD reporting alignment

**Known gaps**
- Limited real-time monitoring; primarily focused on billing data and reported consumption
- No building controls, BMS, or demand response integration
- API and developer documentation not prominently available
- Less suitable for industrial/manufacturing energy use cases

**Licence / IP notes**
- Commercial proprietary SaaS. No open-source components identified. Irish company with strong European customer base.

---

### Spacewell Energy (Daikin/Nemetschek)

**Core features**
- Real-time energy monitoring and optimisation across commercial building portfolios
- Portfolio segmentation: identifies investment priority sites before site visit
- Multi-factor benchmarking against a database of 50,000+ similar facilities worldwide
- AI anomaly detection and machine learning for inefficiency identification
- IPMVP-compliant verification: proves energy savings with measurement and verification protocols
- Energy audit software with AI-powered benchmarking
- Automated audit reports and customisable dashboards

**Differentiating features**
- Benchmark database of 50,000+ facilities for peer comparison; strongest portfolio benchmarking in class
- AI-generated, facility-specific efficiency recommendations with ROI modelling
- IPMVP compliance: industry-standard M&V protocol built into savings verification workflow
- Integration with leading BMS, utility providers, and metering hardware
- Weather data normalisation for fair building-to-building comparisons

**UX patterns**
- Portfolio view first: surface highest-priority buildings immediately
- Benchmark-driven insights: show how each building ranks against peers
- Automated audit report generation reduces manual reporting effort
- Customisable dashboards for different stakeholder roles

**Integration points**
- BMS integration via standard protocols (BACnet, Modbus)
- Utility provider data feeds
- Metering hardware connectors
- Analytics tool integrations
- API available (details require commercial engagement)

**Known gaps**
- Less strong on utility bill management compared to EnergyCAP or WatchWire
- Limited demand response or grid interaction capabilities
- Carbon accounting less deep than dedicated GHG platforms
- API documentation not publicly available

**Licence / IP notes**
- Commercial proprietary (Daikin subsidiary, Nemetschek group). No open-source components.

---

### Facilio

**Core features**
- Connected buildings platform: energy management, maintenance, and tenant experience in one system
- Real-time remote command and control with energy ROI visible within weeks of deployment
- Energy management linked to maintenance workflows: energy spike triggers automatic work order or BMS adjustment
- Asset-level energy analysis: top energy-consuming assets, chiller comparisons, segment breakdowns
- API-first architecture with REST API for ERP, accounting, ticketing, CRM, and project management integration
- Multi-site, multi-region portfolio management
- Pre-built integrations with Johnson Controls, Honeywell, Siemens, and Schneider

**Differentiating features**
- Only platform in class that natively links energy insights to CMMS/maintenance workflow without middleware
- API-first design: integrates with any existing CAFM, CMMS, or ERP out of the box
- Serves both energy management and facilities management use cases in a single product
- Strong presence in Middle East/GCC commercial real estate and healthcare sectors

**UX patterns**
- Unified operations console: energy, maintenance, and tenant experience in same workspace
- Configurable dashboards with drag-and-drop widget composition
- Automated work order generation from energy anomalies reduces manual coordination
- Mobile-first design for facilities managers on the go

**Integration points**
- Facilio Developer API (REST): facilio.com/developers/docs/api-reference/
- Connected Apps SDK with Request API, Data API, and CRUD operations
- Pre-built BMS connectors: Johnson Controls, Honeywell, Siemens, Schneider Electric
- ERP, accounting, ticketing, CRM integration via REST API
- BACnet, Modbus, and OPC-UA for direct device connectivity

**Known gaps**
- Carbon accounting and GHG reporting less mature than dedicated sustainability platforms
- Utility bill management not a core strength
- Demand response and grid interaction not documented as supported capabilities
- Pricing not transparent; mid-to-large enterprise positioning limits SME accessibility

**Licence / IP notes**
- Commercial proprietary SaaS. API-first approach with publicly documented developer portal. No open-source core.

---

### OpenEMS (Open Energy Management System)

**Core features**
- Modular open-source platform for renewables, storage, EV charging, and local grid interaction
- Edge component for real-time control at the site level
- Backend component for aggregation, monitoring, and remote control across sites
- Web UI for data visualisation
- Strategy and algorithm layer supporting custom demand response, peak shaving, and self-consumption optimisation
- Active community with commercial support from OpenEMS Association

**Differentiating features**
- Only fully open-source platform in the survey with Apache 2.0 licence
- Purpose-built for distributed energy resources (DER): solar + storage + EV charging + heat pumps
- No vendor lock-in: runs on standard hardware; all code publicly auditable
- Extensible controller architecture: add custom algorithms and integrations via Java OSGi bundles
- Widely deployed in European utility and grid flexibility projects

**UX patterns**
- Developer-oriented: requires technical capability to deploy and customise
- Web UI provides operational dashboard but limited compared to commercial platforms
- Configuration via component registry rather than wizard-based setup

**Integration points**
- REST API and JSON-RPC for backend and UI communication
- Modbus TCP/RTU for meters and inverters
- SunSpec for solar and storage systems
- OCPP for EV charging
- OpenADR for demand response signals

**Known gaps**
- No utility bill management, carbon accounting, or ESG reporting capabilities
- Limited enterprise features: no multi-tenancy, role-based access, or audit trail at commercial scale
- UI significantly behind commercial platforms for non-technical users
- No AI/ML layer; optimisation is rule-based or requires custom development

**Licence / IP notes**
- Apache 2.0 open-source licence. Commercial support available via OpenEMS Association. No patent concerns identified.

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Multi-site energy consumption monitoring across electricity, gas, water, and thermal commodities
- Customisable role-based dashboards (operations, sustainability manager, executive)
- Utility bill ingestion, validation, and cost tracking
- GHG emissions reporting covering Scope 1 and Scope 2
- ENERGY STAR Portfolio Manager integration and benchmarking
- Anomaly detection and alert notifications
- Historical trend analysis with period-over-period comparisons
- Export capabilities for sustainability and financial reporting

### Differentiating Features
- AI-driven anomaly detection and predictive fault identification (Spacewell, OpenBlue)
- Autonomous building controls with AI setpoint optimisation (OpenBlue, EcoStruxure)
- Generative AI for natural language querying and recommendation generation (OpenBlue, EnergyCAP Watts)
- Energy-per-unit-of-production metric for manufacturing contexts (SIMATIC)
- Utility bill auditing with error detection and rate optimisation (EnergyCAP, WatchWire)
- IPMVP-compliant measurement and verification of savings (Spacewell)
- Peer benchmarking against large databases of comparable facilities (Spacewell: 50,000+ buildings)
- Linking energy anomalies to maintenance work orders (Facilio)
- Demand response and OpenADR grid signal participation (Honeywell, OpenEMS)

### Underserved Areas / Opportunities
- **Scope 3 carbon accounting**: All tools are weak; most stop at Scope 1 and 2; Scope 3 requires manual spreadsheet work
- **Hourly carbon matching (24/7 CFE)**: Very few platforms support hourly electricity certificate matching aligned with GHG Protocol 2026 Scope 2 revision
- **SME accessibility**: Nearly all serious platforms require enterprise procurement cycles and custom pricing; the $500–$5,000/month segment is underserved
- **Transparent API access**: Most platforms restrict developer documentation behind commercial agreements; open APIs are rare
- **Maintenance-to-energy linkage**: Only Facilio natively connects energy anomalies to maintenance workflows; most platforms treat these as separate systems
- **Natural language querying**: Most platforms lack conversational interfaces for non-technical sustainability managers
- **Capital investment modelling**: Few platforms generate ROI models for specific efficiency measures (insulation, VFDs, LED retrofits) against current tariff structures
- **Grid interaction and demand response**: Most platforms monitor passively; only a few can participate in automated demand response programmes
- **Open-source option**: OpenEMS covers DER but not commercial building energy management; no open-source tool covers the full stack

### AI-Augmentation Candidates
- Automated bill anomaly detection and rate error identification (currently rule-based or manual)
- Natural language query interface over energy data ("which buildings missed 2025 targets and why")
- AI-generated capital investment prioritisation with ROI modelling
- Autonomous demand response control (real-time HVAC/battery/EV charging dispatch)
- Scope 3 emissions estimation from supply chain and transport data using LLM extraction
- Predictive energy budgeting using weather forecasts, occupancy patterns, and tariff projections
- Automated GHG report narrative generation for ESG disclosures (CSRD, CDP)
- Anomaly classification: distinguishing equipment fault from behavioural change from data quality issue

---

## Legal & IP Summary

All commercial platforms (EcoStruxure, SIMATIC, Honeywell Forge, OpenBlue, EnergyCAP, WatchWire, EnergyElephant, Spacewell, Facilio) are proprietary and closed-source. No patents on specific energy management features were identified in this research, though vendor implementations may include patented algorithms. OpenEMS is the only Apache 2.0 open-source platform in the survey, covering DER management. No copyright or licence compatibility concerns exist for building a new open-source EMS tool that competes with these platforms, provided that no proprietary code, APIs, or data models are copied. Standard industry protocols (BACnet, Modbus, OpenADR, MQTT, NAESB ESPI/Green Button) are open and royalty-free.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Multi-site energy consumption monitoring with real-time and historical views (electricity, gas, water)
- Utility bill ingestion via upload and automated feed (CSV, PDF, EDI)
- Scope 1 and Scope 2 GHG calculation with GHG Protocol methodology
- Customisable role-based dashboards (operations, sustainability, finance)
- Anomaly detection with email/webhook alert notifications
- ENERGY STAR Portfolio Manager API integration
- REST API with API key authentication for third-party integration

**Should-have (v1.1)**
- AI-powered natural language querying of energy data
- Scope 3 carbon accounting tools (transport, supply chain, waste)
- CSRD and CDP report generation from platform data
- Hourly Scope 2 carbon tracking with market-based emission factors
- Capital investment ROI modelling for efficiency measures
- Maintenance work order trigger from energy anomalies (BMS/CMMS integration)
- OpenADR 2.0 demand response signal reception

**Nice-to-have (backlog)**
- Autonomous AI control of HVAC setpoints and battery dispatch for peak demand management
- Peer benchmarking against anonymised portfolio database
- IPMVP-compliant measurement and verification workflow for savings verification
- EV charging and on-site solar/storage integration (DER management)
- AI-generated ESG narrative reports for annual sustainability disclosures
- Mobile app for facilities managers
