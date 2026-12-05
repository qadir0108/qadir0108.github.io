---
title: Transynq – Transport Management System (TMS) Overview
description: >-
  A detailed overview of Transynq, the transport management system founded by Kamran Qadir:
  features, AI, integrations, pricing, security, industries and guides, with links to transynq.io.
permalink: /transynq/
---

# Transynq: transport management system

**[Transynq](https://transynq.io)** is a cloud [transport management system (TMS)](https://transynq.io/transport-management-system) that connects jobs, shipments, fleets, drivers and operations from booking to invoice. I founded it and I am building it. It is made for carriers, fleet operators, 3PLs, freight brokers and shippers.

> Founded in 2026 and headquartered in Singapore, serving transport operators in Australia, New Zealand and Canada. Details on this page are as of December 2026; [transynq.io](https://transynq.io) is the current source. [Book a Transynq demo](https://transynq.io/contact).

## How one job moves through Transynq

1. **Booking.** Entered once by your office, by a customer through their own login, or from a CSV file.
2. **Planning and dispatch.** Jobs are split into legs, grouped into manifests and allocated to your drivers or a subcontractor. See [truck dispatch software](https://transynq.io/transport-management-system/dispatch-software).
3. **Tracking.** Position and status sit on the job, and receivers get a tracking link with an ETA.
4. **Proof of delivery.** Signature, photos, time, location and waiting time are captured at the stop. See the [electronic proof of delivery app](https://transynq.io/transport-management-system/electronic-proof-of-delivery).
5. **Pricing and invoicing.** Rate cards, fuel levy and extra charges are applied, then completed jobs are invoiced in batches. See [transport invoicing software](https://transynq.io/transport-management-system/transport-invoicing-software).
6. **Costing and reporting.** Subcontractor and fleet costs sit beside revenue, so margin shows by job, customer and lane.

## Features

The [full feature list](https://transynq.io/transport-management-system/features) is on the product site. In summary:

- **Jobs and bookings:** multi-leg jobs, leg templates, recurring work, bulk jobs, file import, quote acceptance by link.
- **Planning and dispatch:** operations board, manifests and run sheets, compliance and double-booking warnings, suggested allocation.
- **Tracking and alerts:** live map, public tracking page, photo gallery, email and SMS milestone notifications.
- **Driver app (iOS and Android):** run list, proof of delivery, offline mode, pre-trip checks, messaging, item and VIN scanning, English, French and Arabic.
- **WhatsApp for drivers:** trip updates, proof of delivery, truck checks and cost submission from a chat (add-on).
- **Pricing and rating:** price schedules, surcharges, fuel levy and tolls, zones, bulk re-pricing with preview.
- **Invoicing and accounts:** batch invoicing, credits, reconciliation, aged debtors and statements.
- **Subcontractors and profit:** leg and manifest costing, subcontractor payment advices (RCTI), profitability.
- **Fleet and compliance:** vehicle and driver records, maintenance, work orders.
- **Containers, yard and pallets:** import and export bookings, vessel schedules, pallet accounts.
- **Warehouse:** an optional [warehouse management system for 3PLs](https://transynq.io/transport-management-system/warehouse-management-system).
- **Claims:** optional [freight claims management](https://transynq.io/transport-management-system/freight-claims-software).
- **Multi-carrier:** optional [multi-carrier shipping](https://transynq.io/transport-management-system/multi-carrier-shipping-software) beside your own rate cards.

Several items above are optional modules, switched on per company.

## AI in Transynq

- **[Transynq AI](https://transynq.io/transport-management-system/ai-transport-software)** answers plain-English questions from your operational data and suggests actions. Options include reading booking emails into draft jobs and finding unbilled charges.
- **MCP server:** Claude Desktop, Claude Code, Cursor and other MCP apps can query company data read-only, with the same permissions as the in-app assistant. Engineering details are in the [MCP server case study](https://kamranqadir.com/projects/transynq-mcp-server).
- **[Transynq Agents](https://transynq.io/agents)** (early access) are AI co-workers for freight on [phone](https://transynq.io/agents/voice), [email](https://transynq.io/agents/email) and [WhatsApp](https://transynq.io/agents/whatsapp). Money, booking changes, cancellations and dispute resolutions always need a person.

| Agent | Role |
|---|---|
| [Ivy](https://transynq.io/agents/control-tower) | Control tower: late and at-risk legs, missing PODs, daily briefing |
| [Mia](https://transynq.io/agents/customer-care) | Customer care: tracking questions, delivery appointments |
| [Ray](https://transynq.io/agents/driver-operations) | Driver operations: check calls, POD chasing |
| [Ben](https://transynq.io/agents/bookings-desk) | Bookings desk: emails and messages into bookings |
| [Leo](https://transynq.io/agents/carrier-desk) | Carrier desk: covering loads within your rate limits |
| [Ada](https://transynq.io/agents/accounts-settlements) | Accounts and settlements: carrier invoice matching |
| [Noor](https://transynq.io/agents/claims-disputes) | Claims and disputes: evidence packs and triage |

## Integrations

See [all Transynq integrations](https://transynq.io/transport-management-system/integrations). Some are optional or need your own provider account or approval.

- **Accounting:** Xero (direct), MYOB and QuickBooks Online (optional), Reckon and SAP export files.
- **Carriers:** MachShip, Australia Post, StarTrack, NZ Post, EasyPost, Shippit, Starshipit.
- **Online shops and marketplaces:** Shopify, WooCommerce, Amazon, eBay, BigCommerce, Adobe Commerce, Etsy, Wix, Squarespace, TikTok Shop, Walmart Marketplace, Faire.
- **Telematics, ports and forwarders:** EROAD, Teletrac Navman, V-DAQ, 1-Stop, CargoWise.
- **Messaging:** WhatsApp Business, Twilio, MessageMedia, SendGrid.
- **Developers:** REST API with scoped keys, signed webhooks, FTP and SFTP, Power BI, Microsoft Entra ID and single sign-on.
- **AI and chat:** MCP, Anthropic Claude, OpenAI-compatible models, Slack, Microsoft Teams, Zendesk.

## Pricing

Transynq is priced **per active driver per month**, and office users are included. At December 2026, Essentials starts at US$49 per active driver (US$245 monthly minimum) and Operations at US$79 with volume steps; Enterprise is priced by agreement. Prices exclude taxes and onboarding. See [current Transynq pricing](https://transynq.io/pricing).

## Architecture and security

Built on ASP.NET Core and .NET 10, React 19 and Azure Functions over Azure SQL, and hosted on Microsoft Azure.

- Data encrypted in transit and at rest, secrets held in Azure Key Vault, and every query scoped to the company.
- Permission checks on every request, with Microsoft 365 sign-in and company single sign-on options.
- Breach notification within 72 hours.

Read the [security and trust page](https://transynq.io/security), [data protection policy](https://transynq.io/security/data-protection), [Data Processing Agreement](https://transynq.io/security/dpa) and [vulnerability disclosure policy](https://transynq.io/security/vulnerability-disclosure).

## Who it is for

**By industry:** [general freight](https://transynq.io/industries/general-freight-transport-management-system) · [3PL and distribution](https://transynq.io/industries/3pl-distribution-transport-software) · [refrigerated transport](https://transynq.io/industries/refrigerated-transport-management-system) · [building materials](https://transynq.io/industries/building-materials-transport-management-system) · [container and port transport](https://transynq.io/industries/container-transport-management-system) · [car carriers](https://transynq.io/industries/car-carrier-transport-management-system)

**By role:** [carriers](https://transynq.io/solutions/transport-management-system-for-carriers) · [fleet operators](https://transynq.io/solutions/transport-management-system-for-fleet-operators) · [3PLs](https://transynq.io/solutions/transport-management-system-for-3pl) · [freight brokers](https://transynq.io/solutions/transport-management-system-for-brokers) · [shippers](https://transynq.io/solutions/transport-management-system-for-shippers)

## Compare Transynq

[CartonCloud alternative](https://transynq.io/compare/cartoncloud-alternative) · [Transvirtual alternative](https://transynq.io/compare/transvirtual-alternative) · [MyTrucking alternative](https://transynq.io/compare/mytrucking-alternative) · [FreightTracker alternative](https://transynq.io/compare/freighttracker-alternative) · [Transynq and MachShip](https://transynq.io/compare/machship-alternative) · [all comparisons](https://transynq.io/compare)

## Free guides for transport operators

- [How to choose a transport management system](https://transynq.io/resources/how-to-choose-a-transport-management-system)
- [TMS vs WMS: what each system runs](https://transynq.io/resources/tms-vs-wms)
- [Best TMS software in Australia: eight systems compared](https://transynq.io/resources/best-transport-management-software-australia)
- [Accessorial charges in road freight](https://transynq.io/resources/accessorial-charges)
- [Fuel levy: how carriers calculate it](https://transynq.io/resources/fuel-levy-guide)
- [Futile delivery charges](https://transynq.io/resources/futile-delivery-charge)
- [Detention, demurrage and waiting time](https://transynq.io/resources/detention-demurrage-waiting-time)
- [Subcontractor margins](https://transynq.io/resources/subcontractor-margins)
- [Moving off a legacy TMS](https://transynq.io/resources/moving-off-a-legacy-tms)
- [Driver and vehicle compliance](https://transynq.io/resources/driver-and-vehicle-compliance)
- [From delivery to invoice in one day](https://transynq.io/resources/delivery-to-invoice-same-day)
- [Transport and logistics glossary](https://transynq.io/glossary)

[About the company](https://transynq.io/company) · [Book a demo](https://transynq.io/contact)
