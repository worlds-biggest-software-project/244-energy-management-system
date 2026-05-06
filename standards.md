# Standards & API Reference

> Project: Energy Management System · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO 50001:2018 — Energy Management Systems**
- URL: https://www.iso.org/standard/69426.html
- The primary international standard for energy management systems. Defines requirements for establishing, implementing, maintaining, and improving an EnMS following a Plan-Do-Check-Act (PDCA) model. Covers energy policy, energy reviews, EnPIs, energy baselines, objectives, and action plans. Widely referenced by commercial EMS software as a compliance target. The 2018 revision introduced High Level Structure alignment with ISO 9001 and ISO 14001, normalization of EnPIs and EnBs, and a mandatory energy data collection plan.
- Amendment: ISO 50001:2018/Amd 1:2024 introduces climate action changes (https://www.iso.org/standard/88430.html).

**ISO 16484-5:2022 — Building Automation and Control Systems (BACnet)**
- URL: https://www.iso.org/standard/71174.html
- The ISO adoption of the BACnet protocol (also standardised as ANSI/ASHRAE 135-2024). Defines data communication services for HVAC, lighting, access control, and fire detection systems. The de-facto standard protocol for collecting real-time energy and equipment data from building systems and feeding it into EMS platforms.

---

### ANSI / ASHRAE Standards

**ANSI/ASHRAE 135-2024 — BACnet: A Data Communication Protocol for Building Automation and Control Networks**
- URL: https://webstore.ansi.org/standards/ashrae/ansiashrae1352024
- The primary open protocol for building automation and control. Defines object types, services, and transport-layer specifications for interoperability between HVAC controllers, meters, and supervisory systems from different manufacturers. Essential integration protocol for any EMS collecting real-time building data. Widely supported by Schneider Electric, Siemens, Honeywell, and Johnson Controls.

**ANSI/ASHRAE/IES Standard 90.1-2022 — Energy Standard for Buildings**
- URL: https://www.ashrae.org/technical-resources/bookstore/standard-90-1
- Minimum energy-efficiency requirements for new commercial buildings. The 2022 edition mandates Energy Management Control Systems (EMCS) for buildings exceeding 25,000 sq ft with measurement devices monitoring electrical energy use by load category. This regulatory requirement creates a mandatory market for EMS in new commercial construction. Estimated to reduce energy costs by 15% vs 2019 edition; targets Net Zero Carbon Emission Code by 2031.

---

### IEEE Standards

**IEEE 1547-2018 — Standard for Interconnection and Interoperability of Distributed Energy Resources**
- URL: https://standards.ieee.org/standard/1547-2018.html
- Governs the interconnection of distributed energy resources (solar PV, battery storage, EV charging, fuel cells) to the electric power system. Relevant to EMS platforms managing on-site generation and storage, and to demand response participation programmes that dispatch local DER assets.

**IEEE 2030-2011 — Guide for Smart Grid Interoperability of Energy Technology and Information Technology**
- URL: https://ieeexplore.ieee.org/document/6018239
- Establishes the Smart Grid Interoperability Reference Model (SGIRM), defining three integrated architectural perspectives: power systems, communications technology, and information technology. Provides the conceptual framework for integrating EMS with grid operations. The IEEE 2030.5 (Smart Energy Profile 2.0) sub-standard addresses distributed energy resource communication with utilities.

---

### IEC Standards

**IEC 61970 — Common Information Model (CIM) for Energy Management System APIs**
- URL: https://webstore.ansi.org/industry/smartgrid/iec-61968-61970
- IEC 61970-301 defines the core CIM: an abstract, vendor-neutral data model representing major objects in an electric utility enterprise (equipment, topology, measurements, controls, connectivity). IEC 61970-501/552 specifies CIM RDF Schema for XML-based data exchange (CIMXML). Relevant to EMS platforms that need to exchange data with utility SCADA, energy markets, or grid management systems.

**IEC 61968 — CIM for Distribution Management Systems**
- URL: https://webstore.ansi.org/industry/smartgrid/iec-61968-61970
- Extends the CIM (IEC 61970) to distribution network business functions including asset management, work management, meter reading, and customer information. Relevant to EMS platforms that integrate with utility distribution management systems or advanced metering infrastructure (AMI).

---

### W3C & IETF Standards

**RFC 9110 — HTTP Semantics (supersedes RFC 7231)**
- URL: https://www.rfc-editor.org/rfc/rfc9110
- Defines HTTP method semantics (GET, POST, PUT, DELETE, PATCH) that form the foundation of all REST API implementations used by EMS platforms. All commercial EMS REST APIs (EnergyCAP, Facilio, Siemens Insights Hub) are built on HTTP semantics.

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- Defines the OAuth 2.0 authorisation framework used by virtually all EMS SaaS APIs for secure third-party access delegation. Relevant to integrations between EMS platforms, utility data sources, ESG reporting tools, and enterprise systems.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- Defines the JWT standard for stateless authentication tokens, widely used in EMS REST API implementations for session management and API key authentication.

**OASIS MQTT 5.0**
- URL: https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html
- Lightweight publish-subscribe messaging protocol for IoT devices and sensors. The standard protocol for real-time data collection from energy meters, HVAC sensors, occupancy sensors, and smart meters at the building edge layer. Supported by Eclipse Mosquitto (open source broker) and commercial IoT platforms.

---

### Demand Response & Grid Interaction Standards

**OpenADR 2.0 (OASIS / IEC) — Open Automated Demand Response**
- URL: https://www.openadr.org/specification
- Open standard for automated demand response communication between utilities (or independent system operators) and energy management systems. Defines Virtual Top Node (VTN, the utility-side server) and Virtual End Node (VEN, the EMS client) interactions. Supports fast DR, dynamic pricing, ancillary services, and distributed energy resource dispatch signals. Submitted to IEC for international adoption. The OpenADR 3.0 specification is also available at the same URL.
- The de-facto standard for demand response integration in commercial EMS platforms.

---

### Metering & Data Exchange Standards

**NAESB REQ.21 ESPI v4.0 — Energy Services Provider Interface (Green Button)**
- URL: https://www.naesb.org/espi_standards.asp ; https://www.energy.gov/data/green-button
- Defines a common XML format for energy usage information and a REST-based data exchange protocol allowing utilities to share smart meter data with third parties based on customer authorization. The basis for the Green Button Connect My Data and Download My Data standards. Version 4.0 (December 2023) requires TLS 1.3 minimum. Enables EMS platforms to automate utility meter data collection without manual bill uploads.

**Modbus RTU / Modbus TCP**
- URL: https://www.modbus.org/specs.php
- The foundational serial and Ethernet protocol for industrial energy monitoring. Used since 1979, now royalty-free and publicly documented by the Modbus Organization. The standard integration method for energy meters, PLCs, VFDs, and HVAC equipment in manufacturing and industrial settings. Supported by all major EMS platforms for device-level data collection.

**SunSpec Alliance Modbus Map**
- URL: https://sunspec.org/sunspec-modbus-specifications/
- Open standard that defines a Modbus register map for solar inverters, battery storage systems, and smart meters. The interoperability standard for on-site renewable and storage equipment, used by OpenEMS and other DER management platforms.

**OCPP 2.0.1 — Open Charge Point Protocol**
- URL: https://www.openchargealliance.org/protocols/ocpp-201/
- Open standard for communication between EV charging stations and central management systems. Increasingly relevant to EMS platforms as EV charging becomes a manageable flexible load for demand response and peak demand optimisation.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1 (fka Swagger)**
- URL: https://spec.openapis.org/oas/v3.1.0
- The industry standard for describing REST APIs in a machine-readable YAML or JSON format. Siemens Insights Hub APIs are documented using OpenAPI specs. All new EMS API development should target OpenAPI 3.1 for documentation, code generation, and client SDK production.

**JSON Schema Draft 2020-12**
- URL: https://json-schema.org/specification
- Standard for describing the structure, constraints, and documentation of JSON data. Used within OpenAPI specifications and for validating API request/response payloads in EMS data integrations.

**AsyncAPI 2.x**
- URL: https://www.asyncapi.com/docs/reference/specification/v2.6.0
- Specification for event-driven and messaging-based APIs (Kafka, MQTT, WebSocket). Siemens Insights Hub uses AsyncAPI for messaging-based APIs. Relevant for EMS real-time data streaming from IoT devices and demand response event distribution.

---

### Sustainability Reporting Frameworks

**GHG Protocol Corporate Accounting and Reporting Standard (Revised Edition)**
- URL: https://ghgprotocol.org/corporate-standard
- The globally dominant standard for corporate greenhouse gas accounting. Defines Scope 1 (direct emissions), Scope 2 (purchased energy), and Scope 3 (value chain) emission categories. All major EMS carbon accounting features are built against this standard. A revised Scope 2 Guidance (second edition) was under public consultation through January 2026, introducing hourly matching requirements and updated market-based method rules.

**GHG Protocol Scope 2 Guidance (Second Edition, in development)**
- URL: https://ghgprotocol.org/scope-2-guidance
- Proposes mandatory hourly electricity matching requirements and updated deliverability requirements for market-based Scope 2 calculations — creating a significant new software requirement for 24/7 Carbon-Free Energy (CFE) tracking.

**EU Corporate Sustainability Reporting Directive (CSRD)**
- URL: https://finance.ec.europa.eu/capital-markets-union-and-financial-markets/company-reporting-and-auditing/company-reporting/corporate-sustainability-reporting_en
- EU regulation mandating sustainability reporting for large EU companies (250+ employees or €40M+ turnover) and non-EU subsidiaries with >€150M EU turnover. Companies began reporting 2025 data in 2026. Requires disclosure of both financial materiality (impact on the company) and impact materiality (double materiality) including GHG emissions and energy use. Major software adoption driver.

**ENERGY STAR Portfolio Manager**
- URL: https://www.energystar.gov/buildings/facility-owners-and-managers/existing-buildings/use-portfolio-manager
- US EPA benchmarking framework for building energy and water performance. De-facto standard for commercial real estate energy benchmarking in North America. REST API (portfoliomanager.energystar.gov/webservices/home/) enables automated data submission; Version 26.0 released February 2026.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) / OpenID Connect 1.0**
- URL: https://openid.net/developers/how-connect-works/
- The standard authentication and authorisation framework for EMS SaaS APIs. OpenID Connect extends OAuth 2.0 with identity tokens for user authentication. Required for secure ENERGY STAR Portfolio Manager API integration and utility data sharing via Green Button Connect My Data.

**TLS 1.3 (RFC 8446)**
- URL: https://www.rfc-editor.org/rfc/rfc8446
- The minimum transport security requirement for NAESB ESPI v4.0 (Green Button) and the expected baseline for all EMS API communications involving metering data and customer PII.

**NIST Cybersecurity Framework 2.0**
- URL: https://www.nist.gov/cyberframework
- Voluntary US framework for managing cybersecurity risk in critical infrastructure, including energy systems. Relevant to EMS platforms that connect to building automation, utility SCADA, and industrial control systems, which are classified as critical infrastructure in many jurisdictions.

---

## Similar Products — Developer Documentation & APIs

### EnergyCAP

- **Description:** Utility bill management and GHG accounting SaaS for large organisations. 40+ year heritage in utility data management. Includes CarbonHub for Scope 1/2/3 tracking and Watts AI engine.
- **API Documentation:** https://developer.energycap.com/
- **API Overview:** https://web.energycap.com/api/docs/page/Overview
- **SDKs/Libraries:** C# SDK, Python SDK, Angular/TypeScript SDK (available via developer portal)
- **Developer Guide:** https://developer.energycap.com/api-getting-started/getting-started/index.html
- **Standards:** REST/JSON, OpenAPI
- **Authentication:** API Keys (created in EnergyCAP under API Keys and Webhooks); strong authorization required
- **Webhooks:** Yes — push notifications to IFTTT, Microsoft, Google, Dropbox, and other workflow systems

---

### Siemens Insights Hub (MindSphere) Energy Manager

- **Description:** Industrial IoT cloud platform with dedicated energy management application. Supports On-Premises, Industrial Edge, and Cloud deployment. Energy Manager provides energy-per-unit-produced analytics, ISO 50001 workflows, and Sankey diagram dashboards.
- **API Documentation:** https://developer.siemens.com/insights-hub/docs/apis/index.html
- **Energy Manager Docs:** https://documentation.mindsphere.io/resources/html/energy-manager/en-US/index.html
- **SDKs/Libraries:** Node.js TypeScript SDK (https://github.com/mindsphere); MindConnect library for device connectivity
- **Developer Guide:** https://developer.siemens.com/insights-hub/docs/resources/industrial-iot-sdk-node/jsdoc/index.html
- **Standards:** REST (HTTP-based APIs with OpenAPI specs); AsyncAPI for messaging-based APIs
- **Authentication:** OAuth 2.0 / OpenID Connect via Siemens identity provider

---

### Honeywell Forge API Marketplace

- **Description:** Building data platform with energy and sustainability management modules. API Marketplace provides standardised data exchange between BMS, IoT, CAFM, digital twin, and enterprise applications. Bi-directional: export to ESG tools, ingest third-party data.
- **API Documentation:** https://buildings.honeywell.com/in/en/products/by-category/building-management/software/cloud-software/honeywell-forge-api-marketplace
- **SDKs/Libraries:** Not publicly documented; requires commercial partner agreement
- **Developer Guide:** Self-serve developer console and sandbox environment available to registered partners
- **Standards:** REST/JSON; standardised data models for BMS and IoT integration
- **Authentication:** OAuth 2.0 (partner API access requires commercial agreement)

---

### Johnson Controls OpenBlue / Metasys

- **Description:** AI-powered smart building ecosystem aggregating 130+ data sources. OpenBlue Companion API provides third-party integration. Metasys REST API provides deep BAS connectivity. Acquired Nantum AI (April 2026) for AI-driven energy optimisation.
- **API Documentation:** https://docs.johnsoncontrols.com/bas/r/Johnson-Controls/en-US/OpenBlue-Companion-API-Reference-Guide/2.9
- **Metasys REST API Docs:** https://docs.johnsoncontrols.com/bas/r/Metasys/en-US/Metasys-REST-Client-for-.NET-and-COM-Developer-Guide/4.2/Related-documentation
- **SDKs/Libraries:** Metasys REST Client for .NET and COM
- **Developer Guide:** https://www.johnsoncontrols.com/services-and-support/product-documentation
- **Standards:** REST/JSON; BACnet and Modbus for device connectivity
- **Authentication:** OAuth 2.0; commercial agreement required for full API access

---

### Facilio Connected Buildings Platform

- **Description:** API-first facilities management and energy management SaaS. Natively integrates energy anomalies with maintenance work orders. Pre-built connectors for Johnson Controls, Honeywell, Siemens, and Schneider Electric BMS systems.
- **API Documentation:** https://facilio.com/developers/docs/api-reference/
- **SDK Reference:** https://facilio.com/developers/docs/connected-apps/sdk-reference/request/
- **Data API:** https://facilio.com/developers/docs/connected-apps/sdk-reference/api/
- **SDKs/Libraries:** JavaScript Connected Apps SDK; REST API is language-agnostic
- **Developer Guide:** https://facilio.com/developers/docs/
- **Standards:** REST/JSON; BACnet, Modbus, OPC-UA for device connectivity
- **Authentication:** API Keys and OAuth 2.0

---

### Schneider Electric EcoStruxure / Resource Advisor

- **Description:** IoT-enabled energy management platform from hardware to cloud. Resource Advisor provides energy and sustainability data management. EcoStruxure Exchange is the developer integration portal.
- **API Documentation:** https://resourceadvisor.schneider-electric.com/APIDocs/UserGuide/Home.aspx
- **Resource Advisor API:** https://resourceadvisor.schneider-electric.com/api/v1/index.html
- **Developer Portal:** https://exchange.se.com/develop
- **SDKs/Libraries:** Not publicly documented; requires commercial partner agreement via Exchange portal
- **Standards:** REST/JSON; BACnet, Modbus, OPC-UA for device connectivity
- **Authentication:** API Keys; commercial agreement for Exchange developer access

---

### ENERGY STAR Portfolio Manager

- **Description:** US EPA benchmarking platform for building energy and water performance. REST API enables automated data exchange for EMS platforms seeking "Works with Portfolio Manager" certification. Version 26.0 released February 2026.
- **API Documentation:** https://portfoliomanager.energystar.gov/webservices/home/
- **Web Services Info:** https://www.energystar.gov/buildings/resources-audience/service-product-providers/existing-buildings/benchmarking-clients/use-pm-web-services
- **SDKs/Libraries:** Python connector: https://github.com/PeterAustinMoore/EnergyStarAPI ; Ruby client: https://github.com/mejackreed/portfolio_manager ; Unofficial CLI SDK: https://github.com/dopry/portfolio-manager
- **Developer Guide:** https://portfoliomanager.energystar.gov/webservices/home/api/reporting/energystarReports
- **Standards:** REST/XML (legacy) and REST/JSON; NAESB ESPI-aligned data exchange
- **Authentication:** OAuth 2.0; test environment available for development; live access requires EPA registration

---

### Green Button / NAESB ESPI (Utility Smart Meter Data)

- **Description:** Open standard for utility customer energy usage data exchange. Enables EMS platforms to automate collection of smart meter data directly from utilities. Two modes: Download My Data (customer-initiated) and Connect My Data (automated third-party feed with customer consent). NAESB REQ.21 v4.0 (2023) requires TLS 1.3.
- **API Documentation:** https://green-button.github.io/developers/
- **Standard Documentation:** https://www.naesb.org/espi_standards.asp
- **SDKs/Libraries:** Open source reference implementations available via Green Button GitHub (https://github.com/green-button)
- **Standards:** REST/XML (ATOM feed format defined in NAESB REQ.21); OAuth 2.0 for authorisation
- **Authentication:** OAuth 2.0 with customer consent flow

---

### OpenEMS (Open Energy Management System)

- **Description:** Apache 2.0 open-source modular EMS for renewables, storage, EV charging, and grid interaction. Edge component for real-time site control; backend for aggregation. Widely deployed in European utility projects.
- **API Documentation:** https://openems.io/
- **GitHub:** https://github.com/OpenEMS/openems
- **SDKs/Libraries:** Java OSGi bundles for custom controllers; REST/JSON-RPC API for UI and backend integration
- **Developer Guide:** https://openems.github.io/openems.io/
- **Standards:** REST/JSON-RPC; Modbus TCP/RTU; SunSpec; OCPP 2.0.1; OpenADR 2.0
- **Authentication:** Basic auth and token-based for REST API

---

## Notes

**Emerging: Hourly Carbon-Free Energy (CFE) Tracking**
The proposed GHG Protocol Scope 2 Guidance (second edition) introduces hourly matching requirements for market-based Scope 2 calculations. This creates a new software requirement: EMS platforms will need to ingest hourly electricity certificate (EAC/GO) data and match it to hourly consumption. No commercial platform currently supports this end-to-end. The Green Button Connect My Data 15-minute interval data capability is a foundational building block.

**Emerging: MCP Server Integration**
The Model Context Protocol (MCP) — developed by Anthropic — is an emerging standard for exposing structured data sources to AI assistants. An EMS platform implementing an MCP server would allow AI agents to query building energy data, run carbon calculations, and generate ESG narratives in response to natural language instructions. No existing EMS platform has published an MCP server specification, representing an early-mover opportunity.

**Gap: Unified Open API Standard for EMS**
Unlike the utility sector (which has NAESB ESPI / Green Button) or building automation (which has BACnet), there is no open interoperability standard for EMS platform data exchange. Data portability between EMS vendors requires custom integrations. An OpenAPI 3.1-based open EMS data model would be a meaningful open-source contribution to the space.
