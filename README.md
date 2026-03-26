# Awesome CPQ Links

A curated list of resources focused on CPQ implementation, product configuration, quote automation, and ERP/CRM/PIM integrations. Intended for consultants, developers, and decision-makers working with CPQ systems in practice.

## Disclaimer

This is a curated reference list. Inclusion of any resource does not imply endorsement. The focus is on practical implementation knowledge, not vendor promotion or product comparison.

---

## Table of Contents

- [CPQ Implementation Patterns](#cpq-implementation-patterns)
- [ERP Integration](#erp-integration)
- [CRM Integration](#crm-integration)
- [Product Configuration](#product-configuration)
- [Quote Automation](#quote-automation)
- [PIM + CPQ](#pim--cpq)
- [System Architecture](#system-architecture)
- [Communities and Discussions](#communities-and-discussions)
- [Learning / Concepts](#learning--concepts)

---

## CPQ Implementation Patterns

CPQ implementations vary significantly depending on product complexity, industry, and the surrounding system landscape. The following resources address common patterns and challenges.

### Configuration Logic vs. Pricing Logic

These are distinct concerns in CPQ systems. Configuration logic determines what combinations of product options are valid. Pricing logic calculates the resulting price based on rules, discounts, and cost structures. Keeping these layers separate improves maintainability.

- [Configuration Management Overview (Wikipedia)](https://en.wikipedia.org/wiki/Configuration_management) - Background on managing structured product options and dependencies.
- [Pricing Strategy (Wikipedia)](https://en.wikipedia.org/wiki/Pricing_strategies) - Overview of pricing models applicable to CPQ pricing rule design.

### Rule Engines and Constraint Handling

Rule engines evaluate product constraints at configuration time, preventing invalid combinations from reaching the quote stage. Common approaches include boolean logic, decision tables, and constraint satisfaction solvers.

- [Business Rules Engine (Wikipedia)](https://en.wikipedia.org/wiki/Business_rules_engine) - Introduction to rule engine concepts used in CPQ configuration layers.
- [Constraint Satisfaction (Wikipedia)](https://en.wikipedia.org/wiki/Constraint_satisfaction) - Theoretical basis for constraint-based product configurators.

### Guided Selling

Guided selling walks the user through configuration choices in a structured sequence, reducing errors and improving quote accuracy. It is commonly implemented as a step-by-step questionnaire tied to the underlying configuration model.

### Implementation Insights

- [cpq-erfahrungen.de](https://cpq-erfahrungen.de) - German-language resource with practical implementation insights covering CPQ, ERP, and CRM integration scenarios.

---

## ERP Integration

ERP integration is one of the most consequential design decisions in a CPQ project. Key concerns include pricing ownership, item and BOM creation, and order handoff.

### Microsoft Dynamics 365 Business Central

Business Central is widely used in manufacturing and distribution, making it a common ERP target for CPQ integrations.

- [Business Central Documentation](https://learn.microsoft.com/en-us/dynamics365/business-central/) - Official Microsoft documentation covering APIs, data models, and configuration.
- [Business Central REST API](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/) - API reference for integrating external systems including CPQ with Business Central.
- [Business Central App Source](https://appsource.microsoft.com/en-us/marketplace/apps?product=dynamics-365-business-central) - Marketplace for extensions that extend Business Central with CPQ-adjacent functionality.

Relevant integration topics: item creation from configured products, sales quote synchronization, BOM generation on order confirmation.

### SAP

SAP ERP integrations typically involve pricing condition handling, material master data, and SD (Sales and Distribution) module connectivity.

- [SAP Help Portal](https://help.sap.com/) - Central documentation hub for SAP products including pricing and order management.
- [SAP Community](https://community.sap.com/) - Official SAP community covering SD, pricing, and integration questions.
- [SAP Integration Suite](https://www.sap.com/products/technology-platform/integration-suite.html) - SAP's middleware platform for connecting CPQ and other external systems.

Relevant integration topics: condition records, BOM explosion, quotation-to-order flow.

### NetSuite

NetSuite's SuiteScript API and REST endpoints enable CPQ systems to push quotes, create sales orders, and retrieve pricing data.

- [NetSuite Documentation](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/index.html) - Official Oracle NetSuite documentation covering order management and APIs.
- [NetSuite REST API](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_1545222925.html) - REST API reference for integrating external systems with NetSuite.
- [SuiteApp Marketplace](https://www.suiteapp.com/) - Third-party integrations and extensions for NetSuite.

Relevant integration topics: item pricing, sales order creation, custom fields for configured product data.

### Infor

Infor ERP systems, including Infor CloudSuite and Infor M3, are common in process manufacturing and distribution.

- [Infor Documentation Portal](https://docs.infor.com/) - Technical documentation for Infor products and integration APIs.
- [Infor OS Platform](https://www.infor.com/products/infor-os) - Infor's integration and automation platform for connecting external systems.

Relevant integration topics: item configuration, pricing tables, order entry integration.

### ProAlpha

ProAlpha is an ERP system used primarily in small and medium-sized manufacturing companies, particularly in German-speaking markets.

- [ProAlpha Website](https://www.proalpha.com/) - Official site covering ProAlpha ERP capabilities for manufacturing.
- [ProAlpha Partner Network](https://www.proalpha.com/partner/) - Integration partner ecosystem including CPQ and process specialists.

---

## CRM Integration

CRM integration in CPQ projects focuses on quote creation flow, customer and opportunity data passing, and embedding the CPQ interface within or alongside the CRM.

### Salesforce

- [Salesforce CPQ Documentation](https://help.salesforce.com/s/articleView?id=sf.cpq_overview.htm) - Official documentation for Salesforce's native CPQ module.
- [Salesforce REST API](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_what_is_rest_api.htm) - REST API reference for Salesforce, relevant for custom CPQ integrations.
- [Salesforce Trailhead CPQ](https://trailhead.salesforce.com/en/search#q=CPQ&t=All) - Free structured learning for Salesforce CPQ configuration and administration.

Relevant integration topics: opportunity-to-quote flow, product catalog sync, approval process triggers.

### HubSpot

- [HubSpot CRM Documentation](https://knowledge.hubspot.com/crm-setup) - Official HubSpot CRM documentation including deals and quotes.
- [HubSpot API Documentation](https://developers.hubspot.com/docs/api/overview) - API reference for integrating CPQ systems with HubSpot.
- [HubSpot App Marketplace](https://ecosystem.hubspot.com/marketplace/apps) - Third-party integrations for extending HubSpot with CPQ capabilities.

Relevant integration topics: deal stage-triggered quoting, line item data passing, document delivery.

### Dynamics 365 Sales

- [Dynamics 365 Sales Documentation](https://learn.microsoft.com/en-us/dynamics365/sales/) - Official documentation including native quote management.
- [Dynamics 365 Quote Management](https://learn.microsoft.com/en-us/dynamics365/sales/create-edit-quote-sales) - Guide to the built-in quote and product catalog functionality.
- [Dataverse API](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/overview) - API layer underpinning Dynamics 365, used for CPQ data integration.

Relevant integration topics: opportunity-linked quotes, product pricing syncing, custom UI embedding via PCF controls.

### Zoho

- [Zoho CRM Documentation](https://www.zoho.com/crm/help/) - Official Zoho CRM documentation covering quotes and product configuration.
- [Zoho Developer API](https://www.zoho.com/crm/developer/docs/api/v6/) - API reference for Zoho CRM, used for external CPQ integrations.

Relevant integration topics: product module structure, quote template customization, workflow automation.

---

## Product Configuration

Product configuration in CPQ refers to the model that defines valid product structures, option dependencies, and attribute constraints.

### Key Concepts

- **Product Model**: The structured representation of a product's configurable options, groups, and rules.
- **Attributes and Values**: Properties that define a product variant, such as dimensions, materials, or capacities.
- **Constraints**: Rules that restrict which combinations of attributes are valid, often implemented as boolean expressions or dependency tables.
- **Variant Handling**: The approach used to manage the output of configuration, ranging from pre-created item variants to dynamically generated product structures.

### Resources

- [Product Configuration (Wikipedia)](https://en.wikipedia.org/wiki/Product_configuration) - Overview of product configuration as a discipline and its relationship to CPQ.
- [Variability Modeling (Wikipedia)](https://en.wikipedia.org/wiki/Feature_model) - Introduction to feature models, which underpin many product configurator implementations.
- [Bill of Materials (Wikipedia)](https://en.wikipedia.org/wiki/Bill_of_materials) - Explanation of BOM structures, which are often generated as an output of the configuration step.

---

## Quote Automation

Quote automation covers the process of generating a structured, customer-facing quote document from a configured product and price, including approvals and delivery workflows.

### Key Topics

- **Document Generation**: Assembling a formatted quote document from structured data, typically as PDF output.
- **Template Management**: Maintaining reusable quote layouts that adapt to product and customer context.
- **Approval Workflows**: Routing quotes through internal review steps based on discount thresholds, product categories, or deal size.
- **E-Signature and Delivery**: Sending quotes to customers and capturing acceptance electronically.

### Resources

- [Mercura CPQ](https://mercura.io) - Example of a CPQ platform covering product configuration, pricing, and automated quote generation in a manufacturing context.
- [PandaDoc](https://www.pandadoc.com) - Document automation platform supporting proposals, quotes, and contracts with e-signature.
- [Proposify](https://www.proposify.com) - Proposal and quote software with template management, tracking, and e-signature.
- [QuoteWerks](https://www.quotewerks.com) - Quote and proposal tool with CRM and distributor pricing integrations.

---

## PIM + CPQ

Product Information Management (PIM) systems serve as the source of structured product data that CPQ systems consume for configuration and pricing.

### Integration Focus

- **Product Data Flow**: How attributes, descriptions, and media are passed from PIM to CPQ and synchronized when products change.
- **Data Enrichment**: The process of adding sales-relevant attributes in the PIM that the configurator uses to drive logic.
- **Synchronization Strategy**: Whether data is pushed from PIM to CPQ via events, pulled on demand, or replicated to a shared data store.

### PIM Systems

- **[Akeneo](https://www.akeneo.com)** - Open-source and enterprise PIM with a strong API and connector ecosystem for integration with CPQ and commerce platforms.
- **[Perfion](https://www.perfion.com)** - PIM with native integration for Microsoft Dynamics ERP environments, relevant for manufacturers.
- **[Pimcore](https://pimcore.com)** - Open-source platform combining PIM, MDM, and digital asset management with a flexible data model.
- **[Sales Layer](https://saleslayer.com)** - Cloud-based PIM with connectors for commerce and CPQ platforms.
- **[Stibo Systems](https://www.stibosystems.com)** - Enterprise MDM and PIM platform used in organizations with complex product hierarchies.

---

## System Architecture

CPQ sits between CRM and ERP in most enterprise architectures. Understanding this position is essential for designing reliable integrations.

### CPQ as a Middle Layer

In a typical architecture:

- The **CRM** holds customer and opportunity context and triggers the quoting process.
- The **CPQ system** handles configuration, pricing, and document generation.
- The **ERP** receives the resulting order and manages fulfillment, inventory, and finance.

Data flows in both directions. Pricing data may originate in the ERP and be synchronized to CPQ. Configured items may need to be created or looked up in the ERP before order confirmation.

### Data Ownership

A key design question is which system owns each data type:

| Data Type | Common Owner |
|-----------|-------------|
| Customer master | CRM or ERP |
| Product catalog | ERP or PIM |
| Pricing rules | ERP or CPQ |
| Quote document | CPQ |
| Sales order | ERP |

Ambiguity in ownership leads to synchronization issues and data drift. Establishing clear ownership boundaries early reduces integration complexity.

### API Integration Approaches

- **Synchronous REST APIs**: Suitable for real-time lookups (pricing, availability) where latency is acceptable.
- **Webhook and Event-Driven**: Suitable for triggering downstream actions (order creation, notification) when a quote is approved.
- **Batch Synchronization**: Suitable for product catalog and pricing updates that do not require real-time accuracy.

### Relevant Resources

- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) - Foundational patterns for designing system integrations, applicable to CPQ architecture.
- [API Design Patterns (Wikipedia)](https://en.wikipedia.org/wiki/Web_API) - Overview of web API concepts relevant to CPQ system connectivity.
- [Event-Driven Architecture (Wikipedia)](https://en.wikipedia.org/wiki/Event-driven_architecture) - Introduction to event-driven design, relevant to CPQ order handoff and notification flows.

---

## Communities and Discussions

- **[Salesforce Trailblazer Community](https://trailhead.salesforce.com/trailblazer-community)** - Salesforce user community with active discussion on CPQ configuration and sales processes.
- **[Microsoft Dynamics Community](https://community.dynamics.com/)** - Official Microsoft community for Dynamics 365, Business Central, and Power Platform topics.
- **[DynamicsUser.net](https://www.dynamicsuser.net/)** - Independent community for Microsoft Dynamics users and implementation consultants.
- **[ERP-Forum.de](https://www.erp-forum.de/)** - German-language forum covering ERP selection, implementation, and integration questions.
- **[Reddit r/ERP](https://www.reddit.com/r/ERP/)** - General ERP community with discussions relevant to CPQ system selection and integration.
- **[Reddit r/salesforce](https://www.reddit.com/r/salesforce/)** - Salesforce community including CPQ practitioners and administrators.

---

## Learning / Concepts

- **[Configure, Price, Quote (Wikipedia)](https://en.wikipedia.org/wiki/Configure,_price,_quote)** - Definition and overview of CPQ as a software category and business process.
- **[Product Configuration (Wikipedia)](https://en.wikipedia.org/wiki/Product_configuration)** - Introduction to product configuration concepts and methods.
- **[Enterprise Resource Planning (Wikipedia)](https://en.wikipedia.org/wiki/Enterprise_resource_planning)** - Overview of ERP systems, the most common integration target for CPQ.
- **[Bill of Materials (Wikipedia)](https://en.wikipedia.org/wiki/Bill_of_materials)** - Explanation of BOM structures, a key concept in CPQ for manufactured products.
- **[Sales Process Engineering (Wikipedia)](https://en.wikipedia.org/wiki/Sales_process_engineering)** - Context for quote automation as part of structured sales process design.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on suggesting additions or corrections.

## License

[MIT](LICENSE)
