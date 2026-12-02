# Vellaris Silica | B2B Industrial Supply Analysis

**Customer purchasing behaviour · Supply-demand alignment · Inventory management**

## Project overview

For a B2B industrial manufacturer, understanding customer requirements involves more than identifying which customers purchase the largest quantities. Of equal importance is understanding how reliably those requirements recur and whether they are changing over time.

A customer with a substantial and consistent purchasing history may provide a relatively dependable basis for supply planning, without necessarily presenting an opportunity for additional supply. Another customer may exhibit similar purchasing consistency while requesting progressively greater quantities over successive periods.

Although both represent valuable purchasing relationships, the implications for the manufacturer's supply and inventory decisions may be different.

This distinction forms the starting point of an investigation into Vellaris Silica Private Limited, a precipitated silica manufacturer serving the Indian tyre industry.

The analysis examines three years of customer purchasing requirements, from April 2023 to March 2026, alongside the manufacturer's production, inventory and fulfilment activities.

### Analytical objective

**To assess how effectively the manufacturer's supply aligns with the volume, timing, geographical distribution and evolving purchasing requirements of its customers, with the broader purpose of informing supply and inventory decisions and managing costs.**

Particular attention is given to distinguishing two aspects of customer purchasing behaviour:

- **Reliability of demand:** The extent to which purchasing requirements recur consistently across the observation period.
- **Signals of additional demand:** Evidence of increasing requested quantities, particularly among customers with established purchasing histories.

These characteristics are not mutually exclusive. A customer may demonstrate both persistent purchasing behaviour and increasing requirements.

Establishing these signals, however, is only part of the investigation. Their operational significance depends on how effectively the manufacturer is accommodating those requirements, the capacity available to it and the composition and financial value of its inventory.

## Business at a glance

| Business characteristic | Description |
|---|---|
| Manufacturer | Vellaris Silica Private Limited |
| Industry | Specialty chemicals |
| Product | Highly dispersible precipitated silica |
| Manufacturing location | Cuddalore, Tamil Nadu |
| Product portfolio | Two grades serving passenger-car and truck/bus radial tyre applications |
| Customer network | Eight manufacturing facilities belonging to seven companies |
| Geographical coverage | Four Indian states |
| Annual production capacity | 6,000 tonnes |
| Monthly production ceiling | 500 tonnes |
| Finished-goods storage capacity | 750 tonnes |
| Study period | April 2023 to March 2026 |

Both silica grades share the same production and storage infrastructure. Customer facilities, however, have grade-specific requirements and product approvals.

Manufacturing capacity is therefore shared, while customer requirements are not necessarily interchangeable.

## Direction of the investigation

The analysis develops through three connected perspectives.

### 1. Understanding customer requirements

Identify how purchasing requirements are distributed across customer facilities, products, geographical regions and time.

Examine the extent to which aggregate demand conceals differences in purchasing frequency, order size, regularity and persistence. Assess how purchasing requirements evolve across comparable quarters to distinguish relatively stable demand from signals of additional demand.

### 2. Examining supply alignment

Investigate how effectively the manufacturer accommodates these requirements through order acceptance, stock allocation and physical dispatch.

Establish where differences emerge between requested and supplied quantities, distinguishing outstanding commitments from requirements closed without supply.

The intention is to understand whether recurring and evolving purchasing requirements are being adequately accommodated.

### 3. Understanding operational implications

Assess purchasing requirements and fulfilment outcomes alongside production capacity, inventory availability, warehouse utilisation and the financial value of stock held by the business.

This provides a basis for examining where existing stock provision may warrant review and where additional provision merits consideration.

Purchasing signals alone do not establish optimal inventory levels or justify an automatic increase in production.

## Data and analytical approach

The project uses 23 relational tables covering customer relationships, commercial agreements, purchase orders, production, inventory, dispatch, invoicing and freight expenditure.

The investigation is descriptive in nature. SQL is used primarily for relational analysis, aggregation and measurement, with Python supporting statistical investigation, validation and visualisation where appropriate.

Particular attention is given to:

- Distinguishing observed purchasing requirements from total market demand or customer consumption.
- Preserving the distinction between requested, accepted, reserved and fulfilled quantities.
- Maintaining the appropriate level of detail when combining operational records.
- Accounting for opening inventory and commitments carried into the study period.
- Establishing consistent measurement definitions before interpreting business performance.
- Maintaining traceable relationships between analytical findings, supporting evidence and their implementations.

The project does not seek to forecast future demand, establish causal relationships or prescribe mathematically optimal production and inventory levels.

## Repository structure

| Directory | Purpose |
|---|---|
| `docs/` | Business framing, analytical framework, methodology, data model and investigation journal |
| `data/` | Operational tables and supporting data documentation |
| `sql/` | Analytical queries and data validation |
| `evidence/` | Numerical results supporting analytical observations |
| `figures/` | Visual communication of relationships and findings |
| `scripts/` | Python implementations and computational support |

The repository develops incrementally alongside the investigation. Analytical decisions, changes in direction and supporting evidence are documented as the work progresses.

## Reading guide

For readers encountering the project for the first time:

1. [Business problem](docs/business_problem.md): the commercial distinction underlying the investigation and its operational significance.
2. [Analytical framework](docs/analytical_framework.md): how purchasing behaviour, supply alignment and operational implications will be examined.

Subsequent documentation will establish the data model, measurement methodology and analytical findings.

## Current analytical position

The project is presently in the data familiarisation stage, examining the structure and meaning of the underlying operational records before proceeding to formal validation and substantive business analysis.

Findings and recommendations will be developed incrementally following the establishment of a reliable analytical foundation.
